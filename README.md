GitHub Repository:  https://github.com/mohib42/turturin-task-1-/tree/main
Spring Boot Cognitive Skills Assessment
Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC and REST API

This README contains the errors I found in the given codes and the fixes. I tried to explain the main reason for each error with corrected examples.


Q1. Framework Basics (Main Class)
Errors
- SpringApplication is not imported.
- The class does not have @SpringBootApplication. Without it, the usual Spring Boot setup, component scanning and auto-configuration are not enabled from this class.
- The application may not be configured as a Spring Boot entry point.
Fix
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
@SpringBootApplication combines configuration, auto-configuration and component scanning. SpringApplication.run() also needs the application class and can receive the command-line arguments.


Q2. Annotation: Stereotypes
Errors
- OrderService is annotated with @Repository, but it is a service class. @Service is a more suitable stereotype.
- OrderRepository is a normal class and is not registered as a Spring bean. So Spring cannot inject it using @Autowired.
- If using Spring Data JPA, the repository should normally be an interface extending JpaRepository.
Fix (Spring Data JPA approach)
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
Spring Data creates the repository implementation automatically. The @Service class can then receive it through constructor injection.
Q3. Dependency Injection
Error
The gateway field is injected after the object is created, but the constructor is called before field injection happens. In the constructor, gateway is still null. Calling gateway.init() can cause a NullPointerException.
Fix 1: Constructor injection
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    public void initGateway() {
        gateway.init();
    }
}
The dependency is available in the constructor, but calling initialization code there can still be undesirable if the gateway has its own initialization lifecycle.
Fix 2: Lifecycle callback
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
@PostConstruct runs after dependency injection has completed. (In older Spring projects using Java EE, the import may be javax.annotation.PostConstruct.)
Q4. Dependency Injection: Ambiguity
Error
There are two beans implementing the same interface, Notifier: EmailNotifier and SmsNotifier. Spring does not know which one to inject into AlertService.

This can cause a NoUniqueBeanDefinitionException during startup.
Fix 1: Use @Qualifier
@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
The qualifier selects the required bean. The bean name here is normally emailNotifier, based on the class name.
Fix 2: Use @Primary
@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        // email
    }
}
@Primary tells Spring to prefer this bean when multiple candidates exist and no specific qualifier is given.
Q5. IoC: Bean Configuration
Error
ReportService creates AppConfig manually using new AppConfig() and calls its method. This bypasses the Spring container and its management of configuration and beans.

It may create a separate DataSource instead of using the managed bean. This can lead to extra instances and may bypass container features such as lifecycle handling and configuration proxies.
Fix
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use the injected DataSource
    }
}
The Spring container creates and manages the DataSource bean. ReportService should receive that bean through dependency injection instead of creating configuration objects manually.
Q6. JPA: Entity Mapping
Errors
1. The email declaration is missing a semicolon.
2. The entity has no @Id field. JPA requires an entity to have a primary key.
3. There is no getter/setter shown (not always required by JPA, but useful for normal Java code).
4. The class should have a no-argument constructor. It has one, which is good; it should be public or protected.
5. @Column is okay, but it should be applied consistently with the entity's field access.
Fix
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Column;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}

    public Student(String name, String email) {
        this.name = name;
        this.email = email;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }
}
@Id identifies the primary key and @GeneratedValue allows the database to generate the ID. In Spring Boot 3, JPA annotations use jakarta.persistence.
Q7. JPA: Repository
Errors
- JpaRepository is an interface, not a class to extend in this way.
- JpaRepository needs two generic parameters: the entity type and the ID type.
- The derived method findByNameAndAge needs two parameters, one for name and one for age.
- @Repository is not necessary on a Spring Data repository interface in the usual setup.
Correct version
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
Spring Data JPA builds the query from the method name. Both method parameters must match the properties referenced by the query, in this case name and age. The Student entity must contain an age property.
Q8. JDBC
Two major problems
1. SQL injection: The query concatenates city directly into SQL. A malicious value could change the query.
2. Resource management: The Connection, Statement and ResultSet are not closed. This can cause resource leaks.
Fix using PreparedStatement and try-with-resources
public List<String> getNames(String city) throws SQLException {
    List<String> names = new ArrayList<>();

    String sql = "SELECT name FROM users WHERE city = ?";

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }

    return names;
}
PreparedStatement safely binds the city value instead of joining it into the SQL string. Try-with-resources closes the database resources automatically even if an exception happens.
Q9. REST API: Controller
Errors
- @Controller is used for MVC views by default. For a REST API that returns data, @RestController is more appropriate.
- The id parameter needs @PathVariable to bind the URL value.
- The user parameter in the POST method needs @RequestBody to bind the JSON request body.
- Constructor injection is generally preferable to field injection.
Fix
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
Now GET /api/users/5 can bind 5 to the id parameter. A JSON body sent to POST /api/users can be converted to a User object with @RequestBody.
Q10. REST API: HTTP Semantics and Error Handling
Problems
1. repo.findById(id).get() can throw NoSuchElementException if the product does not exist.
2. Deletion is done through POST /delete/{id}. The more standard REST approach is DELETE /api/products/{id}.
3. Returning a plain "deleted" string does not provide a proper HTTP status. A successful deletion can return 204 No Content, while a missing product should return 404 Not Found.
Fix
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.Optional;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        Optional<Product> product = repo.findById(id);

        return product.map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }

        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
Optional is handled without calling .get() blindly. The GET method returns 200 OK if found and 404 Not Found otherwise. The DELETE method follows REST conventions and returns 204 No Content when deletion succeeds.
Conclusion
In this assessment, the main issues were missing Spring annotations, incorrect bean registration, dependency injection timing, multiple bean ambiguity, manually creating objects outside the IoC container, JPA mapping mistakes, repository declaration errors, unsafe JDBC queries, REST parameter binding and HTTP method/status handling.

These fixes help make the code more reliable and follow common Spring Boot practices.

# Spring Boot Cognitive Skills Assessment
**GitHub Repository:** https://github.com/mohib42/turturin-task-1-/tree/main

This assignment identifies the errors in the given code snippets, explains why they occur, and presents corrected code with short explanations.

## Q1. Framework Basics — Main Class

### Errors identified
- `SpringApplication` is not imported.
- The class is missing `@SpringBootApplication`.
- Without the annotation, the class is not configured as the usual Spring Boot application entry point (component scanning and auto-configuration are not enabled from this class).

### Corrected code
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```
### Explanation
`@SpringBootApplication` combines configuration, auto-configuration and component scanning. `SpringApplication.run()` starts the application and passes the application class and command-line arguments.

## Q2. Annotation — Stereotypes

### Errors identified
- `OrderService` uses `@Repository`, but `@Service` is a more suitable stereotype for a service layer class.
- `OrderRepository` is not registered as a Spring bean in the original ordinary-class form, so it cannot be injected automatically.
- In a Spring Data JPA approach, a repository is usually an interface extending `JpaRepository`.

### Corrected code
```java
import org.springframework.stereotype.Service;
import java.util.List;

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
```
```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
```
### Explanation
`@Service` marks the service-layer class as a Spring bean. Spring Data JPA provides the repository implementation for the interface, and constructor injection supplies it to `OrderService`.

## Q3. Dependency Injection — Injection Timing

### Error identified
The gateway is injected after object construction when field injection is used. Therefore, if the constructor tries to call `gateway.init()`, the field is still `null` and a `NullPointerException` may occur.

### Fix 1: Constructor injection
```java
import org.springframework.stereotype.Service;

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
```
### Fix 2: Use `@PostConstruct` with field injection
```java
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
```
### Explanation
Constructor injection makes the dependency available as the object is constructed. `@PostConstruct` runs after dependency injection is completed. (In older projects, the annotation may be imported from `javax.annotation`.)

## Q4. Dependency Injection — Ambiguous Beans

### Error identified
Both `EmailNotifier` and `SmsNotifier` implement `Notifier`. If Spring is asked to inject a `Notifier` without further information, it may not know which bean to select, causing `NoUniqueBeanDefinitionException`.

### Fix 1: Use `@Qualifier`
```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```
### Fix 2: Use `@Primary`
```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Component
@Primary
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        // send email
    }
}
```
### Explanation
`@Qualifier` selects a particular bean by name. `@Primary` marks one bean as the preferred choice when multiple candidates exist and no qualifier is provided.

## Q5. IoC — Bean Configuration

### Error identified
`ReportService` manually creates `AppConfig` using `new AppConfig()` and calls its method. This bypasses Spring's container-managed configuration and may create a separate object rather than using the managed bean.

### Corrected code
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.zaxxer.hikari.HikariDataSource;
import javax.sql.DataSource;

@Configuration
public class AppConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```
```java
import org.springframework.stereotype.Service;
import javax.sql.DataSource;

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
```
### Explanation
The Spring container creates and manages the `DataSource` bean. `ReportService` receives it through dependency injection instead of manually creating configuration objects. (The DataSource configuration shown is a simplified example.)

## Q6. JPA — Entity Mapping

### Errors identified
- The `email` declaration is missing a semicolon.
- The entity has no primary key marked with `@Id`.
- Getter/setter methods are not shown; they are useful for ordinary Java use, although JPA does not always require both.
- The no-argument constructor should be public or protected. The provided constructor is otherwise appropriate.
- Field annotations should be consistent with field-based access.

### Corrected code
```java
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
```
### Explanation
`@Id` marks the primary key and `@GeneratedValue` allows the database to generate the ID. Spring Boot 3 uses `jakarta.persistence` imports.

## Q7. JPA — Repository Declaration

### Errors identified
- `JpaRepository` should be extended by an interface, not used as an ordinary class.
- It requires two generic parameters: entity type and ID type.
- `findByNameAndAge` requires both `name` and `age` parameters.
- The `Student` entity must have an `age` property for this derived query to work.
- `@Repository` is generally not needed on Spring Data repository interfaces.

### Corrected code
```java
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, Integer age);
}
```
### Explanation
Spring Data JPA generates a query based on the method name. The parameters match the properties named in the method, so the entity needs both `name` and `age` properties.

## Q8. JDBC — SQL Injection and Resource Management

### Errors identified
- SQL injection risk: the city value is directly concatenated into the SQL query.
- Resource leak risk: `Connection`, `Statement` and `ResultSet` are not closed in the original code.

### Corrected code
```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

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
```
### Explanation
`PreparedStatement` binds the city value safely instead of concatenating it into the SQL string. Try-with-resources closes the connection, statement and result set automatically.

## Q9. REST API — Controller Binding

### Errors identified
- `@Controller` is mainly used for MVC view handling. For a REST API returning data, `@RestController` is appropriate.
- The `id` parameter needs `@PathVariable` to bind the value from the URL.
- The POST method needs `@RequestBody` to bind JSON request data to the Java object.
- Constructor injection is generally preferable to field injection.

### Corrected code
```java
import org.springframework.web.bind.annotation.*;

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
```
### Explanation
`GET /api/users/5` binds `5` to the `id` parameter. For a POST request, `@RequestBody` converts the JSON body into a `User` object.

## Q10. REST API — HTTP Semantics and Error Handling

### Errors identified
- `repo.findById(id).get()` can throw `NoSuchElementException` when the product is not found.
- Deletion through `POST /delete/{id}` is less consistent with REST conventions. `DELETE /api/products/{id}` is the standard approach.
- Returning a plain string does not communicate an HTTP status as clearly as a response entity. A successful deletion can return `204 No Content`, and a missing product can return `404 Not Found`.

### Corrected code
```java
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
```
### Explanation
The GET method returns `200 OK` if the product exists and `404 Not Found` otherwise. The DELETE method returns `204 No Content` when deletion succeeds and `404 Not Found` if the product does not exist.

## Conclusion
This assessment covered missing Spring annotations, bean registration, dependency injection timing, ambiguous beans, IoC configuration, JPA entity and repository errors, unsafe JDBC queries, REST controller binding and HTTP method/status handling. Correcting these issues helps make the code more reliable and follows common Spring Boot practices.

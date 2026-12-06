# Spring Boot Cognitive Skills Assessment

**Student Name:** Pritom Kumar Sen Anom  
**Student ID:** IT24061  
**Course Title:** Software Engineering and Project Management  
**Course Code:** ICT3106


**GitHub Repository:** `https://github.com/Anom-27/Open-Book-Long-CT`

## Q1. Framework Basics

Although `SpringApplication` is mentioned in the code, it is not actually imported. As the code is in Java, this import is essential. The main Spring Boot annotation is also missing. It is usually added to the main class and enables auto-configuration and component scanning. Without this annotation, Spring Boot will not carry out component scanning or apply its usual auto-configuration. A basic Spring context may still be created, but the application will not be configured as a typical Spring Boot application.

### Correct code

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

Passing `args` is useful because Spring Boot can then access the command-line arguments. The original code can compile without passing them, but including them is the usual approach.

## Q2. Annotations (Stereotypes)

`OrderService` is a service, but it has been annotated with `@Repository`. Generally, `@Repository` is used for components that deal with data. So, `OrderService` should use `@Service` instead.

`OrderRepository` does not have a Spring annotation. Because of this, Spring cannot create a bean for it through component scanning. Spring will then be unable to inject an `OrderRepository` into `OrderService`, and an `UnsatisfiedDependencyException` will typically be raised when the application starts.

As a class, `OrderRepository` should be annotated with `@Repository` so Spring can identify it.

### Correct code

**OrderService.java**

```java
import java.util.List;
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
```

**OrderRepository.java**

```java
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

Constructor injection has also been applied. Spring can then inject the repository into the service. This makes the dependency clear. If `OrderRepository` is a Spring Data JPA repository, it will typically be an interface that extends `JpaRepository` rather than a concrete class.

## Q3. Dependency Injection

Incorrect field injection is occurring.

Spring creates `PaymentService` and then performs field injection. However, the constructor runs `gateway.init()` before field injection takes place. At that point, `gateway` is still `null`, so calling `init()` causes a `NullPointerException`. Spring may report this as a bean creation failure while starting the application.

There are two ways to address this issue.

### 1. Constructor injection

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

Spring passes a `PaymentGateway` object to the `PaymentService` constructor. Therefore, `gateway` is available inside the constructor and can be used safely. `PaymentGateway` must also be a Spring bean.

### 2. `@PostConstruct`

```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void initialize() {
        gateway.init();
    }
}
```

Spring calls `initialize()` after field injection has been completed. At this point, `gateway` is no longer `null`. I would generally prefer constructor injection because the dependencies of a class are clear from its constructor.

## Q4. Dependency Injection – Ambiguity

There are two notifier beans, and both implement the `Notifier` interface. Spring can recognise both as possible beans to inject into `AlertService`'s constructor. However, the code does not specify which notifier should be used.

When the application starts, an `UnsatisfiedDependencyException` will typically be raised. This usually happens because of a `NoUniqueBeanDefinitionException`: Spring has found more than one suitable bean and cannot decide which one to inject.

There are two straightforward solutions.

### 1. `@Qualifier`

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

By default, Spring generally names a bean using the class name with its first letter changed to lowercase. For example, `EmailNotifier` becomes `emailNotifier`. The `@Qualifier` annotation tells Spring to use that particular bean.

### 2. `@Primary`

```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {

    @Override
    public void send(String msg) {
        // Send the email here
    }
}
```

When Spring needs a `Notifier` and no `@Qualifier` is specified, it will use `EmailNotifier` as the default because it is marked with `@Primary`. A particular service can still use `@Qualifier` to select another notifier.

## Q5. IoC – Beans

There is a problem with this line:

```java
DataSource ds = new AppConfig().dataSource();
```

Here, an `AppConfig` object is created manually and its `dataSource()` method is called directly. As a result, Spring is not supplying the dependency to `ReportService`. The service is creating or obtaining the dependency itself, which does not follow the IoC principle.

This can also create another `DataSource` instance. Spring manages the `DataSource` bean declared in its application context. However, the manually created `AppConfig` object is outside that context, so calling its method directly can create a separate `HikariDataSource` that is not managed as the Spring bean.

### Correct code

```java
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // Use the injected dataSource
    }
}
```

The existing configuration can stay as it is:

```java
import javax.sql.DataSource;
import com.zaxxer.hikari.HikariDataSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

Spring creates the bean and provides it to `ReportService` through constructor injection. In a real project, the Hikari data source would also need configuration details, such as the JDBC URL and database credentials. They are not included here because the example focuses on IoC.

## Q6. JPA – Entities

I found three problems with this class.

There is no semicolon after the `email` field. There is also no `@Id` annotation on the `id` field, which is needed to tell JPA which field is the primary key. Finally, the JPA annotations need to be imported. In Spring Boot 3, these annotations come from `jakarta.persistence`.

The class already has a public no-argument constructor, so that part does not need to be changed. I have also added `@GeneratedValue`, assuming that the database will generate the ID. If the application assigns the ID itself, this annotation may not be needed.

### Correct code

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {
    }
}
```

`@Id` marks the primary key, while `@GeneratedValue` tells JPA that the ID value will be generated. If the application assigns the ID, `@GeneratedValue` is not necessarily required.

## Q7. JPA – Repositories

`StudentRepository` is not correctly structured. It should be an interface that extends `JpaRepository`. Two generic types are required: the first represents the entity, and the second represents the entity's ID. Here, they are `Student` and `Long`.

There is also a problem with the query method. Since its name is `findByNameAndAge`, Spring expects both a name and an age as parameters. However, the original method has only one parameter. The `Student` entity must also contain an `age` field for this derived query to work.

### Correct code

```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

Spring Data JPA automatically generates an implementation of this interface. Therefore, there is no need to create the repository implementation manually. Usually, the `@Repository` annotation is not required here because Spring Data JPA detects the repository interface and creates the implementation. It can also derive the query from the method name.

## Q8. JDBC

There are two main issues with the original code.

The `city` variable is directly concatenated into the SQL query. Someone could provide SQL code as input and change the query. This is known as SQL injection.

The connection, statement and result set are also never closed. They should be released after the query finishes. Otherwise, database resources may remain open and cause problems.

### Corrected code (using a `PreparedStatement`)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {

    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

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

The `?` symbol is a placeholder. `setString(1, city)` puts the value of `city` into that placeholder. The value is treated as data, not as part of the SQL command, so it cannot change the query structure.

This code uses Java's try-with-resources feature. The connection, statement and result set are closed automatically when their try blocks finish, even if an exception occurs. In Spring Boot projects, `JdbcTemplate` is another useful option because it handles resource management for us.

## Q9. REST API – Controllers

There are three areas that need to be corrected in this controller.

The class is annotated with `@Controller`, but its methods are expected to return data for an API. A regular `@Controller` does not automatically write a returned `User` object to the response body. `@RestController` includes the functionality of `@ResponseBody`, so it is more suitable here.

In `getUser()`, the `id` parameter should have `@PathVariable` because the ID comes from the URL, for example `/api/users/5`.

The `user` parameter in `create()` should have `@RequestBody`. This tells Spring to read the JSON request body and convert it into a `User` object. Without this annotation, the JSON body will not be bound in the expected way.

### Correct code

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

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
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

For a GET request to `/api/users/5`, Spring now takes `5` from the URL and passes it to the method. For a POST request to `/api/users`, Spring reads the JSON body and creates a `User` object from it, provided the project has the required JSON support. I have also added the `201 Created` status because the request creates a new resource. This is more appropriate than the default `200 OK` status.

## Q10. REST API – HTTP Methods and Error Handling

I found three areas of concern.

First, `findById()` returns an `Optional`. Calling `.get()` can cause a `NoSuchElementException` if the `Optional` is empty. If no product matches the given ID, the API should return `404 Not Found` instead.

Second, the original delete operation uses a POST request at `/delete/{id}`. The usual HTTP method for deleting a resource is `DELETE`, and the resource URL should be used directly. Therefore, a product should be deleted with a DELETE request to `/api/products/{id}`.

Finally, the original method returns the string `deleted`, which normally produces a `200 OK` response. When deletion succeeds and no response body is needed, `204 No Content` is a suitable status. The API should also return `404 Not Found` if the product does not exist.

### Correct code

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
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

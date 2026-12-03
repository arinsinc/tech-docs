# Spring Boot Basics

## Table of Contents
- [What is Spring Boot?](#what-is-spring-boot)
- [Spring Boot Features](#spring-boot-features)
- [The @SpringBootApplication Annotation](#the-springbootapplication-annotation)
- [Auto-Configuration Mechanism](#auto-configuration-mechanism)
- [Starter Dependencies](#starter-dependencies)
- [Embedded Servers](#embedded-servers)
- [Spring Boot DevTools](#spring-boot-devtools)
- [SpringApplication & Application Runner](#springapplication--application-runner)
- [Creating Custom Starters](#creating-custom-starters)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## What is Spring Boot?

**Spring Boot** is an opinionated framework built on top of the Spring Framework that simplifies creating production-ready, stand-alone Spring applications. It follows the **convention over configuration** philosophy — you can build a fully functional REST API in minutes instead of hours.

### The Problem Spring Boot Solves

**Without Spring Boot (Classic Spring):**

```xml
<!-- web.xml -->
<web-app>
    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
</web-app>
```

```xml
<!-- applicationContext.xml -->
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://localhost:3306/mydb"/>
    <property name="username" value="root"/>
</bean>

<bean id="entityManagerFactory" class="org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="packagesToScan" value="com.example.entity"/>
</bean>
```

**Problems with the classic approach:**
1. ❌ Tons of XML configuration
2. ❌ Manual dependency management with version conflicts
3. ❌ External servlet container required (deploy WAR to Tomcat)
4. ❌ Repetitive boilerplate across projects
5. ❌ Difficult to set up testing infrastructure

**With Spring Boot:**

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

```java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello, World!";
    }
}
```

That's it — an entire web application. Run `mvn spring-boot:run` and visit `http://localhost:8080/hello`.

### Spring vs Spring Boot (Quick Comparison)

| Aspect | Spring Framework | Spring Boot |
|--------|-----------------|-------------|
| **Configuration** | Manual (XML/Java) | Auto-configuration |
| **Server** | External (WAR deploy) | Embedded (JAR with server) |
| **Dependencies** | Manual version management | Starters with managed versions |
| **Setup time** | Hours/days | Minutes |
| **Testing** | Complex setup | Annotated slices out of the box |
| **Monitoring** | Manual | Actuator built-in |
| **Control** | Full granular control | Opinionated, but overridable |

**Key insight:** Spring Boot is *not* a separate framework — it's Spring Framework plus opinionated defaults, auto-configuration, and tooling.

---

## Spring Boot Features

### 1. Auto-Configuration
Automatically configures beans based on:
- Classes on the classpath
- Properties in `application.properties`/`application.yml`
- Existing beans defined by the user

### 2. Starter Dependencies
Curated dependency bundles (POMs) that bring in everything needed for a feature with compatible versions.

### 3. Embedded Servers
Applications run as a plain JAR with an embedded Tomcat, Jetty, or Undertow — no WAR, no external container.

### 4. Production-Ready Features
Actuator provides health checks, metrics, and runtime information out of the box.

### 5. Externalized Configuration
Override configuration through properties, YAML, environment variables, and command-line arguments.

### 6. Spring Boot CLI (optional)
Run Groovy scripts directly for rapid prototyping.

```bash
spring run app.groovy
```

### 7. Spring Initializr
Generate project skeletons at [start.spring.io](https://start.spring.io) or via IDEs.

---

## The @SpringBootApplication Annotation

`@SpringBootApplication` is a convenience annotation that combines three annotations:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = {
    @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
    @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class)
})
public @interface SpringBootApplication {
    // ...
}
```

### 1. @SpringBootConfiguration
Marks the class as a configuration class (specialization of `@Configuration`). It registers the class as a source of bean definitions.

### 2. @EnableAutoConfiguration
The heart of Spring Boot magic. It tells Spring Boot to "guess" how you want Spring configured based on the dependencies on the classpath.

### 3. @ComponentScan
Enables component scanning for the package **of the annotated class** and all its sub-packages.

```java
@SpringBootApplication
public class Application {
    // Scans com.example and all sub-packages:
    // com.example.controller, com.example.service, etc.
}
```

### The Main Class Package Matters

Because component scanning starts at the package of the main class, the main class **must** be at a parent package of all components:

```
com.example
├── Application.java          ← @SpringBootApplication here
├── controller/
│   └── UserController.java   ← auto-scanned ✓
├── service/
│   └── UserService.java      ← auto-scanned ✓
└── repository/
    └── UserRepository.java   ← auto-scanned ✓
```

```java
// ❌ WRONG — main class in a sub-package
package com.example.app;

@SpringBootApplication
public class Application { }

package com.example.controller;   // NOT scanned!

@RestController
public class UserController { }
```

**Fix:**

```java
// ✅ Move main class to the top-level package
package com.example;

@SpringBootApplication
public class Application { }
```

---

## Auto-Configuration Mechanism

### How Auto-Configuration Works

1. `@EnableAutoConfiguration` imports `AutoConfigurationImportSelector`
2. It reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Spring Boot 3+) or `spring.factories` (older versions)
3. Candidate configuration classes are filtered by **conditions**
4. Only matching configurations create beans

```properties
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration
org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration
```

### Conditional Annotations

Auto-configuration classes are guarded by conditions so they only apply when appropriate:

| Annotation | Applies when... |
|------------|-----------------|
| `@ConditionalOnClass` | A class is on the classpath |
| `@ConditionalOnMissingClass` | A class is absent |
| `@ConditionalOnBean` | A bean is present |
| `@ConditionalOnMissingBean` | A bean is absent |
| `@ConditionalOnProperty` | A property has a specific value |
| `@ConditionalOnWebApplication` | Application is a web app |
| `@ConditionalOnExpression` | A SpEL expression is true |
| `@ConditionalOnJava` | A specific Java version |

```java
@AutoConfiguration
@ConditionalOnClass({ DataSource.class, JdbcTemplate.class })
@ConditionalOnSingleCandidate(DataSource.class)
public class JdbcTemplateAutoConfiguration {
    // Only configured when DataSource is on classpath
}
```

### The Order of Precedence

User-defined beans **always win** over auto-configured beans, thanks to `@ConditionalOnMissingBean`:

```java
@Bean
@ConditionalOnMissingBean
public RestTemplateBuilder restTemplateBuilder() {
    return new RestTemplateBuilder();
}
```

If you define your own `RestTemplateBuilder` bean, Spring Boot's default is skipped.

### Example: Tracing Auto-Configuration

Add `spring-boot-starter-data-jpa` and Spring Boot automatically:

1. Detects `DataSource` class on the classpath
2. Detects no `DataSource` bean defined by you
3. Creates an embedded H2 database or configures from properties
4. Creates `EntityManagerFactory`, `TransactionManager`, JPA repositories

**You never wrote a single configuration line.**

### Disabling Auto-Configuration

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
public class Application { }
```

```properties
# Or via property
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

### Enabling Debug Mode

```properties
debug=true
```

This logs the **auto-configuration report** showing:
- **Positive matches**: auto-configurations that were applied
- **Negative matches**: auto-configurations that were skipped and why

```text
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource'
      - @ConditionalOnMissingBean did not find any beans

   JmsAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'javax.jms.Message'
```

---

## Starter Dependencies

**Starters** are opinionated dependency descriptors. They are empty JARs whose only purpose is to pull in a curated, version-compatible set of transitive dependencies.

### Naming Convention

- Official starters: `spring-boot-starter-*`
- Third-party starters: `*-spring-boot-starter`

### Common Starters

| Starter | What it provides |
|---------|-----------------|
| `spring-boot-starter` | Core starter: auto-configuration, logging, YAML |
| `spring-boot-starter-web` | Spring MVC, embedded Tomcat, JSON |
| `spring-boot-starter-webflux` | Reactive web with Netty |
| `spring-boot-starter-data-jpa` | Spring Data JPA + Hibernate |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-test` | JUnit, Mockito, AssertJ, Spring Test |
| `spring-boot-starter-actuator` | Production monitoring |
| `spring-boot-starter-validation` | Bean Validation |
| `spring-boot-starter-aop` | AspectJ + Spring AOP |
| `spring-boot-starter-jdbc` | JDBC + HikariCP |
| `spring-boot-starter-data-redis` | Redis integration |
| `spring-boot-starter-data-mongodb` | MongoDB integration |
| `spring-boot-starter-amqp` | RabbitMQ messaging |
| `spring-boot-starter-thymeleaf` | Thymeleaf templating |

### Starter Example

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

This single starter pulls in:
- `spring-web` and `spring-webmvc`
- `tomcat-embed-core` (embedded Tomcat)
- `jackson-databind` (JSON serialization)
- `hibernate-validator` (validation)
- `spring-boot-starter` (core + logging)
- `spring-boot-starter-json`

All with versions managed by the Spring Boot BOM (Bill of Materials).

### Version Management via BOM

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.0</version>
    <relativePath/>
</parent>
```

Or without a parent (for multi-module projects):

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.3.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## Embedded Servers

Spring Boot packages applications as **executable JARs** that include an embedded web server. This changes deployment from "deploy WAR to a container" to "run a self-contained process."

### Supported Servers

| Server | Default for | Starter |
|--------|------------|---------|
| **Tomcat** | Servlet (default) | `spring-boot-starter-tomcat` (included in web starter) |
| **Jetty** | Servlet | `spring-boot-starter-jetty` |
| **Undertow** | Servlet | `spring-boot-starter-undertow` |
| **Netty** | Reactive (WebFlux) | included in webflux starter |

### Switching to Jetty

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

### Server Configuration

```properties
# Change port
server.port=9090

# Bind to all interfaces
server.address=0.0.0.0

# Context path
server.servlet.context-path=/api

# Session timeout
server.servlet.session.timeout=30m

# Tomcat thread pool
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10

# Connection timeout
server.tomcat.connection-timeout=20s

# Max request size
server.tomcat.max-http-form-post-size=2MB
```

```yaml
# application.yml equivalent
server:
  port: 9090
  address: 0.0.0.0
  servlet:
    context-path: /api
  tomcat:
    threads:
      max: 200
      min-spare: 10
```

### Random Port (for tests)

```properties
server.port=0
```

A random available port is chosen, useful for integration tests.

### Building an Executable JAR

```bash
mvn clean package
java -jar target/myapp-0.0.1-SNAPSHOT.jar
```

The JAR's structure nests dependencies under `BOOT-INF/lib/`:

```
myapp.jar
├── META-INF/
│   └── MANIFEST.MF          ← Main-Class: JarLauncher
├── BOOT-INF/
│   ├── classes/             ← your application classes
│   └── lib/                 ← all dependencies
└── org/springframework/boot/loader/
    └── JarLauncher.class
```

---

## Spring Boot DevTools

`spring-boot-starter-devtools` adds development-time conveniences. It's **automatically disabled in production**.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

### Features

1. **Automatic Restart** — watches classpath; restarts on change
2. **LiveReload** — triggers browser refresh (needs browser extension)
3. **Property defaults** — caching disabled for templates/static resources
4. **Global settings** — `~/.spring-boot-devtools.properties`
5. **Remote debug tunnel** — connect to a remote app

### Automatic Restart

When a classpath file changes, DevTools restarts the application automatically. It uses **two classloaders**:
- **Base classloader**: loads unchanged dependencies (never restarts)
- **Restart classloader**: loads your application classes (restarts on change)

This makes restarts much faster than a full JVM restart.

```properties
# Exclude directories from triggering restart
spring.devtools.restart.exclude=static/**,public/**

# Disable automatic restart
spring.devtools.restart.enabled=false

# Add a trigger file: restart only when this file changes
spring.devtools.restart.trigger-file=.trigger
```

---

## SpringApplication & Application Runner

### SpringApplication

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(Application.class);
    app.setBannerMode(Banner.Mode.OFF);
    app.run(args);
}
```

### The Startup Sequence

When `SpringApplication.run()` executes:

1. Creates a `SpringApplication` instance
2. Determines application type (servlet, reactive, or none)
3. Loads `ApplicationContextInitializer` implementations
4. Loads `ApplicationListener` implementations
5. Deduces the main application class
6. Creates and refreshes the `ApplicationContext`
7. Scans for beans, triggers auto-configuration
8. Starts the embedded web server
9. Publishes application events

### Application Events

```java
@Component
public class StartupLogger {

    @EventListener(ApplicationReadyEvent.class)
    public void onReady() {
        System.out.println("Application is ready to serve requests");
    }

    @EventListener(ContextRefreshedEvent.class)
    public void onContextRefreshed() {
        System.out.println("Context refreshed");
    }

    @EventListener(ApplicationFailedEvent.class)
    public void onFailure() {
        System.out.println("Application failed to start");
    }
}
```

### CommandLineRunner vs ApplicationRunner

Both run once after the context is loaded, ideal for startup data seeding:

```java
@Component
@Order(1)
public class DataSeeder implements CommandLineRunner {

    private final UserRepository userRepository;

    public DataSeeder(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public void run(String... args) {
        userRepository.save(new User("admin@example.com"));
    }
}
```

**Difference:**

| Interface | Arguments received |
|-----------|-------------------|
| `CommandLineRunner` | Raw `String... args` |
| `ApplicationRunner` | Parsed `ApplicationArguments` (options, non-options) |

```java
@Component
public class MyRunner implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) {
        // --name=John becomes an option
        List<String> names = args.getOptionValues("name");
        List<String> nonOptions = args.getNonOptionArgs();
    }
}
```

```bash
java -jar app.jar --name=John file1.txt
```

### Customizing the Banner

```properties
spring.banner.location=classpath:banner.txt
spring.main.banner-mode=off
```

---

## Creating Custom Starters

A custom starter packages your library's auto-configuration plus dependencies, so consumers get automatic setup.

### Starter Structure

```
my-library-spring-boot-starter/
├── pom.xml                       ← brings in autoconfigure module
└── my-library-spring-boot-autoconfigure/
    ├── pom.xml
    └── src/main/
        ├── java/com/example/library/
        │   ├── MyLibraryAutoConfiguration.java
        │   ├── MyLibraryProperties.java
        │   └── MyLibraryService.java
        └── resources/META-INF/spring/
            └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

### 1. Properties Class

```java
@ConfigurationProperties(prefix = "my-library")
public class MyLibraryProperties {

    private boolean enabled = true;
    private String prefix = "Hello";
    private int timeoutMs = 5000;

    // getters and setters
}
```

### 2. Auto-Configuration

```java
@AutoConfiguration
@ConditionalOnClass(MyLibraryService.class)
@EnableConfigurationProperties(MyLibraryProperties.class)
@ConditionalOnProperty(prefix = "my-library", name = "enabled", havingValue = "true", matchIfMissing = true)
public class MyLibraryAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public MyLibraryService myLibraryService(MyLibraryProperties properties) {
        return new MyLibraryService(properties.getPrefix(), properties.getTimeoutMs());
    }
}
```

### 3. Register the Auto-Configuration

```properties
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.library.MyLibraryAutoConfiguration
```

### 4. Consumer Usage

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>my-library-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

```properties
my-library.enabled=true
my-library.prefix=Welcome
my-library.timeout-ms=3000
```

The consumer just injects `MyLibraryService` — zero configuration.

### Starter Naming Conventions

- `my-library-spring-boot-starter`: the starter users depend on
- `my-library-spring-boot-autoconfigure`: the module with auto-configuration
- Property prefix: your library's name in kebab-case (`my-library.*`)

---

## Best Practices & Common Pitfalls

### Best Practices

- ✅ Place the main class at the top-level package
- ✅ Use starters instead of manually assembling dependencies
- ✅ Rely on auto-configuration; override only when needed
- ✅ Use `@ConfigurationProperties` over `@Value` for grouped config
- ✅ Externalize environment-specific config (profiles, env vars)
- ✅ Keep DevTools as a runtime/optional dependency
- ✅ Use the BOM for consistent dependency versions

### Common Pitfalls

1. **Main class in the wrong package** — beans silently not scanned
   ```java
   // Application in com.example.app won't scan com.example.service
   ```

2. **Two DataSources or JPA vendors** on the classpath cause ambiguity
   ```text
   Failed to configure a DataSource: 'url' attribute is not specified
   ```
   Fix: provide `spring.datasource.url` or exclude the DataSource auto-config.

3. **Forgetting `@ConditionalOnMissingBean` in custom auto-config** — your bean clobbers the user's

4. **Assuming DevTools works in production** — it's excluded by packaging rules

5. **Mixing starters with incompatible versions** — always inherit the BOM

6. **Startup slowness from component scanning everything** — narrow `@ComponentScan` base packages when needed

7. **Using `@Autowired` field injection** in a Boot app — prefer constructor injection

---

## Key Takeaways

- ✅ Spring Boot is Spring + opinionated defaults + auto-configuration
- ✅ `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`
- ✅ Auto-configuration is conditional and always yields to user-defined beans
- ✅ Starters bundle version-compatible dependencies
- ✅ Embedded servers make deployment a single executable JAR
- ✅ DevTools speeds up development but never ships to production
- ✅ Custom starters package auto-configuration for reuse across teams

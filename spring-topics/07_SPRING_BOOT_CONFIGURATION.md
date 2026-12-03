# Spring Boot Configuration

## Table of Contents
- [application.properties vs application.yml](#applicationproperties-vs-applicationyml)
- [@Value vs @ConfigurationProperties](#value-vs-configurationproperties)
- [Spring Profiles](#spring-profiles)
- [Property Precedence](#property-precedence)
- [Externalized Configuration](#externalized-configuration)
- [Spring Boot Actuator](#spring-boot-actuator)
- [Configuration Processor](#configuration-processor)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## application.properties vs application.yml

Spring Boot reads configuration from `application.properties` or `application.yml` (YAML). Both are valid; you can even mix them, though the YAML file takes precedence when the same property is defined in both (files on the classpath are loaded in order: `application.properties` first, then `application.yml`).

### application.properties

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
spring.jpa.hibernate.ddl-auto=update
app.retry.max-attempts=3
app.retry.backoff-ms=1000
```

**Pros:**
- Flat and simple for a handful of properties
- Most examples and documentation use it

**Cons:**
- Repetitive prefixes
- No natural way to express nesting/lists

### application.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: secret
  jpa:
    hibernate:
      ddl-auto: update

app:
  retry:
    max-attempts: 3
    backoff-ms: 1000
```

**Pros:**
- Hierarchical, readable structure
- Native lists and maps

**Cons:**
- Indentation is significant (2 spaces — never tabs)
- Slightly harder to search

### YAML Lists and Maps

```yaml
app:
  hosts:
    - host1.example.com
    - host2.example.com
  features:
    caching: true
    tracing: false
  timeout-map:
    fast: 100
    slow: 5000
```

```properties
# Equivalent in .properties
app.hosts[0]=host1.example.com
app.hosts[1]=host2.example.com
app.features.caching=true
app.features.tracing=false
```

### Multi-Document YAML

YAML supports multiple documents separated by `---`, often combined with profiles:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://prod-db:3306/mydb
```

### Relaxed Binding

Property names are flexible — all of these bind to the same `myService.maxRetries` field:

```properties
my-service.max-retries=5
my_service.max_retries=5
myService.maxRetries=5
MYSERVICE_MAXRETRIES=5        # env-var style (uppercase)
```

---

## @Value vs @ConfigurationProperties

### @Value

Injects a single property value, with optional SpEL and defaults:

```java
@Component
public class EmailService {

    @Value("${app.email.smtp-host}")
    private String smtpHost;

    @Value("${app.email.port:25}")              // default if missing
    private int port;

    @Value("${app.email.enabled:false}")
    private boolean enabled;

    @Value("#{systemProperties['user.home']}")  // SpEL
    private String userHome;
}
```

**Limitations of @Value:**
- ❌ No type-safe grouping (one property at a time)
- ❌ No validation support
- ❌ Repetitive annotations
- ❌ Not IDE-friendly (string keys, no navigation)

### @ConfigurationProperties

Binds a whole prefix to a structured, type-safe POJO:

```java
@Component
@ConfigurationProperties(prefix = "app.email")
@Validated
public class EmailProperties {

    @NotBlank
    private String smtpHost;

    @Min(1) @Max(65535)
    private int port = 25;

    private boolean enabled;
    private List<String> recipients = new ArrayList<>();
    private Map<String, Integer> timeouts = new HashMap<>();

    // getters and setters (required for binding)
}
```

```properties
app.email.smtp-host=smtp.mailtrap.io
app.email.port=2525
app.email.enabled=true
app.email.recipients[0]=admin@example.com
app.email.recipients[1]=ops@example.com
```

### Enabling @ConfigurationProperties

Three ways to register a properties class:

**Option 1 — @Component (simplest):**

```java
@Component
@ConfigurationProperties(prefix = "app.email")
public class EmailProperties { /* ... */ }
```

**Option 2 — @EnableConfigurationProperties (cleaner, no scanning dependency):**

```java
@Configuration
@EnableConfigurationProperties(EmailProperties.class)
public class AppConfig { }
```

**Option 3 — @ConfigurationPropertiesScan (scans a package):**

```java
@SpringBootApplication
@ConfigurationPropertiesScan("com.example.config")
public class Application { }
```

### Using Records (Java 16+)

Spring Boot 3 supports constructor binding with records:

```java
@ConfigurationProperties(prefix = "app.email")
public record EmailProperties(
        String smtpHost,
        @DefaultValue("25") int port,
        boolean enabled) {
}
```

### Comparison

| Feature | @Value | @ConfigurationProperties |
|---------|--------|-------------------------|
| Single property | ✅ Simple | Overkill |
| Grouped properties | ❌ Repetitive | ✅ Perfect |
| Type safety | ❌ String keys | ✅ Typed fields |
| Validation | ❌ Manual | ✅ Bean Validation |
| Relaxed binding | ✅ | ✅ |
| SpEL | ✅ | ❌ |
| IDE navigation | ❌ | ✅ |
| Default values | Inline `:default` | Field initializers |

**Rule of thumb:** use `@ConfigurationProperties` for grouped/domain config, `@Value` for one-off simple values.

---

## Spring Profiles

Profiles allow **different configuration for different environments** (dev, test, prod).

### Defining Profile-Specific Files

```
application.yml              ← common config
application-dev.yml          ← development
application-test.yml         ← testing
application-prod.yml         ← production
```

```yaml
# application.yml (common)
spring:
  application:
    name: order-service
---
# application-prod.yml
spring:
  datasource:
    url: ${DB_URL}
logging:
  level:
    root: WARN
```

### Activating Profiles

```properties
# application.properties
spring.profiles.active=dev
```

```bash
# Command line
java -jar app.jar --spring.profiles.active=prod
```

```bash
# Environment variable
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

```yaml
# Programmatically
SpringApplication app = new SpringApplication(Application.class);
app.setAdditionalProfiles("prod");
app.run(args);
```

### @Profile Annotation

Conditionally register beans per profile:

```java
@Configuration
public class DataSourceConfig {

    @Bean
    @Profile("dev")
    public DataSource devDataSource() {
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .build();
    }

    @Bean
    @Profile("prod")
    public DataSource prodDataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(System.getenv("DB_URL"));
        return ds;
    }
}
```

```java
// Negation: active when NOT prod
@Profile("!prod")
```

```java
// Multiple: active for either
@Profile({"dev", "test"})
```

### Profile-Specific @Value

```yaml
# application.yml
app:
  greeting: Hello from default
---
spring:
  config:
    activate:
      on-profile: dev
app:
  greeting: Hello from dev
```

```java
@Value("${app.greeting}")
private String greeting;
```

### Testing with Profiles

```java
@SpringBootTest
@ActiveProfiles("test")
class OrderServiceTest {
    // uses application-test.yml + @Profile("test") beans
}
```

---

## Property Precedence

Spring Boot has a well-defined order for property sources. **Higher in the list overrides lower** (from highest to lowest):

1. DevTools global settings (`~/.spring-boot-devtools.properties`)
2. `@TestPropertySource` annotations on tests
3. Properties attribute on `@SpringBootTest` tests
4. Command-line arguments (`--server.port=8081`)
5. `SPRING_APPLICATION_JSON` (inline JSON in env var)
6. `ServletConfig` init parameters
7. `ServletContext` init parameters
8. JNDI attributes (`java:comp/env`)
9. Java System properties (`System.getProperties()`)
10. OS environment variables
11. `RandomValuePropertySource` (`random.*`)
12. Profile-specific files (`application-{profile}.yml`)
13. Profile-specific files outside the packaged JAR
14. Packaged `application.yml`
15. Packaged `application.properties`
16. `@PropertySource` annotations on `@Configuration` classes
17. Default properties (`SpringApplication.setDefaultProperties`)

### Key Examples

```bash
# Command-line wins over everything in the file
java -jar app.jar --server.port=9999
```

```bash
# Environment variable wins over the file
export SERVER_PORT=8888
java -jar app.jar
```

```bash
# Inline JSON
SPRING_APPLICATION_JSON='{"server.port":7777}' java -jar app.jar
```

### The 15 Sources in Practice

| Source | Example | Typical use |
|--------|---------|-------------|
| Command line | `--server.port=9090` | One-off overrides |
| `SPRING_APPLICATION_JSON` | JSON env var | Containers/CI |
| System properties | `-Dserver.port=9090` | JVM-level |
| OS env vars | `SERVER_PORT=9090` | Docker/Kubernetes |
| Profile files | `application-prod.yml` | Environment config |
| Packaged files | `application.yml` | Defaults |

### `random.*` Properties

```properties
app.secret=${random.uuid}
app.port=${random.int(1024,65535)}
app.long=${random.long}
app.value=${random.value}
```

---

## Externalized Configuration

Externalizing configuration means the same build artifact behaves differently in each environment **without rebuilding**.

### Common Externalization Patterns

#### 1. Command-line arguments

```bash
java -jar app.jar --spring.datasource.url=jdbc:mysql://prod:3306/db
```

#### 2. Environment variables (Kubernetes/Docker)

```yaml
# Kubernetes ConfigMap → env vars
env:
  - name: SPRING_DATASOURCE_URL
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: url
```

Spring Boot maps env vars to properties via **relaxed binding**: `SPRING_DATASOURCE_URL` → `spring.datasource.url`.

#### 3. External files

```bash
# Load config from a location outside the JAR
java -jar app.jar --spring.config.location=file:/etc/config/
```

```properties
# Or additional locations (higher precedence than defaults)
spring.config.additional-location=optional:file:./config/
```

```bash
# Spring Boot automatically reads ./config/ and ./ (working directory)
java -jar app.jar
# Loads: ./config/application.yml, then ./application.yml, then classpath
```

#### 4. Placeholders

Resolve values from other properties or env vars:

```properties
app.db.url=${DB_URL:jdbc:mysql://localhost:3306/defaultdb}
app.db.username=${DB_USERNAME:root}
```

#### 5. @PropertySource

Load arbitrary property files:

```java
@Configuration
@PropertySource("classpath:custom.properties")
@PropertySource(value = "file:${app.config.path}", ignoreResourceNotFound = true)
public class AppConfig { }
```

### Configuration via Spring Cloud Config (advanced)

For microservices, a config server centralizes configuration:

```yaml
spring:
  config:
    import: "configserver:http://config-server:8888"
  cloud:
    config:
      uri: http://config-server:8888
```

---

## Spring Boot Actuator

Actuator exposes **production-ready endpoints** for monitoring and managing a running application.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Common Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/actuator/health` | Application health status |
| `/actuator/info` | Custom application info |
| `/actuator/metrics` | Runtime metrics (JVM, HTTP, DB) |
| `/actuator/env` | Environment properties |
| `/actuator/beans` | Loaded Spring beans |
| `/actuator/mappings` | Request mappings |
| `/actuator/loggers` | View/modify log levels at runtime |
| `/actuator/threaddump` | Thread dump |
| `/actuator/heapdump` | Heap dump download |
| `/actuator/prometheus` | Metrics in Prometheus format |

### Enabling and Exposing Endpoints

By default only `health` is exposed over HTTP. Configure exposure:

```properties
# Expose everything
management.endpoints.web.exposure.include=*

# Expose only specific endpoints
management.endpoints.web.exposure.include=health,info,metrics

# Exclude from everything
management.endpoints.web.exposure.exclude=env,beans
```

### Health Checks

```json
// GET /actuator/health
{
  "status": "UP",
  "components": {
    "db": { "status": "UP", "details": { "database": "MySQL", "validationQuery": "isValid()" } },
    "diskSpace": { "status": "UP" }
  }
}
```

**Custom health indicator:**

```java
@Component
public class OrderServiceHealthIndicator implements HealthIndicator {

    private final OrderService orderService;

    public OrderServiceHealthIndicator(OrderService orderService) {
        this.orderService = orderService;
    }

    @Override
    public Health health() {
        try {
            orderService.ping();
            return Health.up()
                    .withDetail("service", "OrderService")
                    .withDetail("healthy", true)
                    .build();
        } catch (Exception e) {
            return Health.down()
                    .withDetail("service", "OrderService")
                    .withDetail("error", e.getMessage())
                    .build();
        }
    }
}
```

### Custom Metrics with Micrometer

```java
@Service
public class OrderService {

    private final Counter ordersCreated =
            Metrics.counter("orders.created.total");

    private final Timer createTimer =
            Metrics.timer("orders.create.duration");

    public Order create(Order order) {
        return createTimer.record(() -> {
            ordersCreated.increment();
            return repository.save(order);
        });
    }
}
```

```properties
# Show detailed metrics
management.endpoint.health.show-details=always
management.endpoint.metrics.enabled=true
```

### Actuator Security

```java
@Configuration
public class ActuatorSecurity {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.securityMatcher("/actuator/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().hasRole("ADMIN"))
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

---

## Configuration Processor

The **spring-boot-configuration-processor** generates metadata for `@ConfigurationProperties` classes, enabling IDE autocomplete and documentation for your custom properties.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

### Generated Metadata

```java
@ConfigurationProperties(prefix = "app.retry")
public class RetryProperties {

    /**
     * Maximum number of retry attempts.
     */
    private int maxAttempts = 3;

    /**
     * Delay between retries in milliseconds.
     */
    private long backoffMs = 1000;

    /**
     * Whether retries are enabled.
     */
    private boolean enabled = true;
}
```

The processor generates `META-INF/spring-configuration-metadata.json`:

```json
{
  "properties": [
    {
      "name": "app.retry.max-attempts",
      "type": "java.lang.Integer",
      "description": "Maximum number of retry attempts.",
      "defaultValue": 3
    },
    {
      "name": "app.retry.backoff-ms",
      "type": "java.lang.Long",
      "description": "Delay between retries in milliseconds.",
      "defaultValue": 1000
    }
  ]
}
```

This gives IDE autocomplete and tooltips for `app.retry.*` in `application.yml`.

### Javadoc = Documentation

Use meaningful Javadoc on fields — it becomes the property description. Add `@DeprecatedConfigurationProperty` for deprecated options:

```java
/**
 * Deprecated: use {@code app.retry.backoff-ms} instead.
 */
@DeprecatedConfigurationProperty
public long getBackoff() {
    return backoffMs;
}
```

---

## Best Practices & Common Pitfalls

### Best Practices

- ✅ Use YAML for nested config, properties for flat config
- ✅ Prefer `@ConfigurationProperties` for grouped settings
- ✅ Use profiles for every environment (dev/test/prod)
- ✅ Externalize secrets (env vars, Vault) — never hard-code passwords
- ✅ Use relaxed binding consistently (kebab-case in files)
- ✅ Expose only needed Actuator endpoints and secure them
- ✅ Add the configuration processor for IDE support
- ✅ Use `${PLACEHOLDER:default}` for deploy-time overrides

### Common Pitfalls

1. **Mixing tabs and spaces in YAML** — causes parse errors; use 2 spaces

2. **Forgetting getters/setters** on `@ConfigurationProperties` classes — binding silently fails
   ```java
   // Field without setter → property never bound
   private String smtpHost;   // ❌ needs getter/setter (or use a record)
   ```

3. **Assuming precedence incorrectly** — remember: command line > env vars > profile files > packaged files

4. **`@Value` with a required property that's missing** → startup failure
   ```text
   Could not resolve placeholder 'app.key'
   ```
   Fix: provide a default (`:defaultValue`) or define the property.

5. **Exposing all Actuator endpoints in production** — leaks env/beans/threaddump

6. **Placing secrets in `application.yml`** committed to source control

7. **Profile typo** — `spring.profiles.active=prodction` silently falls back to default

8. **Env var mapping surprises** — `SERVER_PORT` works, but `serverPort` does not (env vars are uppercase with underscores)

---

## Key Takeaways

- ✅ `application.properties` is flat; `application.yml` supports nesting and lists
- ✅ `@ConfigurationProperties` gives type-safe, validated, grouped binding
- ✅ Profiles isolate environment-specific configuration
- ✅ Precedence: command line > env vars > profile files > packaged files
- ✅ Externalized config lets one artifact run in every environment
- ✅ Actuator provides health, metrics, and runtime management endpoints
- ✅ The configuration processor powers IDE autocomplete for custom properties

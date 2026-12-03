# Spring Testing

## Table of Contents
- [Testing Strategy](#testing-strategy)
- [@SpringBootTest](#springboottest)
- [@WebMvcTest](#webmvctest)
- [@DataJpaTest](#datajpatest)
- [@RestClientTest](#restclienttest)
- [MockMvc](#mockmvc)
- [@MockBean vs @Mock](#mockbean-vs-mock)
- [TestRestTemplate](#testresttemplate)
- [WebTestClient](#webtestclient)
- [@TestConfiguration](#testconfiguration)
- [@DirtiesContext](#dirtiescontext)
- [Testcontainers](#testcontainers)
- [Testing Best Practices](#testing-best-practices)

---

## Testing Strategy

### The Testing Pyramid

```
        ▲
       / \
      /   \
     / E2E \          ← few, slow, full stack
    /-------\
   / INTEG.  \        ← service + DB + Spring context
  /-----------\
 /   UNIT      \      ← many, fast, isolated
/---------------\
```

| Layer | Scope | Speed | Count | Tool |
|-------|-------|-------|-------|------|
| **Unit** | Single class | ms | Many | JUnit + Mockito |
| **Integration** | Spring context + slices | s | Some | `@SpringBootTest`, `@DataJpaTest` |
| **E2E** | Full system | min | Few | Testcontainers, Selenium |

### Test Dependencies

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

This starter includes:
- **JUnit 5** (Jupiter)
- **Mockito** — mocking
- **AssertJ** — fluent assertions
- **Hamcrest** — matchers
- **JSONassert / JsonPath** — JSON assertions
- **Spring Test & Spring Boot Test** — context, slices

### A Practical Testing Approach

1. Unit-test services with Mockito mocks
2. Slice-test web/controllers with `@WebMvcTest`
3. Slice-test repositories with `@DataJpaTest`
4. Integration-test critical paths with `@SpringBootTest` + Testcontainers
5. E2E-test user journeys sparingly

---

## @SpringBootTest

`@SpringBootTest` boots the **full application context** — the closest thing to running the real app.

### Basic Usage

```java
@SpringBootTest
class OrderServiceIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Test
    void createsOrder() {
        Order order = new Order("P-100", 2);
        Order saved = orderService.create(order);

        assertThat(saved.getId()).isNotNull();
        assertThat(saved.getStatus()).isEqualTo(OrderStatus.CREATED);
    }
}
```

### webEnvironment Options

| Value | Behavior |
|-------|----------|
| `MOCK` (default) | Mock servlet environment, no real server |
| `RANDOM_PORT` | Real embedded server on a random port |
| `DEFINED_PORT` | Real embedded server on `server.port` |
| `NONE` | No web environment |

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ApiIntegrationTest {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void healthEndpointResponds() {
        ResponseEntity<String> response = restTemplate
                .getForEntity("/actuator/health", String.class);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}
```

### Properties Overrides

```java
@SpringBootTest(properties = {
    "spring.datasource.url=jdbc:h2:mem:testdb",
    "spring.jpa.hibernate.ddl-auto=create-drop",
    "app.feature.x=false"
})
class ConfigOverrideTest { /* ... */ }
```

### Customizing the Context

```java
@SpringBootTest(classes = {Application.class, TestConfig.class})
@ActiveProfiles("test")
class ProfiledTest { /* ... */ }
```

### Caching

Spring **caches** the application context across tests — same configuration = reused context (much faster).

---

## @WebMvcTest

`@WebMvcTest` loads **only the web layer** — controllers, filters, advice — not services or repositories. It auto-configures `MockMvc`.

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean                      // replaces the real UserService
    private UserService userService;

    @Test
    void returnsUser() throws Exception {
        given(userService.getUser(1L))
                .willReturn(new User(1L, "john@example.com"));

        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.email").value("john@example.com"));
    }
}
```

**What's loaded:** `@Controller`, `@ControllerAdvice`, `@RestControllerAdvice`, `JsonComponent`, `Filter`, `WebMvcConfigurer`, `HandlerMethodArgumentResolver`.

**What's NOT loaded:** `@Service`, `@Repository`, `@Component` (regular beans), JPA/security auto-config. This keeps tests fast and focused.

### Common @WebMvcTest Assertions

```java
mockMvc.perform(post("/api/users")
        .contentType(MediaType.APPLICATION_JSON)
        .content("{\"email\":\"john@example.com\"}"))
    .andExpect(status().isCreated())
    .andExpect(header().string("Location", containsString("/api/users/")))
    .andExpect(jsonPath("$.email").value("john@example.com"));
```

---

## @DataJpaTest

`@DataJpaTest` tests the **JPA layer** — repositories and entity mappings — using an embedded in-memory database by default (H2).

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private TestEntityManager entityManager;   // JPA helper

    @Test
    void findByEmailReturnsUser() {
        User user = new User("john@example.com", "John");
        entityManager.persistAndFlush(user);

        Optional<User> found = userRepository.findByEmail("john@example.com");

        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("John");
    }

    @Test
    void derivedQueryFindsActiveUsers() {
        entityManager.persistAndFlush(new User("a@x.com", "Active", true));
        entityManager.persistAndFlush(new User("b@x.com", "Inactive", false));

        List<User> active = userRepository.findByActiveTrue();

        assertThat(active).hasSize(1);
    }
}
```

### Key Behaviors

- ✅ Rolls back each test transaction automatically
- ✅ Uses an embedded DB by default (replace with Testcontainers for realism)
- ✅ Only loads JPA components — fast startup

### Using a Real Database

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class UserRepositoryRealDbTest {

    @Container
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    // ...
}
```

---

## @RestClientTest

`@RestClientTest` tests components that use `RestTemplate`/`RestClient`/`RestClient.Builder` by mocking the HTTP layer with **MockRestServiceServer** — no real network.

```java
@RestClientTest(ExternalApiClient.class)
class ExternalApiClientTest {

    @Autowired
    private ExternalApiClient client;

    @Autowired
    private MockRestServiceServer server;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void fetchesWeather() throws Exception {
        String body = objectMapper.writeValueAsString(new Weather(25, "Sunny"));

        server.expect(requestTo("https://api.weather.com/v1/current?city=London"))
                .andExpect(method(HttpMethod.GET))
                .andRespond(withSuccess(body, MediaType.APPLICATION_JSON));

        Weather weather = client.getCurrent("London");

        assertThat(weather.getTemp()).isEqualTo(25);
        server.verify();
    }
}
```

### Failure Simulation

```java
server.expect(requestTo(containsString("/v1/current")))
      .andRespond(withServerError());   // 500

assertThatThrownBy(() -> client.getCurrent("London"))
        .isInstanceOf(HttpServerErrorException.class);
```

---

## MockMvc

`MockMvc` tests controllers **without a real HTTP server** — requests are dispatched in-process.

### Standalone Setup (unit-style)

```java
class UserControllerStandaloneTest {

    private MockMvc mockMvc;

    @BeforeEach
    void setUp() {
        UserService userService = mock(UserService.class);
        mockMvc = MockMvcBuilders
                .standaloneSetup(new UserController(userService))
                .setControllerAdvice(new GlobalExceptionHandler())
                .build();
    }
}
```

### WebAppContext Setup (integration-style)

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerMvcTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void listUsers() throws Exception {
        mockMvc.perform(get("/api/users"))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON))
                .andExpect(jsonPath("$[0].name").value("John"));
    }
}
```

### Full Request Vocabulary

```java
mockMvc.perform(
        post("/api/orders")
            .contentType(MediaType.APPLICATION_JSON)
            .header("X-Trace-Id", "abc123")
            .param("source", "web")
            .content("{\"product\":\"P-1\"}")
    )
    .andExpect(status().isCreated())
    .andExpect(header().exists("Location"))
    .andExpect(cookie().value("session", notNullValue()))
    .andExpect(jsonPath("$.id", is(1)))
    .andExpect(jsonPath("$.items", hasSize(2)))
    .andExpect(content().json("{...}"))
    .andDo(print());   // log request/response
```

### Verifying Service Interactions

```java
mockMvc.perform(delete("/api/users/5"))
        .andExpect(status().isNoContent());

then(userService).should().deleteUser(5L);
```

---

## @MockBean vs @Mock

### @Mock (Mockito)

A pure Mockito mock, created and injected via `@ExtendWith(MockitoExtension.class)`:

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void getActiveUsers() {
        given(userRepository.findByActiveTrue())
                .willReturn(List.of(new User("john")));

        assertThat(userService.getActiveUsers()).hasSize(1);
    }
}
```

**Use for:** pure unit tests without Spring.

### @MockBean (Spring Boot)

Registers a mock **in the Spring context**, replacing the real bean everywhere:

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @MockBean          // replaces the real UserService bean
    private UserService userService;
}
```

**Use for:** slice/integration tests where Spring wires dependencies.

### Comparison

| Aspect | @Mock | @MockBean |
|--------|-------|-----------|
| Library | Mockito | Spring Boot Test |
| Context | None | Registers in Spring context |
| Replaces bean | N/A | ✅ Replaces real bean |
| Speed | Fast | Adds context cost |
| Use | Unit tests | Slice/context tests |

**Spring Boot 3.4+ note:** `@MockBean` is deprecated in favor of `@MockitoBean` (from `spring-boot-testcontainers` / `spring-framework-test`'s `@MockitoBean`). Use the newer annotation in fresh projects:

```java
@MockitoBean
private UserService userService;
```

---

## TestRestTemplate

`TestRestTemplate` makes **real HTTP calls** to an embedded server — full stack from request to response.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class UserApiIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void createAndRetrieveUser() {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> request =
                new HttpEntity<>("{\"name\":\"John\",\"email\":\"john@x.com\"}", headers);

        ResponseEntity<User> created =
                restTemplate.postForEntity("/api/users", request, User.class);

        assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED);

        ResponseEntity<User> fetched =
                restTemplate.getForEntity("/api/users/" + created.getBody().getId(), User.class);

        assertThat(fetched.getBody().getEmail()).isEqualTo("john@x.com");
    }
}
```

### Features

- ✅ Full HTTP stack (real server, real serialization)
- ✅ Handles basic auth (`new TestRestTemplate("user", "pass")`)
- ✅ Returns `ResponseEntity<T>`
- ⚠️ Slower than MockMvc (real network loopback)

### vs MockMvc

| Aspect | MockMvc | TestRestTemplate |
|--------|---------|------------------|
| Server | None (in-process) | Real embedded server |
| Speed | Fast | Slower |
| Realism | Controller only | Full stack |
| Use | Controller tests | API integration tests |

---

## WebTestClient

`WebTestClient` is the **reactive** test client — works for both WebFlux and Spring MVC apps.

### For WebFlux

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ReactiveUserApiTest {

    @Autowired
    private WebTestClient webTestClient;

    @Test
    void returnsUsers() {
        webTestClient.get()
                .uri("/api/users")
                .exchange()
                .expectStatus().isOk()
                .expectHeader().contentType(MediaType.APPLICATION_JSON)
                .expectBodyList(User.class).hasSize(2);
    }
}
```

### For Spring MVC (without a server)

```java
@SpringBootTest
@AutoConfigureWebTestClient
class UserControllerWebTestClientTest {

    @Autowired
    private WebTestClient webTestClient;

    @Test
    void returnsUser() {
        webTestClient.get()
                .uri("/api/users/{id}", 1L)
                .exchange()
                .expectStatus().isOk()
                .expectBody()
                .jsonPath("$.email").isEqualTo("john@example.com");
    }
}
```

### Fluent Assertions

```java
webTestClient.post()
        .uri("/api/users")
        .contentType(MediaType.APPLICATION_JSON)
        .bodyValue(new CreateUserRequest("John"))
        .exchange()
        .expectStatus().isCreated()
        .expectBody(User.class)
        .value(user -> assertThat(user.getName()).isEqualTo("John"));
```

---

## @TestConfiguration

`@TestConfiguration` defines beans **only for tests**, layered on top of the main configuration.

```java
@TestConfiguration
public class TestConfig {

    @Bean
    public NotificationService notificationService() {
        // test double replacing the real bean
        return new NoOpNotificationService();
    }
}
```

### Ways to Apply

```java
// 1. Import directly
@SpringBootTest
@Import(TestConfig.class)
class OrderServiceTest { /* ... */ }
```

```java
// 2. Static nested class — auto-detected
@SpringBootTest
class OrderServiceTest {

    @TestConfiguration
    static class Config {
        @Bean
        public NotificationService notificationService() {
            return mock(NotificationService.class);
        }
    }
}
```

```java
// 3. Replace a primary bean
@TestConfiguration
public class TestConfig {
    @Bean
    @Primary
    public PaymentGateway testPaymentGateway() {
        return new FakePaymentGateway();
    }
}
```

**Use for:** swapping real beans for fakes/stubs without mocking, or adding test-only infrastructure.

---

## @DirtiesContext

`@DirtiesContext` marks the application context as **dirty** after a test, forcing a fresh context for subsequent tests.

```java
@SpringBootTest
@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_EACH_TEST_METHOD)
class StatefulTest { /* ... */ }
```

### When to Use

- A test mutates singleton state or static state
- A test changes configuration at runtime
- Caching breaks assumptions between tests

### Modes

| Mode | Scope |
|------|-------|
| `METHOD` | After each test method |
| `CLASS` | After the test class |
| `AFTER_EACH_TEST_METHOD` | After each test method (class mode) |
| `BEFORE_EACH_TEST_METHOD` | Before each test method |
| `AFTER_CLASS` | After the class |
| `BEFORE_CLASS` | Before the class |

**Caution:** `@DirtiesContext` is a **performance smell** — it defeats context caching. Prefer cleaning up state in `@BeforeEach`/`@AfterEach` or using `@Transactional` test rollback.

---

## Testcontainers

**Testcontainers** runs real dependencies (PostgreSQL, Redis, Kafka) in Docker containers for realistic integration tests.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
```

### PostgreSQL Example

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine")
                    .withDatabaseName("testdb")
                    .withUsername("test")
                    .withPassword("test");

    @DynamicPropertySource
    static void configure(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private OrderRepository repository;

    @Test
    void savesAndFindsOrder() {
        Order saved = repository.save(new Order("P-1", 3));
        assertThat(repository.findById(saved.getId())).isPresent();
    }
}
```

### Redis Example

```java
@Container
static GenericContainer<?> redis =
        new GenericContainer<>(DockerImageName.parse("redis:7-alpine"))
                .withExposedPorts(6379);

@DynamicPropertySource
static void configure(DynamicPropertyRegistry registry) {
    registry.add("spring.data.redis.host", redis::getHost);
    registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
}
```

### Key Points

- ✅ Real database → catches SQL/dialect issues H2 misses
- ✅ Containers are shared across tests (static + singleton pattern)
- ⚠️ Requires Docker running
- ⚠️ Slower startup (first pull is slow)

### Without Docker: Embedded Databases

```properties
# H2 in-memory (default for @DataJpaTest)
spring.datasource.url=jdbc:h2:mem:testdb;MODE=PostgreSQL
spring.jpa.hibernate.ddl-auto=create-drop
```

**Caution:** H2 ≠ PostgreSQL. Dialect differences (functions, types, `jsonb`) can pass on H2 and fail in production. Use Testcontainers for anything relying on DB-specific behavior.

---

## Testing Best Practices

### Structure Tests Clearly

Use **Given-When-Then** (BDD) naming and AssertJ:

```java
@Test
void givenInsufficientStock_whenCreatingOrder_thenThrowsOutOfStock() {
    // Given
    given(inventoryService.hasStock("P-1", 10)).willReturn(false);

    // When / Then
    assertThatThrownBy(() -> orderService.create(new Order("P-1", 10)))
            .isInstanceOf(OutOfStockException.class)
            .hasMessageContaining("P-1");
}
```

### Use Slices for Speed

| Need | Annotation |
|------|-----------|
| Controller layer | `@WebMvcTest` |
| Repository layer | `@DataJpaTest` |
| REST client | `@RestClientTest` |
| Full context | `@SpringBootTest` |

### Keep Tests Independent

- ✅ Each test sets up its own data
- ✅ Use `@Transactional` rollback or clean up in `@AfterEach`
- ✅ Avoid shared mutable static state
- ✅ Don't rely on test execution order

### Test Isolation Rules

1. One assertion per *behavior* (not necessarily per test)
2. Test behavior, not implementation details
3. Mock external boundaries (DB, HTTP, queues), not domain logic
4. Use meaningful test data — avoid generic "foo"/"bar"
5. Name tests after the behavior they verify

### Common Pitfalls

1. **Overusing `@SpringBootTest`** — slow; use slices when possible
2. **Mocking everything** — tests pass but verify nothing real
3. **H2 instead of real DB** for dialect-sensitive code
4. **Flaky tests from shared state** or execution order
5. **`@DirtiesContext` everywhere** — kills context caching
6. **Ignoring transaction rollback** — test data leaks into other tests
7. **Testing private methods** — test through public API
8. **Hard-coded ports** in `TestRestTemplate` tests (use `RANDOM_PORT` + `@LocalServerPort`)

---

## Key Takeaways

- ✅ Follow the testing pyramid: many unit, fewer integration, fewest E2E
- ✅ `@SpringBootTest` boots the full context; slices load only what's needed
- ✅ `@WebMvcTest` tests controllers with MockMvc; `@DataJpaTest` tests repositories
- ✅ `@Mock` for unit tests; `@MockBean`/`@MockitoBean` replaces beans in a Spring context
- ✅ MockMvc is fast and in-process; TestRestTemplate hits a real server
- ✅ `@TestConfiguration` layers test-only beans over main config
- ✅ Testcontainers gives realistic integration tests with real dependencies
- ✅ Keep tests independent, behavior-focused, and fast

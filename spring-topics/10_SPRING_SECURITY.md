# Spring Security

## Table of Contents
- [Authentication vs Authorization](#authentication-vs-authorization)
- [Security Architecture](#security-architecture)
- [UserDetailsService](#userdetailsservice)
- [Password Encoding](#password-encoding)
- [Method-Level Security](#method-level-security)
- [JWT Authentication](#jwt-authentication)
- [OAuth2 Integration](#oauth2-integration)
- [CORS Configuration](#cors-configuration)
- [CSRF Protection](#csrf-protection)
- [Remember-Me Authentication](#remember-me-authentication)
- [Session Management](#session-management)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## Authentication vs Authorization

| Aspect | Authentication | Authorization |
|--------|---------------|---------------|
| Question | **Who** are you? | **What** can you do? |
| Process | Verify credentials | Check permissions |
| Example | Login with username/password | Check role for an endpoint |
| Failure | 401 Unauthorized | 403 Forbidden |
| Spring | `AuthenticationManager` | `AccessDecisionManager`, `@PreAuthorize` |

```java
// Authentication
UsernamePasswordAuthenticationToken token =
        new UsernamePasswordAuthenticationToken(username, password);
Authentication auth = authenticationManager.authenticate(token);

// Authorization
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { /* ... */ }
```

**Key insight:** authentication must **always** precede authorization — you authorize an *authenticated* principal.

### Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Adding the starter immediately secures the app: a default password is logged at startup, and all endpoints require login.

---

## Security Architecture

### The Filter Chain

Every request passes through a chain of servlet filters. Spring Security installs a single `DelegatingFilterProxy` (the `springSecurityFilterChain`) that delegates to a chain of security filters.

```
Request
  │
  ▼
SecurityContextPersistenceFilter ── loads/stores SecurityContext
  ▼
UsernamePasswordAuthenticationFilter ── processes login
  ▼
BasicAuthenticationFilter ── processes HTTP Basic
  ▼
BearerTokenAuthenticationFilter ── processes JWT/Bearer
  ▼
ExceptionTranslationFilter ── converts exceptions to responses
  ▼
AuthorizationFilter ── enforces access rules
  ▼
Your Controller
```

### SecurityFilterChain (Spring Security 6+)

The modern, component-based configuration:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/**").authenticated()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/home", true)
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login?logout")
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

### The Authentication Flow

1. Credentials arrive (form, Basic, JWT, OAuth2)
2. An `AuthenticationFilter` extracts them into an `Authentication` token
3. The **AuthenticationManager** (via `ProviderManager`) asks each **AuthenticationProvider**
4. `DaoAuthenticationProvider` uses **UserDetailsService** + **PasswordEncoder**
5. On success, an authenticated `Authentication` is stored in the **SecurityContext**
6. **AuthorizationFilter** checks it against access rules

### AuthenticationManager vs ProviderManager

- `AuthenticationManager` — the interface (`authenticate()`)
- `ProviderManager` — default implementation that delegates to providers
- `AuthenticationProvider` — the actual authenticator (e.g., `DaoAuthenticationProvider`)

```java
@Bean
public AuthenticationManager authenticationManager(
        UserDetailsService userDetailsService,
        PasswordEncoder passwordEncoder) {

    DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
    provider.setUserDetailsService(userDetailsService);
    provider.setPasswordEncoder(passwordEncoder);

    return new ProviderManager(provider);
}
```

### The SecurityContext

```java
// Read the current user anywhere
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
boolean isAdmin = auth.getAuthorities().stream()
        .anyMatch(g -> g.getAuthority().equals("ROLE_ADMIN"));
```

---

## UserDetailsService

`UserDetailsService` loads user data for authentication. You implement it to source users from **your** database.

### The UserDetails Interface

```java
public interface UserDetails extends Serializable {
    Collection<? extends GrantedAuthority> getAuthorities();
    String getPassword();
    String getUsername();
    boolean isAccountNonExpired();
    boolean isAccountNonLocked();
    boolean isCredentialsNonExpired();
    boolean isEnabled();
}
```

### Implementation

```java
@Entity
public class User {

    @Id @GeneratedValue
    private Long id;

    @Column(unique = true, nullable = false)
    private String username;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    private Role role;   // USER, ADMIN

    private boolean enabled = true;
    // getters and setters
}
```

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    public CustomUserDetailsService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userRepository.findByUsername(username)
                .orElseThrow(() ->
                    new UsernameNotFoundException("User not found: " + username));

        return org.springframework.security.core.userdetails.User
                .builder()
                .username(user.getUsername())
                .password(user.getPassword())
                .roles(user.getRole().name())   // becomes ROLE_USER / ROLE_ADMIN
                .disabled(!user.isEnabled())
                .build();
    }
}
```

### Registering the UserDetailsService

```java
@Bean
public AuthenticationProvider authenticationProvider() {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
    provider.setUserDetailsService(customUserDetailsService);
    provider.setPasswordEncoder(passwordEncoder);
    return provider;
}
```

### In-Memory Users (for demos/tests)

```java
@Bean
public UserDetailsService inMemoryUsers() {
    UserDetails admin = User.withUsername("admin")
            .password(passwordEncoder.encode("secret"))
            .roles("ADMIN")
            .build();
    UserDetails user = User.withUsername("user")
            .password(passwordEncoder.encode("secret"))
            .roles("USER")
            .build();
    return new InMemoryUserDetailsManager(admin, user);
}
```

---

## Password Encoding

**Never store plaintext passwords.** Spring Security requires a `PasswordEncoder`.

### BCrypt (recommended default)

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

```java
String encoded = passwordEncoder.encode("myPassword");   // $2a$10$...
boolean matches = passwordEncoder.matches("myPassword", encoded);
```

**Why BCrypt:**
- ✅ Slow by design (resists brute force)
- ✅ Built-in salt (unique per hash)
- ✅ Configurable work factor (`new BCryptPasswordEncoder(12)`)

### Argon2 (modern winner)

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
}
```

Argon2 won the Password Hashing Competition — memory-hard, resistant to GPU attacks.

### Other Encoders

| Encoder | Strength | Use |
|---------|----------|-----|
| `BCryptPasswordEncoder` | Strong | Default choice |
| `Argon2PasswordEncoder` | Strongest | High-security apps |
| `SCryptPasswordEncoder` | Strong | Alternative |
| `Pbkdf2PasswordEncoder` | Strong | FIPS compliance |
| `NoOpPasswordEncoder` | None | ❌ Never in production |
| `DelegatingPasswordEncoder` | Delegates | Migrating hash formats |

### DelegatingPasswordEncoder (hash migration)

Stores hashes with a prefix identifying the algorithm:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    String idForEncode = "bcrypt";
    Map<String, PasswordEncoder> encoders = Map.of(
        "bcrypt", new BCryptPasswordEncoder(),
        "argon2", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8(),
        "pbkdf2", Pbkdf2PasswordEncoder.defaultsForSpringSecurity_v5_8()
    );
    return new DelegatingPasswordEncoder(idForEncode, encoders);
}
```

```text
{bcrypt}$2a$10$...    ← stored value includes algorithm id
{argon2}$argon2id$...
```

This lets you **migrate** from one algorithm to another over time.

### Encoding on Registration

```java
@Service
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public void register(User user) {
        user.setPassword(passwordEncoder.encode(user.getPassword()));
        userRepository.save(user);
    }
}
```

---

## Method-Level Security

Method-level security enforces authorization **inside** the service layer, independent of URL rules.

### Enable It

```java
@Configuration
@EnableMethodSecurity   // Spring Security 6+ (@EnableGlobalMethodSecurity is deprecated)
public class MethodSecurityConfig { }
```

### @PreAuthorize (most common)

```java
@Service
public class AccountService {

    @PreAuthorize("hasRole('ADMIN')")
    public List<Account> findAll() { /* ... */ }

    @PreAuthorize("hasRole('USER') or hasRole('ADMIN')")
    public Account findById(Long id) { /* ... */ }

    @PreAuthorize("hasAuthority('ACCOUNT_WRITE')")
    public Account save(Account account) { /* ... */ }

    // Method args can be referenced
    @PreAuthorize("#id == authentication.principal.id or hasRole('ADMIN')")
    public Account findOwnAccount(Long id) { /* ... */ }

    // Complex SpEL
    @PreAuthorize("@securityService.isOwner(#account) or hasRole('ADMIN')")
    public Account update(Account account) { /* ... */ }
}
```

### @PostAuthorize (check after execution)

```java
@PostAuthorize("returnObject.owner.username == authentication.name")
public Account findAccount(Long id) {
    return accountRepository.findById(id).orElseThrow();
}
```

### @Secured (role-based, simpler)

```java
@Secured({"ROLE_ADMIN", "ROLE_MANAGER"})
public void approveOrder(Long orderId) { /* ... */ }
```

### @RolesAllowed (JSR-250 standard)

```java
@RolesAllowed("ROLE_ADMIN")
public void deleteAll() { /* ... */ }
```

### Comparison

| Annotation | Expression support | Standard |
|------------|-------------------|----------|
| `@PreAuthorize` | ✅ Full SpEL | Spring |
| `@PostAuthorize` | ✅ Full SpEL | Spring |
| `@Secured` | ❌ Roles only | Spring |
| `@RolesAllowed` | ❌ Roles only | JSR-250 |

**Rule:** prefer `@PreAuthorize`/`@PostAuthorize` for expressive, testable rules.

### Common SpEL Expressions

```java
@PreAuthorize("isAuthenticated()")
@PreAuthorize("isAnonymous()")
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
@PreAuthorize("hasAuthority('READ_PRIVILEGE')")
@PreAuthorize("hasAnyAuthority('READ_PRIVILEGE', 'WRITE_PRIVILEGE')")
@PreAuthorize("permitAll()")
@PreAuthorize("denyAll()")
@PreAuthorize("principal.username == 'john'")
```

---

## JWT Authentication

JWT (JSON Web Token) is a **stateless** authentication mechanism: the client sends a signed token with every request.

### Token Anatomy

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqb2huIn0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
└────── Header ─────┘└────── Payload ──────┘└────────── Signature ──────────┘

Header:   {"alg":"HS256","typ":"JWT"}
Payload:  {"sub":"john","roles":["ROLE_USER"],"exp":1735689600}
Signature: HMACSHA256(base64(header) + "." + base64(payload), secret)
```

### Dependencies

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

### 1. JWT Utility

```java
@Component
public class JwtService {

    @Value("${app.jwt.secret}")
    private String secret;

    @Value("${app.jwt.expiration-ms}")
    private long expirationMs;

    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }

    public String generateToken(UserDetails userDetails) {
        return Jwts.builder()
                .subject(userDetails.getUsername())
                .claim("roles", userDetails.getAuthorities().stream()
                        .map(GrantedAuthority::getAuthority)
                        .toList())
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expirationMs))
                .signWith(getSigningKey())
                .compact();
    }

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    private boolean isTokenExpired(String token) {
        return extractClaim(token, Claims::getExpiration).before(new Date());
    }

    private <T> T extractClaim(String token, Function<Claims, T> resolver) {
        Claims claims = Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
        return resolver.apply(claims);
    }
}
```

### 2. JWT Filter

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService, UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7);
        try {
            String username = jwtService.extractUsername(token);

            if (username != null &&
                    SecurityContextHolder.getContext().getAuthentication() == null) {

                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                if (jwtService.isTokenValid(token, userDetails)) {
                    UsernamePasswordAuthenticationToken authToken =
                            new UsernamePasswordAuthenticationToken(
                                    userDetails, null, userDetails.getAuthorities());

                    authToken.setDetails(new WebAuthenticationDetailsSource()
                            .buildDetails(request));

                    SecurityContextHolder.getContext().setAuthentication(authToken);
                }
            }
        } catch (JwtException e) {
            // Invalid token — continue unauthenticated
            SecurityContextHolder.clearContext();
        }

        filterChain.doFilter(request, response);
    }
}
```

### 3. Authentication Endpoint

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final JwtService jwtService;

    public AuthController(AuthenticationManager authenticationManager, JwtService jwtService) {
        this.authenticationManager = authenticationManager;
        this.jwtService = jwtService;
    }

    @PostMapping("/login")
    public AuthResponse login(@RequestBody AuthRequest request) {
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.username(), request.password()));

        UserDetails userDetails = userDetailsService.loadUserByUsername(request.username());
        String token = jwtService.generateToken(userDetails);

        return new AuthResponse(token);
    }
}
```

### 4. Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtFilter) {
        this.jwtFilter = jwtFilter;
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)   // stateless API
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

### JWT Best Practices

- ✅ Use short-lived access tokens + refresh tokens
- ✅ Store the secret outside code (env vars/Vault), ≥ 256 bits
- ✅ Validate signature, issuer, audience, and expiration
- ✅ Keep tokens out of URLs and logs
- ✅ Use HTTPS everywhere
- ⚠️ JWTs can't be revoked server-side (stateless) — use short expiry or a token blacklist
- ⚠️ Don't put sensitive data in the payload (it's base64-encoded, not encrypted)

---

## OAuth2 Integration

OAuth2 is an **authorization framework** for delegated access. Spring Security provides client and resource-server support.

### Roles

| Role | Meaning | Example |
|------|---------|---------|
| Resource Owner | The user | You |
| Client | The app | A todo-list web app |
| Authorization Server | Issues tokens | Google, Auth0, Keycloak |
| Resource Server | Protects resources | Your API |

### OAuth2 Client (Login with Google/GitHub)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          github:
            client-id: ${GITHUB_CLIENT_ID}
            client-secret: ${GITHUB_CLIENT_SECRET}
            scope: read:user, user:email
        provider:
          github:
            authorization-uri: https://github.com/login/oauth/authorize
            token-uri: https://github.com/login/oauth/access_token
            user-info-uri: https://api.github.com/user
```

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
            );
        return http.build();
    }
}
```

### Resource Server (Protect APIs with JWT from an issuer)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://your-auth-server.example.com
```

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
    return http.build();
}
```

### Authorization Server (Issuing tokens)

Spring Authorization Server project (`spring-boot-starter-oauth2-authorization-server`) or use a dedicated provider (Keycloak, Auth0, Okta). Most teams **use a provider** rather than building their own.

### OAuth2 vs JWT

| Aspect | OAuth2 | JWT |
|--------|--------|-----|
| What | Authorization protocol | Token format |
| Relationship | Can *use* JWT as token format | A standalone token standard |
| Scope | Delegation, flows, scopes | Signed claims |
| Use | "Login with X", API delegation | Stateless auth tokens |

---

## CORS Configuration

CORS (Cross-Origin Resource Sharing) allows browsers to call your API from a different origin.

```java
@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000", "https://myapp.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .cors(Customizer.withDefaults())   // uses the CorsConfigurationSource bean
        .csrf(AbstractHttpConfigurer::disable)
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}
```

### Key Rules

- ❌ Never use `allowedOrigins("*")` with `allowCredentials(true)` (invalid combo)
- ✅ List explicit origins in production
- ✅ Always allow `OPTIONS` (preflight requests)
- CORS is a **browser** mechanism, not server-side security — it doesn't protect your API from non-browser clients

---

## CSRF Protection

CSRF (Cross-Site Request Forgery) tricks a logged-in user's browser into making unwanted requests to your app.

### The Attack

```html
<!-- evil.com -->
<img src="http://bank.com/transfer?to=attacker&amount=1000">
```

Because the victim's browser sends cookies automatically, the request appears authenticated.

### How Spring Security Defends

Spring Security requires a **CSRF token** on state-changing requests. A malicious site can't read the token (same-origin policy).

```java
// Enabled by default for form-based/session-based apps
http.csrf(Customizer.withDefaults());
```

Thymeleaf automatically includes the token in forms:

```html
<form th:action="@{/transfer}" method="post">
    <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
    <!-- ... -->
</form>
```

### Disabling for Stateless APIs

```java
// Stateless JWT APIs don't use cookies → CSRF doesn't apply
http.csrf(AbstractHttpConfigurer::disable);
```

**Rule:** keep CSRF **on** for cookie/session-based apps; disable only for truly stateless APIs that authenticate via `Authorization` headers.

### CSRF Ignoring Paths

```java
http.csrf(csrf -> csrf.ignoringRequestMatchers("/api/webhook/**"));
```

---

## Remember-Me Authentication

Remember-Me persists login across browser restarts via a cookie.

### Simple (hash-based) Remember-Me

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .rememberMe(remember -> remember
            .key("unique-and-secret-key")
            .tokenValiditySeconds(14 * 24 * 60 * 60)   // 14 days
            .rememberMeParameter("remember-me")
        );
    return http.build();
}
```

### Persistent (token-based) Remember-Me

Stores tokens in a database for better security:

```java
http.rememberMe(remember -> remember
        .key("unique-and-secret-key")
        .tokenRepository(persistentTokenRepository())
        .tokenValiditySeconds(1209600));
```

```java
@Bean
public PersistentTokenRepository persistentTokenRepository() {
    JdbcTokenRepositoryImpl repository = new JdbcTokenRepositoryImpl();
    repository.setDataSource(dataSource);
    return repository;
}
```

### How It Works

1. User checks "Remember me" at login
2. Server sends a `remember-me` cookie
3. On next visit, `RememberMeAuthenticationFilter` reads the cookie
4. If valid, the user is auto-authenticated

**Security caution:** hash-based remember-me is vulnerable if the cookie is stolen. Persistent tokens with rotation are safer.

---

## Session Management

### Stateless vs Stateful

```java
// Stateless (JWT)
http.sessionManagement(s ->
    s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));

// Stateful with session (default for form login)
http.sessionManagement(s ->
    s.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED));
```

| Policy | Behavior |
|--------|----------|
| `ALWAYS` | Always create a session |
| `IF_REQUIRED` | Create only if needed (default) |
| `NEVER` | Never create, use existing if present |
| `STATELESS` | Never create or use (JWT APIs) |

### Session Fixation Protection

Spring Security prevents session fixation by **changing the session ID at login**:

```java
http.sessionManagement(s -> s.sessionFixation(SessionFixationConfigurer::migrateSession));
```

### Concurrent Session Control

```java
http.sessionManagement(s -> s
        .maximumSessions(1)                 // one session per user
        .maxSessionsPreventsLogin(true)     // reject new logins
);
```

To limit sessions, you need a `SessionRegistry` and an HTTP session listener.

### Session Timeout

```properties
server.servlet.session.timeout=30m
```

### Invalid Session

```java
http.sessionManagement(s -> s
    .invalidSessionUrl("/login?expired"));
```

---

## Best Practices & Common Pitfalls

### Best Practices

- ✅ Authenticate first, authorize second
- ✅ Use `BCrypt` or `Argon2` — never plaintext or reversible hashes
- ✅ Prefer `@PreAuthorize` over URL rules for service-layer enforcement
- ✅ Keep JWT secrets out of source control; use short-lived tokens
- ✅ Use OAuth2 providers for third-party login instead of hand-rolling flows
- ✅ Enable CSRF for cookie-based apps; disable only for stateless APIs
- ✅ Use HTTPS everywhere
- ✅ Implement a `UserDetailsService` backed by your own user store

### Common Pitfalls

1. **Hard-coding passwords or secrets** in config files
2. **Using `NoOpPasswordEncoder`** (or any reversible encoding)
3. **Forgetting `@EnableMethodSecurity`** — method annotations silently ignored
4. **Putting sensitive claims in JWT payloads** (readable by anyone)
5. **Trusting CORS as security** — it's a browser mechanism only
6. **Long-lived JWTs without refresh/revocation strategy**
7. **Session fixation** by not rotating session IDs
8. **Not securing Actuator endpoints** (`/actuator/env` leaks secrets)

---

## Key Takeaways

- ✅ Authentication = "who you are"; Authorization = "what you can do"
- ✅ Security is a filter chain; `SecurityFilterChain` configures it
- ✅ `UserDetailsService` + `PasswordEncoder` form the core authentication path
- ✅ BCrypt/Argon2 hashing is non-negotiable for passwords
- ✅ `@PreAuthorize` enables expressive, service-layer authorization
- ✅ JWT gives stateless auth; OAuth2 gives delegated authorization
- ✅ Keep CSRF for cookie apps; disable only for stateless APIs
- ✅ Session management: STATELESS for JWT, IF_REQUIRED for form login

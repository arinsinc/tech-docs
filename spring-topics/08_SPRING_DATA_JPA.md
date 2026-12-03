# Spring Data JPA

## Table of Contents
- [What is Spring Data JPA?](#what-is-spring-data-jpa)
- [Repository Hierarchy](#repository-hierarchy)
- [Derived Query Methods](#derived-query-methods)
- [The @Query Annotation](#the-query-annotation)
- [Entity Relationships](#entity-relationships)
- [Fetch Types (LAZY vs EAGER)](#fetch-types-lazy-vs-eager)
- [The N+1 Query Problem](#the-n1-query-problem)
- [Pagination and Sorting](#pagination-and-sorting)
- [Specifications and Criteria API](#specifications-and-criteria-api)
- [Entity Graphs](#entity-graphs)
- [Auditing](#auditing)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## What is Spring Data JPA?

**Spring Data JPA** sits on top of JPA (Hibernate) and removes boilerplate data-access code. You define repository **interfaces**, and Spring generates the implementations at runtime.

### The Problem It Solves

**Traditional DAO (before Spring Data):**

```java
@Repository
public class UserDao {

    @PersistenceContext
    private EntityManager em;

    public User findById(Long id) {
        return em.find(User.class, id);
    }

    public List<User> findByEmail(String email) {
        return em.createQuery("SELECT u FROM User u WHERE u.email = :email", User.class)
                 .setParameter("email", email)
                 .getResultList();
    }

    public void save(User user) {
        em.persist(user);
    }

    public void delete(User user) {
        em.remove(user);
    }
}
```

**With Spring Data JPA:**

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

That's the entire data-access layer. Spring Data JPA:

1. Reads the interface methods
2. Parses method names into queries
3. Generates a proxy implementation at runtime
4. Handles transactions automatically

### Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String email;

    private String name;

    private boolean active;

    private LocalDate birthDate;

    // getters and setters
}
```

---

## Repository Hierarchy

```
Repository
└── CrudRepository
    └── PagingAndSortingRepository
        └── JpaRepository
```

### 1. Repository (marker interface)

The root interface — no methods, just a marker for type metadata:

```java
public interface UserRepository extends Repository<User, Long> {
    Optional<User> findByEmail(String email);   // only the methods YOU define
}
```

Useful when you want to expose **only selected methods** instead of the full CRUD surface.

### 2. CrudRepository

Generic CRUD operations:

```java
public interface UserRepository extends CrudRepository<User, Long> { }
```

Methods available:

```java
<S extends T> S save(S entity);
<S extends T> Iterable<S> saveAll(Iterable<S> entities);
Optional<T> findById(ID id);
boolean existsById(ID id);
Iterable<T> findAll();
Iterable<T> findAllById(Iterable<ID> ids);
long count();
void deleteById(ID id);
void delete(T entity);
void deleteAllById(Iterable<? extends ID> ids);
void deleteAll(Iterable<? extends T> entities);
void deleteAll();
```

### 3. PagingAndSortingRepository

Adds pagination and sorting:

```java
public interface UserRepository extends PagingAndSortingRepository<User, Long> { }

Iterable<T> findAll(Sort sort);
Page<T> findAll(Pageable pageable);
```

### 4. JpaRepository

Adds JPA-specific features (flush, batch, delete in batch):

```java
public interface UserRepository extends JpaRepository<User, Long> { }

List<T> findAll();
List<T> findAll(Sort sort);
List<T> findAllById(Iterable<ID> ids);
<S extends T> List<S> saveAll(Iterable<S> entities);
void flush();
<S extends T> S saveAndFlush(S entity);
<S extends T> List<S> saveAllAndFlush(Iterable<S> entities);
void deleteAllInBatch(Iterable<T> entities);
void deleteAllByIdInBatch(Iterable<ID> ids);
void deleteAllInBatch();
T getReferenceById(ID id);   // lazy reference
```

### Choosing the Right Interface

| Interface | When to use |
|-----------|-------------|
| `Repository` | You want to expose only custom methods |
| `CrudRepository` | Simple CRUD, no pagination |
| `PagingAndSortingRepository` | CRUD + sort/page, no JPA-specific batch |
| `JpaRepository` | Full-featured JPA (most common) |

### Repository Annotations

```java
@Repository                       // stereotype, exception translation
@Transactional(readOnly = true)   // read-only default
public interface UserRepository extends JpaRepository<User, Long> {
}
```

**Note:** Spring Data JPA applies read-only transactions automatically to query methods, and write transactions to `save`/`delete`.

---

## Derived Query Methods

Spring Data parses the **method name** into a query. No implementation needed.

### The Query Derivation Anatomy

```
findByEmailAndActiveTrue
│   │  │     │       │
│   │  │     │       └── property constraint
│   │  │     └── property (Email)
│   │  └── "By" keyword
│   └── subject (find = query)
└── introduce query
```

### Supported Keywords

| Keyword | Example | Generated SQL fragment |
|---------|---------|----------------------|
| `And` | `findByNameAndEmail` | `WHERE name = ? AND email = ?` |
| `Or` | `findByNameOrEmail` | `WHERE name = ? OR email = ?` |
| `Is`, `Equals` | `findByEmailIs` | `WHERE email = ?` |
| `Between` | `findByAgeBetween` | `WHERE age BETWEEN ? AND ?` |
| `LessThan` | `findByAgeLessThan` | `WHERE age < ?` |
| `LessThanEqual` | `findByAgeLessThanEqual` | `WHERE age <= ?` |
| `GreaterThan` | `findByAgeGreaterThan` | `WHERE age > ?` |
| `GreaterThanEqual` | `findByAgeGreaterThanEqual` | `WHERE age >= ?` |
| `After` | `findByBirthDateAfter` | `WHERE birth_date > ?` |
| `Before` | `findByBirthDateBefore` | `WHERE birth_date < ?` |
| `IsNull` | `findByNameIsNull` | `WHERE name IS NULL` |
| `IsNotNull` | `findByNameIsNotNull` | `WHERE name IS NOT NULL` |
| `Like` | `findByNameLike` | `WHERE name LIKE ?` |
| `NotLike` | `findByNameNotLike` | `WHERE name NOT LIKE ?` |
| `StartingWith` | `findByNameStartingWith` | `WHERE name LIKE '?%'` |
| `EndingWith` | `findByNameEndingWith` | `WHERE name LIKE '%?'` |
| `Containing` | `findByNameContaining` | `WHERE name LIKE '%?%'` |
| `OrderBy` | `findByAgeOrderByNameDesc` | `ORDER BY name DESC` |
| `Not` | `findByNameNot` | `WHERE name <> ?` |
| `In` | `findByAgeIn` | `WHERE age IN (?, ?)` |
| `NotIn` | `findByAgeNotIn` | `WHERE age NOT IN (?, ?)` |
| `True` | `findByActiveTrue` | `WHERE active = true` |
| `False` | `findByActiveFalse` | `WHERE active = false` |
| `IgnoreCase` | `findByNameIgnoreCase` | `WHERE UPPER(name) = UPPER(?)` |
| `First` / `Top` | `findFirst10ByOrderByAgeDesc` | `LIMIT 10` |
| `Distinct` | `findDistinctByName` | `SELECT DISTINCT` |
| `Exists` | `existsByEmail` | `WHERE email = ? LIMIT 1` |

### 50+ Realistic Examples

```java
public interface UserRepository extends JpaRepository<User, Long> {

    // ---- Single property ----
    Optional<User> findByEmail(String email);
    List<User> findByActiveTrue();
    List<User> findByActiveFalse();
    List<User> findByNameIsNull();
    List<User> findByNameIsNotNull();

    // ---- Comparison ----
    List<User> findByAgeGreaterThan(int age);
    List<User> findByAgeGreaterThanEqual(int age);
    List<User> findByAgeLessThan(int age);
    List<User> findByAgeLessThanEqual(int age);
    List<User> findByAgeBetween(int min, int max);
    List<User> findByBirthDateAfter(LocalDate date);
    List<User> findByBirthDateBefore(LocalDate date);

    // ---- Multiple conditions ----
    List<User> findByNameAndEmail(String name, String email);
    List<User> findByNameOrEmail(String name, String email);
    List<User> findByActiveTrueAndAgeGreaterThan(int age);
    List<User> findByActiveTrueAndAgeBetween(int min, int max);
    List<User> findByEmailAndNameAndActive(String email, String name, boolean active);

    // ---- String matching ----
    List<User> findByNameLike(String pattern);
    List<User> findByNameStartingWith(String prefix);
    List<User> findByNameEndingWith(String suffix);
    List<User> findByNameContaining(String infix);
    List<User> findByNameContainingIgnoreCase(String infix);
    List<User> findByNameNotLike(String pattern);

    // ---- Collection membership ----
    List<User> findByAgeIn(Collection<Integer> ages);
    List<User> findByAgeNotIn(Collection<Integer> ages);
    List<User> findByRolesContaining(String role);

    // ---- Null checks ----
    List<User> findByNameIsNullAndActiveTrue();
    List<User> findByNameIsNotNull();

    // ---- Ordering ----
    List<User> findByAgeOrderByNameAsc();
    List<User> findByAgeOrderByNameDesc();
    List<User> findByNameOrderByAgeDescEmailAsc();

    // ---- Limiting ----
    User findFirstByOrderByAgeDesc();
    User findTopByOrderByAgeDesc();
    List<User> findTop5ByOrderByAgeDesc();
    List<User> findFirst10ByActiveTrueOrderByCreatedAtDesc();

    // ---- Distinct ----
    List<User> findDistinctByName(String name);
    List<User> findDistinctTop3ByName(String name);

    // ---- Exists / Count / Delete ----
    boolean existsByEmail(String email);
    boolean existsByEmailAndActiveTrue(String email);
    long countByActiveTrue();
    long countByAgeGreaterThan(int age);
    void deleteByEmail(String email);
    long deleteByActiveFalse();

    // ---- Nested properties (relations) ----
    List<User> findByAddressCity(String city);
    List<User> findByAddressCityOrderByAgeDesc(String city);
    List<User> findByOrdersStatus(OrderStatus status);
}
```

### Method Name Readability

As names grow, readability suffers:

```java
// Hard to read
List<User> findByActiveTrueAndAgeBetweenAndNameContainingIgnoreCaseOrderByNameDesc(
        int min, int max, String name);
```

**Better:** split into a readable name or use `@Query`:

```java
@Query("SELECT u FROM User u WHERE u.active = true AND u.age BETWEEN :min AND :max " +
       "AND LOWER(u.name) LIKE LOWER(CONCAT('%', :name, '%')) ORDER BY u.name DESC")
List<User> findActiveUsersInAgeRangeByName(int min, int max, String name);
```

---

## The @Query Annotation

When method-name parsing isn't enough, use `@Query` with **JPQL** or **native SQL**.

### JPQL Queries

JPQL operates on **entities and their fields**, not tables:

```java
public interface UserRepository extends JpaRepository<User, Long> {

    @Query("SELECT u FROM User u WHERE u.email = :email")
    Optional<User> findUserByEmail(@Param("email") String email);

    @Query("SELECT u FROM User u WHERE u.age >= ?1 AND u.age <= ?2")
    List<User> findUsersInAgeRange(int minAge, int maxAge);   // positional params

    @Query("SELECT u.name FROM User u WHERE u.active = true")
    List<String> findActiveUserNames();

    @Query("SELECT u FROM User u WHERE u.name LIKE %:keyword%")
    List<User> searchByName(@Param("keyword") String keyword);
}
```

### Native Queries

Native SQL operates on tables and columns directly:

```java
public interface UserRepository extends JpaRepository<User, Long> {

    @Query(value = "SELECT * FROM users WHERE age > :age", nativeQuery = true)
    List<User> findUsersOlderThan(@Param("age") int age);

    @Query(value = "SELECT u.name, COUNT(o.id) FROM users u " +
                   "LEFT JOIN orders o ON o.user_id = u.id " +
                   "GROUP BY u.id, u.name",
           nativeQuery = true)
    List<Object[]> findUserOrderCounts();
}
```

### Projections in @Query

**Interface projection:**

```java
public interface UserSummary {
    String getName();
    String getEmail();
}

@Query("SELECT u.name AS name, u.email AS email FROM User u WHERE u.active = true")
List<UserSummary> findActiveUserSummaries();
```

**DTO projection (constructor expression):**

```java
public record UserDto(String name, String email) { }

@Query("SELECT new com.example.dto.UserDto(u.name, u.email) FROM User u")
List<UserDto> findAllAsDto();
```

### Modifying Queries

```java
@Modifying
@Query("UPDATE User u SET u.active = false WHERE u.lastLoginAt < :date")
int deactivateInactiveUsers(@Param("date") LocalDateTime date);

@Modifying
@Query("DELETE FROM User u WHERE u.active = false")
int deleteInactiveUsers();
```

**Important:** `@Modifying` queries require `@Transactional` (they bypass the persistence context):

```java
@Service
public class UserCleanupService {

    private final UserRepository userRepository;

    @Transactional
    public int deactivate(LocalDateTime cutoff) {
        return userRepository.deactivateInactiveUsers(cutoff);
    }
}
```

### JPQL vs Native SQL

| Aspect | JPQL | Native SQL |
|--------|------|-----------|
| Target | Entities | Tables |
| Portability | ✅ DB-independent | ❌ DB-specific |
| Type safety | Partial | None |
| DB-specific features | ❌ Not available | ✅ Full access |
| Readability for devs | Entity model | SQL |
| Use when | Standard queries | Vendor-specific/functions |

**Rule:** prefer JPQL; use native SQL only for vendor-specific features (e.g., PostgreSQL `jsonb`, MySQL fulltext).

---

## Entity Relationships

### @OneToOne

```java
@Entity
public class User {

    @Id @GeneratedValue
    private Long id;

    @OneToOne(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "profile_id", unique = true)
    private Profile profile;
}

@Entity
public class Profile {
    @Id @GeneratedValue
    private Long id;

    @OneToOne(mappedBy = "profile")
    private User user;
}
```

**Key points:**
- The owning side holds the foreign key (`@JoinColumn`)
- `mappedBy` on the inverse side means "no FK here, see User.profile"
- `orphanRemoval = true` deletes the child when the reference is removed

### @ManyToOne / @OneToMany (bidirectional)

```java
@Entity
public class Order {

    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private User user;
}

@Entity
public class User {

    @Id @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();

    // Helper to keep both sides in sync
    public void addOrder(Order order) {
        orders.add(order);
        order.setUser(this);
    }
}
```

**Key points:**
- `@ManyToOne` is the owning side (holds FK)
- `@OneToMany(mappedBy = "user")` is the inverse side
- Always sync both sides of a bidirectional relation

### @ManyToMany

```java
@Entity
public class Student {

    @Id @GeneratedValue
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
}

@Entity
public class Course {

    @Id @GeneratedValue
    private Long id;

    @ManyToMany(mappedBy = "courses")
    private Set<Student> students = new HashSet<>();
}
```

**Key points:**
- Requires a join table (`@JoinTable`)
- One side owns; the other uses `mappedBy`
- Prefer `Set` to `List` to avoid duplicate join rows

### Cascade Types

| Cascade | Meaning |
|---------|---------|
| `PERSIST` | Save children when parent saved |
| `MERGE` | Update children when parent updated |
| `REMOVE` | Delete children when parent deleted |
| `REFRESH` | Reload children when parent reloaded |
| `DETACH` | Detach children when parent detached |
| `ALL` | All of the above |

```java
@OneToMany(mappedBy = "user", cascade = {CascadeType.PERSIST, CascadeType.MERGE})
private List<Order> orders;
```

### Owning vs Inverse Side (The Golden Rule)

- The **owning side** has the foreign key and updates the database
- The **inverse side** is mapped by `mappedBy` and is ignored for FK updates
- **Always** set the owning side when persisting, or the FK will be NULL

```java
// ❌ WRONG — only inverse side set
user.getOrders().add(order);
userRepository.save(user);   // order.user_id is NULL!

// ✅ CORRECT — owning side set
order.setUser(user);
user.getOrders().add(order);
userRepository.save(user);
```

---

## Fetch Types (LAZY vs EAGER)

### EAGER (default for @ManyToOne, @OneToOne)

Related entities are fetched **immediately** in the same query (or follow-up queries):

```java
@ManyToOne(fetch = FetchType.EAGER)   // ← default, explicit here
@JoinColumn(name = "user_id")
private User user;
```

### LAZY (default for @OneToMany, @ManyToMany)

Related entities are fetched **on demand**, usually as proxies:

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id")
private User user;
```

```java
Order order = orderRepository.findById(1L).orElseThrow();
// No query for User yet

User user = order.getUser();   // ← triggers SELECT on access
System.out.println(user.getName());
```

### Comparison

| Aspect | EAGER | LAZY |
|--------|-------|------|
| Fetch timing | Immediately | On access |
| Initial query cost | Higher | Lower |
| Risk | Loads unused data, N+1 | LazyInitializationException |
| Best for | Always-needed relations | Rarely-used relations |
| Default | @ManyToOne, @OneToOne | @OneToMany, @ManyToMany |

### LazyInitializationException

The classic error when accessing a lazy relation **outside a transaction**:

```java
// ❌ WRONG
public User getUser() {
    return userRepository.findById(1L).orElseThrow();
}
// Transaction closed — accessing user.getOrders() later throws:
// org.hibernate.LazyInitializationException: failed to lazily initialize a collection
```

**Solutions:**

1. **Keep the transaction open** (e.g., `@Transactional(readOnly = true)` on the service method)
2. **Fetch explicitly** with `JOIN FETCH`
3. **Use entity graphs** or DTO projections

```java
@Transactional(readOnly = true)
public User getUserWithOrders(Long id) {
    User user = userRepository.findById(id).orElseThrow();
    user.getOrders().size();   // initializes within transaction
    return user;
}
```

**Rule:** default to **LAZY** everywhere. Switch to EAGER only when a relation is genuinely always needed, and even then prefer `JOIN FETCH` over global EAGER.

---

## The N+1 Query Problem

### What Is N+1?

You load **N parents**, then Hibernate fires **N additional queries** to load each parent's children — 1 initial query + N child queries.

```java
List<User> users = userRepository.findAll();   // 1 query: SELECT * FROM users
for (User user : users) {
    // N more queries — one per user!
    System.out.println(user.getOrders().size());
}
```

```sql
SELECT * FROM users;                  -- 1 query (N rows)
SELECT * FROM orders WHERE user_id=1; -- query 2
SELECT * FROM orders WHERE user_id=2; -- query 3
-- ... up to N
SELECT * FROM orders WHERE user_id=N; -- query N+1
```

With 100 users, that's **101 queries** instead of **2**.

### Solutions

#### 1. JOIN FETCH (JPQL)

```java
@Query("SELECT DISTINCT u FROM User u LEFT JOIN FETCH u.orders")
List<User> findAllWithOrders();
```

```sql
SELECT DISTINCT u.*, o.* FROM users u LEFT JOIN orders o ON o.user_id = u.id
```

**Caution:** `JOIN FETCH` on a collection duplicates parent rows — use `DISTINCT`.

#### 2. @EntityGraph

```java
public interface UserRepository extends JpaRepository<User, Long> {

    @EntityGraph(attributePaths = "orders")
    @Query("SELECT u FROM User u")
    List<User> findAllWithOrders();
}
```

#### 3. Batch Fetching (global, least invasive)

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=100
```

Hibernate batches lazy loads: `WHERE user_id IN (1,2,3,...,100)` instead of 100 queries.

#### 4. DTO Projection (avoids entities entirely)

```java
@Query("SELECT new com.example.dto.UserOrderDto(u.name, o.id, o.total) " +
       "FROM User u JOIN u.orders o")
List<UserOrderDto> findUserOrders();
```

### Detecting N+1

```properties
# Log SQL
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Log slow queries with Hibernate statistics
spring.jpa.properties.hibernate.generate_statistics=true
```

Or use the Hypersistence Utils/`datasource-proxy` or tools like **p6spy**.

---

## Pagination and Sorting

### Pageable & Page

```java
public interface ProductRepository extends JpaRepository<Product, Long> {

    Page<Product> findByCategory(String category, Pageable pageable);

    List<Product> findByPriceLessThan(BigDecimal price, Sort sort);
}
```

### Pagination Example

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    public Page<Product> getPage(int page, int size) {
        Pageable pageable = PageRequest.of(page, size);
        return repository.findAll(pageable);
    }

    public Page<Product> getPageSorted(int page, int size, String sortBy) {
        Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy).descending());
        return repository.findAll(pageable);
    }
}
```

```java
Page<Product> result = service.getPage(0, 20);
result.getContent();              // List<Product> — this page
result.getTotalElements();        // total rows
result.getTotalPages();           // total pages
result.getNumber();               // current page (0-based)
result.getSize();                 // page size
result.hasNext();                 // more pages?
```

**Important:** `Page` and `Pageable` are **0-based** — page 0 is the first page.

### Sorting

```java
// Static sort at declaration
List<User> findByAgeOrderByNameDesc();

// Dynamic sort
Sort sort = Sort.by("name").ascending()
                .and(Sort.by("age").descending());
repository.findAll(sort);

// Multiple orders
Sort sort = Sort.by(
    Sort.Order.desc("age"),
    Sort.Order.asc("name")
);
```

### Paging Pitfalls

- ✅ Return `Page<T>` for API responses (includes total count)
- ⚠️ `Page<T>` runs an extra `COUNT` query — use `Slice<T>` or `List<T>` if you don't need totals
- ⚠️ Unpaged `Pageable.unpaged()` can blow up memory — always bound production queries

```java
// Slice: no COUNT query, just hasNext()
Slice<Product> findByCategory(String category, Pageable pageable);
```

---

## Specifications and Criteria API

**Specifications** build dynamic, type-safe queries — ideal for search filters where criteria are optional.

### Setup

```java
public interface ProductRepository extends
        JpaRepository<Product, Long>,
        JpaSpecificationExecutor<Product> {
}
```

### Writing Specifications

```java
public class ProductSpecifications {

    public static Specification<Product> hasCategory(String category) {
        return (root, query, cb) ->
                category == null ? cb.conjunction()
                                 : cb.equal(root.get("category"), category);
    }

    public static Specification<Product> priceBetween(BigDecimal min, BigDecimal max) {
        return (root, query, cb) -> {
            if (min == null && max == null) return cb.conjunction();
            if (min == null) return cb.lessThanOrEqualTo(root.get("price"), max);
            if (max == null) return cb.greaterThanOrEqualTo(root.get("price"), min);
            return cb.between(root.get("price"), min, max);
        };
    }

    public static Specification<Product> nameContains(String keyword) {
        return (root, query, cb) ->
                keyword == null ? cb.conjunction()
                                : cb.like(cb.lower(root.get("name")),
                                          "%" + keyword.toLowerCase() + "%");
    }

    public static Specification<Product> inStock() {
        return (root, query, cb) -> cb.greaterThan(root.get("stock"), 0);
    }
}
```

### Combining Specifications

```java
@Service
public class ProductSearchService {

    private final ProductRepository repository;

    public List<Product> search(ProductSearchRequest req) {
        Specification<Product> spec = Specification
                .where(ProductSpecifications.hasCategory(req.getCategory()))
                .and(ProductSpecifications.priceBetween(req.getMinPrice(), req.getMaxPrice()))
                .and(ProductSpecifications.nameContains(req.getKeyword()))
                .and(ProductSpecifications.inStock());

        return repository.findAll(spec, Sort.by("name").ascending());
    }
}
```

### Specification vs Derived Query vs @Query

| Approach | Best for |
|----------|----------|
| Derived query | Fixed, simple conditions |
| @Query | Complex but **static** queries |
| Specification | **Dynamic** filters (search pages) |
| Criteria API | Programmatic, highly dynamic queries |

---

## Entity Graphs

Entity graphs define **which relations to fetch eagerly for a specific query**, overriding the entity's default fetch type — without changing entity mappings.

### Declaring via Annotation

```java
@Entity
@NamedEntityGraph(
    name = "User.withOrders",
    attributeNodes = {
        @NamedAttributeNode("orders"),
        @NamedAttributeNode("address")
    }
)
public class User {
    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY)
    private List<Order> orders;

    @OneToOne(fetch = FetchType.LAZY)
    private Address address;
}
```

```java
public interface UserRepository extends JpaRepository<User, Long> {

    @EntityGraph(value = "User.withOrders", type = EntityGraph.EntityGraphType.FETCH)
    @Query("SELECT u FROM User u WHERE u.active = true")
    List<User> findAllActiveWithOrders();
}
```

### Inline Entity Graph

```java
@EntityGraph(attributePaths = {"orders", "address"})
List<User> findByActiveTrue();
```

### EntityGraphType

- **FETCH** (default): relations listed are fetched eagerly; others follow entity mapping
- **LOAD**: relations listed are fetched eagerly; others are lazy regardless of mapping

### Subgraphs (nested paths)

```java
@NamedEntityGraph(
    name = "Order.withUserAndItems",
    attributeNodes = {
        @NamedAttributeNode("user"),
        @NamedAttributeNode(value = "items", subgraph = "items.product")
    },
    subgraphs = {
        @NamedSubgraph(name = "items.product", attributeNodes = @NamedAttributeNode("product"))
    }
)
public class Order { /* ... */ }
```

---

## Auditing

Automatically track who created/modified an entity and when.

### Enable Auditing

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig { }
```

### Auditing Annotations

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class Product {

    @Id @GeneratedValue
    private Long id;

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @CreatedBy
    private String createdBy;

    @LastModifiedBy
    private String modifiedBy;
}
```

### Providing the Current Auditor

```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorAware")
public class JpaConfig {

    @Bean
    public AuditorAware<String> auditorAware() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
                .map(Authentication::getName)
                .or(() -> Optional.of("system"));
    }
}
```

### Reusable Base Entity

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditableEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;

    @CreatedBy
    private String createdBy;

    @LastModifiedBy
    private String modifiedBy;
}
```

```java
@Entity
public class Product extends AuditableEntity {
    @Id @GeneratedValue
    private Long id;
    // ...
}
```

---

## Best Practices & Common Pitfalls

### Best Practices

- ✅ Prefer `JpaRepository` for full functionality
- ✅ Use **LAZY** fetch for all associations
- ✅ Use DTO projections for read-heavy endpoints (avoid entities)
- ✅ Use `JOIN FETCH` or entity graphs instead of EAGER
- ✅ Always sync both sides of bidirectional relationships
- ✅ Use `Set` for `@ManyToMany` collections
- ✅ Enable batch fetching (`default_batch_fetch_size`) to tame N+1
- ✅ Use Specifications for dynamic search filters
- ✅ Audit entities with `@CreatedDate` / `@LastModifiedDate`
- ✅ Add DB indexes on frequently queried columns

### Common Pitfalls

1. **N+1 queries** — lazy relations accessed in a loop
2. **LazyInitializationException** — lazy access outside transaction
3. **Not setting the owning side** — FK saved as NULL
4. **EAGER everywhere** — performance death by a thousand queries
5. **`getReferenceById` vs `findById`** — the former returns a proxy, fails if absent
6. **Paging a JOIN FETCH** — Hibernate must load everything in memory (HHH000104)
7. **`@Modifying` without `@Transactional`** — `TransactionRequiredException`
8. **Pagination without sorting** — non-deterministic page order

---

## Key Takeaways

- ✅ Repositories are interfaces; Spring Data generates implementations
- ✅ Method names derive queries; `@Query` covers complex/static cases
- ✅ JPQL is portable; native SQL is for vendor-specific features
- ✅ Default to LAZY; solve N+1 with JOIN FETCH, entity graphs, or batch fetching
- ✅ Set the owning side of relationships or FKs stay NULL
- ✅ Specifications power dynamic search/filter endpoints
- ✅ Auditing annotations auto-track creation and modification metadata

# Spring Transactions

## Table of Contents
- [What is a Transaction?](#what-is-a-transaction)
- [Transaction Management: Declarative vs Programmatic](#transaction-management-declarative-vs-programmatic)
- [The @Transactional Annotation Deep Dive](#the-transactional-annotation-deep-dive)
- [Propagation Levels](#propagation-levels)
- [Isolation Levels](#isolation-levels)
- [Rollback Rules](#rollback-rules)
- [Read-Only Transactions](#read-only-transactions)
- [Transaction Timeout](#transaction-timeout)
- [When @Transactional Doesn't Work](#when-transactional-doesnt-work)
- [Distributed Transactions](#distributed-transactions)
- [Best Practices & Common Pitfalls](#best-practices--common-pitfalls)

---

## What is a Transaction?

A **transaction** is a unit of work that either **fully completes or fully rolls back** — there is no partial state. Transactions guarantee the **ACID** properties.

### ACID Properties

| Property | Meaning | Example |
|----------|---------|---------|
| **Atomicity** | All or nothing | Transfer debits AND credits, or neither |
| **Consistency** | DB moves between valid states | Constraints/balances always hold |
| **Isolation** | Concurrent transactions don't interfere | Two transfers don't corrupt a balance |
| **Durability** | Committed data survives crashes | Write-ahead logging |

### The Classic Example

```java
@Service
public class TransferService {

    private final AccountRepository accounts;

    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = accounts.findById(fromId).orElseThrow();
        Account to = accounts.findById(toId).orElseThrow();

        from.debit(amount);       // if this succeeds...
        to.credit(amount);        // ...but this fails,
                                  // the debit must be rolled back
        accounts.save(from);
        accounts.save(to);
    }
}
```

Without a transaction, a failure after `debit()` leaves the system in an **inconsistent state** — money vanished.

**With a transaction:**

```java
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    Account from = accounts.findById(fromId).orElseThrow();
    Account to = accounts.findById(toId).orElseThrow();

    from.debit(amount);
    to.credit(amount);
    // committed atomically or rolled back
}
```

---

## Transaction Management: Declarative vs Programmatic

### Declarative (@Transactional)

Transaction behavior is declared via annotations — Spring AOP creates a proxy that manages the transaction:

```java
@Service
public class OrderService {

    @Transactional
    public Order createOrder(Order order) {
        return orderRepository.save(order);
    }
}
```

**Pros:**
- ✅ Minimal code, no transaction boilerplate
- ✅ Declarative intent, readable
- ✅ Easily tested

**Cons:**
- ❌ Fixed boundaries (whole method)
- ❌ Proxy limitations (see "When It Doesn't Work")

### Programmatic (TransactionTemplate)

Explicit transaction control in code:

```java
@Service
public class OrderService {

    private final TransactionTemplate transactionTemplate;

    public OrderService(PlatformTransactionManager txManager) {
        this.transactionTemplate = new TransactionTemplate(txManager);
        this.transactionTemplate.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
        this.transactionTemplate.setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        this.transactionTemplate.setTimeout(30);
    }

    public Order createOrder(Order order) {
        return transactionTemplate.execute(status -> {
            // transactional code
            Order saved = orderRepository.save(order);
            if (saved.getTotal().signum() < 0) {
                status.setRollbackOnly();
            }
            return saved;
        });
    }
}
```

**Use programmatic when:**
- You need **fine-grained control** (e.g., commit partway through a long job)
- Transaction boundaries aren't clean method boundaries
- You're writing infrastructure code

### The Underlying Manager

Spring abstracts over transaction managers:

| Manager | For |
|---------|-----|
| `DataSourceTransactionManager` | JDBC |
| `JpaTransactionManager` | JPA/Hibernate |
| `HibernateTransactionManager` | Hibernate |
| `JtaTransactionManager` | Distributed/JTA |

```java
@Bean
public PlatformTransactionManager transactionManager(EntityManagerFactory emf) {
    return new JpaTransactionManager(emf);
}
```

---

## The @Transactional Annotation Deep Dive

### Where to Put It

```java
// Class level — applies to all public methods
@Service
@Transactional(readOnly = true)
public class UserQueryService {
    public User getUser(Long id) { /* read-only */ }
    public List<User> findAll() { /* read-only */ }
}

// Method level — overrides class-level
@Service
@Transactional(readOnly = true)
public class UserService {

    @Transactional(readOnly = false)   // override
    public User createUser(User user) {
        return userRepository.save(user);
    }
}
```

**Rules:**
- Method-level annotation **overrides** class-level
- Only **public** methods are transactional (proxy limitation)
- Self-invocation bypasses the proxy (see pitfalls)

### All @Transactional Attributes

```java
@Transactional(
    transactionManager = "transactionManager",      // which manager
    propagation = Propagation.REQUIRED,             // propagation level
    isolation = Isolation.DEFAULT,                  // isolation level
    timeout = 30,                                    // seconds
    readOnly = false,                                // read-only optimization
    rollbackFor = {SQLException.class},              // exceptions that ROLL BACK
    noRollbackFor = {CustomValidationException.class} // exceptions that DON'T roll back
)
public void doWork() { /* ... */ }
```

| Attribute | Default | Purpose |
|-----------|---------|---------|
| `transactionManager` | auto-detected | Select manager if multiple |
| `propagation` | `REQUIRED` | How to join existing transactions |
| `isolation` | `DEFAULT` | DB's default isolation |
| `timeout` | -1 (none) | Max seconds before rollback |
| `readOnly` | `false` | Optimization hint |
| `rollbackFor` | `RuntimeException`/`Error` | Force rollback for these |
| `noRollbackFor` | none | Suppress rollback for these |

---

## Propagation Levels

Propagation defines what happens when a transactional method calls another transactional method.

```
REQUIRED ──── (default) join existing or create new
REQUIRES_NEW ─ always a new transaction, suspend current
NESTED ─────── savepoint within current transaction
SUPPORTS ───── join if exists, else run non-transactional
NOT_SUPPORTED ─ suspend and run non-transactional
MANDATORY ──── must join, throw if none exists
NEVER ──────── must NOT run in a transaction, throw if one exists
```

### 1. REQUIRED (default)

```java
@Transactional(propagation = Propagation.REQUIRED)
public void outer() {
    innerService.inner();   // joins outer's transaction
}
```

- If a transaction exists → **join it**
- If none → **create a new one**

**Key consequence:** a rollback in `inner()` rolls back `outer()` too — they're one transaction.

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder() {
        paymentService.charge();      // joins this transaction
        inventoryService.reserve();   // joins this transaction
        // all-or-nothing across all three operations
    }
}
```

### 2. REQUIRES_NEW

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void auditLog(String action) {
    // Always runs in its OWN transaction
}
```

- Always **starts a new transaction**, suspending the current one
- Independent commit/rollback

**Use case: audit logging that must succeed even if the main transaction rolls back:**

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);              // main transaction
        auditService.record("ORDER_PLACED");      // commits even if main fails
        // ...
        throw new RuntimeException("Payment failed");  // main rolls back, audit survives
    }
}
```

### 3. NESTED

- Uses a **savepoint** inside the current transaction
- Inner rollback goes to savepoint, not all the way back
- Requires `JpaTransactionManager` with `nestedTransactionAllowed=true`

```java
@Transactional(propagation = Propagation.NESTED)
public void processEachItem(List<Item> items) {
    // partial rollback possible via savepoints
}
```

### 4. MANDATORY

```java
@Transactional(propagation = Propagation.MANDATORY)
public void update() {
    // Throws IllegalTransactionStateException if no transaction exists
}
```

### Comparison Table

| Propagation | Existing tx? | Behavior |
|-------------|-------------|----------|
| `REQUIRED` | yes | Join it |
| `REQUIRED` | no | Create new |
| `REQUIRES_NEW` | yes/no | Always new (suspends existing) |
| `NESTED` | yes | Savepoint inside existing |
| `MANDATORY` | yes | Join it |
| `MANDATORY` | no | Throw exception |
| `SUPPORTS` | yes/no | Join if exists, else non-transactional |
| `NOT_SUPPORTED` | yes/no | Suspend and run non-transactional |
| `NEVER` | yes | Throw exception |
| `NEVER` | no | Run non-transactional |

---

## Isolation Levels

Isolation controls how much one transaction can see another's uncommitted work. This is a spectrum from fastest/least-safe to slowest/most-safe.

### The Anomalies

| Anomaly | Description |
|---------|-------------|
| **Dirty Read** | Read uncommitted data from another tx |
| **Non-Repeatable Read** | Same row changes between two reads |
| **Phantom Read** | New rows appear between two reads |

### The Four Levels

| Level | Dirty Read | Non-Repeatable | Phantom | Notes |
|-------|-----------|----------------|---------|-------|
| **READ_UNCOMMITTED** | ✅ possible | ✅ | ✅ | Fastest, almost never used |
| **READ_COMMITTED** | ❌ prevented | ✅ possible | ✅ | Default in most DBs |
| **REPEATABLE_READ** | ❌ | ❌ prevented | ✅ | Default in MySQL InnoDB |
| **SERIALIZABLE** | ❌ | ❌ | ❌ | Slowest, strictest |

### Setting Isolation

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    // ...
}
```

### Scenario Walkthrough: READ_COMMITTED vs REPEATABLE_READ

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public Account readBalance(Long id) {
    Account a = accounts.findById(id).orElseThrow();   // balance = 100
    // another tx commits: balance = 150
    Account b = accounts.findById(id).orElseThrow();   // balance = 150 (non-repeatable read)
    return b;
}
```

With `REPEATABLE_READ`, both reads return 100 — a consistent snapshot.

### Locking

For explicit control, use **pessimistic locking**:

```java
public interface AccountRepository extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") Long id);
}
```

```java
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {
    Account from = accounts.findByIdForUpdate(fromId).orElseThrow();  // locks row
    Account to = accounts.findByIdForUpdate(toId).orElseThrow();      // locks row
    from.debit(amount);
    to.credit(amount);
}
```

**Optimistic locking** uses `@Version`:

```java
@Entity
public class Account {

    @Version
    private Long version;   // Hibernate checks/increments on update
}
```

```text
OptimisticLockException — if another tx modified the row in between
```

---

## Rollback Rules

### Default Rollback Behavior

By default, Spring rolls back on **unchecked exceptions** (`RuntimeException` and `Error`) but **NOT on checked exceptions** (`Exception`).

```java
@Transactional
public void save(Order order) throws IOException {   // checked exception
    repository.save(order);
    throw new IOException("IO error");   // ❌ NOT rolled back (checked)!
}
```

### rollbackFor

Force rollback for checked exceptions:

```java
@Transactional(rollbackFor = {IOException.class, SQLException.class})
public void save(Order order) throws IOException {
    repository.save(order);
    throw new IOException("IO error");   // ✅ rolled back
}
```

### noRollbackFor

Suppress rollback for specific runtime exceptions:

```java
@Transactional(noRollbackFor = {DuplicateEmailException.class})
public User register(User user) {
    // DuplicateEmailException (a RuntimeException) does NOT roll back
    return repository.save(user);
}
```

### Programmatic Rollback

```java
@Transactional
public void riskyOperation() {
    try {
        riskyCall();
    } catch (Exception e) {
        // log, but still roll back
        TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
        throw e;
    }
}
```

### Rollback Summary

| Exception type | Default | Override with |
|----------------|---------|---------------|
| `RuntimeException` / `Error` | Roll back | `noRollbackFor` |
| Checked `Exception` | No rollback | `rollbackFor` |

**Best practice:** always be explicit — `@Transactional(rollbackFor = Exception.class)` for data-modifying methods if you want checked exceptions to roll back.

---

## Read-Only Transactions

```java
@Transactional(readOnly = true)
public User getUser(Long id) {
    return userRepository.findById(id).orElseThrow();
}
```

### Benefits

1. **Hibernate performance** — skips dirty checking (no snapshots of loaded entities)
2. **JDBC optimization** — hints the driver to set read-only mode
3. **Semantic clarity** — communicates intent
4. **Safety** — `flush()` fails in read-only mode, preventing accidental writes

### Flush Mode

In read-only transactions, Hibernate sets `FlushModeType.MANUAL` — you can't accidentally persist changes:

```java
@Transactional(readOnly = true)
public void tryToWrite(Entity entity) {
    entity.setName("changed");   // dirty check skipped, not flushed
}
```

**Note:** this is an *optimization and hint*, not a hard security boundary. Rely on repository methods for enforcement.

---

## Transaction Timeout

```java
@Transactional(timeout = 30)   // 30 seconds
public void longOperation() {
    // rolls back if it exceeds 30s
}
```

```properties
# Global default (Spring Boot)
spring.transaction.default-timeout=30s
```

- `timeout` is in **seconds** (or `30s` in properties)
- Applies to the transaction, not total method time (waiting for a connection doesn't count)
- On timeout: `TransactionTimedOutException` → rollback

---

## When @Transactional Doesn't Work

### 1. Self-Invocation (Most Common)

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder() {
        // ...
        this.internalMethod();   // ❌ proxy bypassed — NO transaction!
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void internalMethod() {
        // runs in the SAME transaction as placeOrder, or none
    }
}
```

**Why:** `@Transactional` works via a proxy. Calling `this.method()` goes directly to the target object, bypassing the proxy that intercepts the call.

**Fixes:**

```java
// 1. Move the method to another bean
@Service
public class InternalService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void internalMethod() { /* ... */ }
}

// 2. Self-inject the proxy
@Service
public class OrderService {
    private final OrderService self;

    public OrderService(@Lazy OrderService self) {
        this.self = self;
    }

    @Transactional
    public void placeOrder() {
        self.internalMethod();   // ✅ through the proxy
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void internalMethod() { /* ... */ }
}

// 3. Use TransactionTemplate (programmatic)
```

### 2. Non-Public Methods

```java
@Transactional
private void privateMethod() { /* ❌ ignored by proxy */ }

@Transactional
protected void protectedMethod() { /* ❌ ignored (CGLIB can handle some, but avoid) */ }
```

Transactions only apply to **public** methods.

### 3. Calling from Outside Spring

```java
OrderService service = new OrderService();   // ❌ not a Spring bean
service.placeOrder();                        // no proxy, no transaction
```

### 4. The Exception Is Caught Inside

```java
@Transactional
public void process() {
    try {
        dangerousOperation();   // throws RuntimeException
    } catch (RuntimeException e) {
        log.warn("Handled: {}", e.getMessage());   // ❌ transaction still commits!
    }
}
```

Because the exception never propagates to the proxy, Spring sees no error. Roll back explicitly:

```java
catch (RuntimeException e) {
    TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
    log.warn("Rolled back: {}", e.getMessage());
}
```

### 5. Wrong Transaction Manager

With multiple data sources, Spring may pick the wrong manager:

```java
@Transactional("secondaryTransactionManager")   // explicit
public void useSecondaryDb() { /* ... */ }
```

### Checklist for "Why didn't it roll back?"

1. Was the method `public`?
2. Was it called from another bean (not self-invocation)?
3. Was the object a Spring-managed bean?
4. Did the exception propagate to the proxy?
5. Was it a checked exception (default = no rollback)?
6. Was the right transaction manager used?

---

## Distributed Transactions

A **distributed transaction** spans multiple resources (databases, message queues) and needs a **two-phase commit (2PC)** protocol coordinated by a transaction manager.

### The Challenge

```java
@Transactional
public void placeOrder(Order order) {
    orderDb.save(order);       // Database 1
    paymentDb.charge(order);   // Database 2
    eventPublisher.publish(order);  // Message queue
    // What if the queue publish fails after both DBs committed?
}
```

No single `DataSourceTransactionManager` can atomically commit across multiple resources.

### JTA (Java Transaction API)

```java
@Bean
public JtaTransactionManager transactionManager() {
    return new JtaTransactionManager();
}
```

With a JTA provider (Atomikos, Narayana, or an app-server JTA), Spring coordinates 2PC:

1. **Prepare phase** — ask each resource if it can commit
2. **Commit phase** — if all say yes, commit all; otherwise roll back all

### When Distributed Transactions Are the Answer

- Multiple relational databases in one operation
- Database + message queue in one operation
- Legacy systems requiring strict atomicity

### Why Modern Architecture Avoids Them

- ❌ Performance cost of 2PC
- ❌ Locking across resources
- ❌ Complexity and failure modes
- ❌ Doesn't scale horizontally

### The Modern Alternative: Saga Pattern

Instead of one atomic transaction, break the flow into **local transactions** with compensating actions:

```java
public void placeOrder(Order order) {
    try {
        orderService.createOrder(order);          // local tx 1
        paymentService.charge(order.getPayment()); // local tx 2
        inventoryService.reserve(order.getItems()); // local tx 3
    } catch (Exception e) {
        // compensating transactions
        paymentService.refund(order.getPayment());
        orderService.cancelOrder(order);
        throw e;
    }
}
```

See the Microservices documentation for full Saga coverage (Choreography vs Orchestration).

---

## Best Practices & Common Pitfalls

### Best Practices

- ✅ Put `@Transactional` on **service methods**, not repositories (repositories already have it)
- ✅ Use `@Transactional(readOnly = true)` at class level for query services
- ✅ Be explicit with `rollbackFor` for checked exceptions
- ✅ Keep transaction scope **small** — don't call remote services or send email inside a transaction
- ✅ Use `REQUIRES_NEW` only when truly independent (audit, logging)
- ✅ Prefer optimistic locking (`@Version`) for low-contention data
- ✅ Default to LAZY fetching; keep transactions open for the work, not the view

### Common Pitfalls

1. **Self-invocation** — `this.method()` bypasses the proxy
2. **Checked exceptions** not rolling back (use `rollbackFor`)
3. **Catching exceptions** inside transactional methods
4. **Long transactions** holding DB connections (timeout, contention)
5. **@Transactional on private methods** — silently ignored
6. **Side effects in a transaction** (emails, HTTP calls) — they execute even if the tx rolls back
7. **Assuming readOnly prevents writes** — it's a hint, not enforcement
8. **Putting @Transactional on controllers** — moves transaction boundary to the web layer

---

## Key Takeaways

- ✅ A transaction is an atomic unit of work with ACID guarantees
- ✅ Declarative `@Transactional` is preferred; `TransactionTemplate` for fine control
- ✅ `REQUIRED` joins an existing transaction; `REQUIRES_NEW` suspends it
- ✅ Isolation is a trade-off between consistency and concurrency
- ✅ Default rollback: runtime exceptions only; override with `rollbackFor`/`noRollbackFor`
- ✅ Self-invocation, private methods, and swallowed exceptions are the top "why didn't it roll back" causes
- ✅ Distributed transactions need JTA/2PC; modern systems prefer the Saga pattern

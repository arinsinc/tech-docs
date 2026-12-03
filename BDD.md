# Behavior-Driven Development (BDD)

## Table of Contents
1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
3. [Gherkin Syntax](#gherkin-syntax)
4. [BDD Workflow](#bdd-workflow)
5. [BDD with Java (Cucumber)](#bdd-with-java-cucumber)
6. [BDD with JavaScript (Jest + Cucumber)](#bdd-with-javascript-jest--cucumber)
7. [BDD with Python (Behave)](#bdd-with-python-behave)
8. [BDD in Spring Boot](#bdd-in-spring-boot)
9. [Behavioral Design Patterns in BDD (Java)](#behavioral-design-patterns-in-bdd-java)
   - [Strategy](#1-strategy-pattern)
   - [Observer](#2-observer-pattern)
   - [Command](#3-command-pattern)
   - [State](#4-state-pattern)
   - [Template Method](#5-template-method-pattern)
   - [Chain of Responsibility](#6-chain-of-responsibility-pattern)
   - [Mediator](#7-mediator-pattern)
   - [Visitor](#8-visitor-pattern)
   - [Memento](#9-memento-pattern)
10. [BDD vs TDD vs ATDD](#bdd-vs-tdd-vs-atdd)
11. [Scenario Patterns](#scenario-patterns)
12. [Page Object Model with BDD](#page-object-model-with-bdd)
13. [BDD Anti-Patterns](#bdd-anti-patterns)
14. [Best Practices](#best-practices)
15. [Tools & Frameworks](#tools--frameworks)

---

## Introduction

**Behavior-Driven Development (BDD)** is a software development approach that encourages collaboration between developers, QA engineers, and non-technical stakeholders (product owners, business analysts) by describing system behavior in plain, human-readable language.

BDD extends Test-Driven Development (TDD) by focusing on:
- **What** the system should do (behavior), not just **how** it does it
- Shared language between technical and non-technical team members
- Living documentation that stays in sync with code

### Why BDD?

| Problem | BDD Solution |
|---------|-------------|
| Requirements misunderstood | Plain language scenarios involving all stakeholders |
| Tests don't reflect business value | Scenarios written from the user's perspective |
| Documentation goes stale | Feature files serve as living, executable documentation |
| Communication gaps | Ubiquitous language shared by the whole team |

### The Three Amigos

BDD is most effective when three roles collaborate on writing scenarios:

```
┌─────────────────────────────────────────────┐
│               THREE AMIGOS                   │
│                                             │
│  🧑‍💼 Business Analyst  →  What to build      │
│  🧑‍💻 Developer         →  How to build it    │
│  🧑‍🔬 QA Engineer       →  What could go wrong│
│                                             │
│         ↓  Together they write  ↓           │
│         Feature files / Scenarios           │
└─────────────────────────────────────────────┘
```

---

## Core Concepts

### Given-When-Then

The fundamental structure of BDD scenarios follows the **Given-When-Then** pattern:

| Keyword | Purpose | Example |
|---------|---------|---------|
| **Given** | Describes the initial context / preconditions | "Given the user is logged in" |
| **When** | Describes the action or event | "When the user clicks 'Checkout'" |
| **Then** | Describes the expected outcome | "Then the order is placed successfully" |
| **And / But** | Extends any of the above steps | "And the confirmation email is sent" |

### Feature Files

Feature files are plain text files written in **Gherkin** language with `.feature` extension. They describe the behavior of a feature from a user's perspective.

```
Feature: User Authentication
  As a registered user
  I want to log into my account
  So that I can access my personal dashboard
  
  Scenario: Successful login with valid credentials
    Given the user is on the login page
    When the user enters valid credentials
    Then the user is redirected to the dashboard
```

---

## Gherkin Syntax

Gherkin is the language used to write BDD feature files. It is business-readable and domain-specific.

### Keywords

```gherkin
Feature:          # Name and description of the feature
  Background:     # Steps that run before each scenario in the feature
  Scenario:       # A concrete example of a behavior
  Scenario Outline: # Template for running the same scenario with multiple data sets
  Given           # Precondition / initial state
  When            # Action / event
  Then            # Expected outcome
  And             # Continuation of Given/When/Then
  But             # Negative continuation
  Examples:       # Data table for Scenario Outline
  @tag            # Tags for filtering/grouping scenarios
  """             # Doc String (multi-line string)
  |               # Data Table
```

### Complete Feature File Example

```gherkin
@authentication
Feature: User Login
  As a registered user
  I want to be able to log in
  So that I can access my account

  Background:
    Given the application is running
    And the database has a user with email "john@example.com" and password "secret123"

  @smoke @happy-path
  Scenario: Successful login
    Given I am on the login page
    When I enter email "john@example.com" and password "secret123"
    And I click the "Login" button
    Then I should be redirected to the dashboard
    And I should see "Welcome, John!" message

  @negative
  Scenario: Login with wrong password
    Given I am on the login page
    When I enter email "john@example.com" and password "wrongpassword"
    And I click the "Login" button
    Then I should see an error message "Invalid credentials"
    And I should remain on the login page

  @negative
  Scenario: Login with non-existent email
    Given I am on the login page
    When I enter email "unknown@example.com" and password "any-password"
    And I click the "Login" button
    Then I should see an error message "Invalid credentials"

  Scenario Outline: Login attempt with invalid input
    Given I am on the login page
    When I enter email "<email>" and password "<password>"
    And I click the "Login" button
    Then I should see validation error "<error>"

    Examples:
      | email              | password   | error                        |
      | ""                 | secret123  | Email is required            |
      | john@example.com   | ""         | Password is required         |
      | not-an-email       | secret123  | Please enter a valid email   |
      | john@example.com   | abc        | Password must be 6+ chars    |
```

### Doc Strings

Used for passing multi-line text to a step:

```gherkin
Scenario: Submit a support ticket
  Given I am logged in as "john@example.com"
  When I submit a ticket with the following message:
    """
    Hello Support Team,
    
    I am experiencing an issue with my account.
    Please help me reset my subscription.
    
    Thanks,
    John
    """
  Then the ticket should be created with status "OPEN"
```

### Data Tables

Used for passing tabular data to a step:

```gherkin
Scenario: Create multiple products
  Given the following products exist in the catalog:
    | name        | price  | category    | stock |
    | Laptop Pro  | 999.99 | Electronics | 50    |
    | Office Chair| 249.99 | Furniture   | 100   |
    | Notebook    | 4.99   | Stationery  | 500   |
  When I search for products in category "Electronics"
  Then I should see 1 product in the results
```

---

## BDD Workflow

```
  1. Discovery           2. Formulation          3. Automation
  ─────────────         ──────────────           ─────────────
  Business + Dev         Write scenarios          Implement step
  + QA discuss  ──────►  in Gherkin       ──────► definitions
  the feature            (Feature files)          to run tests

  ◄────────────────────── Repeat per Feature ──────────────────►
```

### Step-by-Step Process

1. **Understand the Feature**: Meet with stakeholders to understand what needs to be built
2. **Write Feature Files**: Collaboratively write `.feature` files using Gherkin
3. **Run Tests (Red)**: Execute tests — they should fail since nothing is implemented yet
4. **Write Step Definitions**: Map Gherkin steps to actual code
5. **Implement the Feature (Green)**: Write enough code to make tests pass
6. **Refactor**: Clean up code while keeping tests green
7. **Repeat**: Move to the next scenario

---

## BDD with Java (Cucumber)

### Maven Dependencies

```xml
<dependencies>
    <!-- Cucumber Core -->
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>7.15.0</version>
        <scope>test</scope>
    </dependency>
    <!-- Cucumber JUnit 5 -->
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit-platform-engine</artifactId>
        <version>7.15.0</version>
        <scope>test</scope>
    </dependency>
    <!-- JUnit 5 -->
    <dependency>
        <groupId>org.junit.platform</groupId>
        <artifactId>junit-platform-suite</artifactId>
        <version>1.10.1</version>
        <scope>test</scope>
    </dependency>
    <!-- Assertions -->
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>3.24.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Project Structure

```
src/
├── main/java/com/example/
│   ├── model/
│   │   ├── User.java
│   │   └── Order.java
│   ├── service/
│   │   ├── UserService.java
│   │   └── OrderService.java
│   └── repository/
│       └── UserRepository.java
└── test/
    ├── java/com/example/
    │   ├── runner/
    │   │   └── CucumberTestRunner.java
    │   └── steps/
    │       ├── LoginSteps.java
    │       └── OrderSteps.java
    └── resources/
        └── features/
            ├── login.feature
            └── order.feature
```

### Feature File: `login.feature`

```gherkin
Feature: User Login

  Background:
    Given the user database is clean
    And a user exists with email "alice@example.com" and password "password123"

  Scenario: Successful login
    When the user logs in with email "alice@example.com" and password "password123"
    Then the login should succeed
    And the user should receive an auth token

  Scenario: Login with wrong password
    When the user logs in with email "alice@example.com" and password "wrongpass"
    Then the login should fail with message "Invalid credentials"

  Scenario Outline: Login attempt with missing fields
    When the user logs in with email "<email>" and password "<password>"
    Then the login should fail with message "<message>"

    Examples:
      | email               | password    | message                  |
      |                     | password123 | Email cannot be blank    |
      | alice@example.com   |             | Password cannot be blank |
```

### Step Definitions: `LoginSteps.java`

```java
package com.example.steps;

import com.example.model.User;
import com.example.service.UserService;
import com.example.dto.LoginRequest;
import com.example.dto.LoginResponse;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import org.springframework.beans.factory.annotation.Autowired;

import static org.assertj.core.api.Assertions.*;

public class LoginSteps {

    @Autowired
    private UserService userService;

    private LoginResponse loginResponse;
    private Exception caughtException;

    @Before
    public void setUp() {
        loginResponse = null;
        caughtException = null;
    }

    @Given("the user database is clean")
    public void theUserDatabaseIsClean() {
        userService.deleteAll();
    }

    @Given("a user exists with email {string} and password {string}")
    public void aUserExistsWithEmailAndPassword(String email, String password) {
        userService.register(new User(email, password));
    }

    @When("the user logs in with email {string} and password {string}")
    public void theUserLogsInWithEmailAndPassword(String email, String password) {
        try {
            loginResponse = userService.login(new LoginRequest(email, password));
        } catch (Exception e) {
            caughtException = e;
        }
    }

    @Then("the login should succeed")
    public void theLoginShouldSucceed() {
        assertThat(caughtException).isNull();
        assertThat(loginResponse).isNotNull();
        assertThat(loginResponse.isSuccess()).isTrue();
    }

    @Then("the user should receive an auth token")
    public void theUserShouldReceiveAnAuthToken() {
        assertThat(loginResponse.getToken()).isNotBlank();
    }

    @Then("the login should fail with message {string}")
    public void theLoginShouldFailWithMessage(String expectedMessage) {
        if (caughtException != null) {
            assertThat(caughtException.getMessage()).isEqualTo(expectedMessage);
        } else {
            assertThat(loginResponse.isSuccess()).isFalse();
            assertThat(loginResponse.getMessage()).isEqualTo(expectedMessage);
        }
    }
}
```

### Test Runner: `CucumberTestRunner.java`

```java
package com.example.runner;

import org.junit.platform.suite.api.*;

@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(
    key = "cucumber.plugin",
    value = "pretty, html:target/cucumber-reports/report.html, json:target/cucumber-reports/report.json"
)
@ConfigurationParameter(
    key = "cucumber.filter.tags",
    value = "not @wip"
)
public class CucumberTestRunner {
    // Entry point for running all Cucumber tests
}
```

### Feature File: `order.feature`

```gherkin
Feature: Order Management
  As a customer
  I want to place and manage orders
  So that I can purchase products

  Background:
    Given the following products are available:
      | id   | name         | price | stock |
      | P001 | Laptop Pro   | 999   | 10    |
      | P002 | Wireless Mouse | 29  | 50    |

  Scenario: Place a valid order
    Given I am logged in as customer "bob@example.com"
    When I place an order for product "P001" with quantity 2
    Then the order should be created with status "PENDING"
    And the total price should be 1998.00
    And the stock of "P001" should decrease by 2

  Scenario: Place an order exceeding available stock
    Given I am logged in as customer "bob@example.com"
    When I place an order for product "P001" with quantity 15
    Then the order should fail with error "Insufficient stock"

  Scenario: Cancel a pending order
    Given I am logged in as customer "bob@example.com"
    And I have a pending order with id "ORD-001" for product "P002"
    When I cancel order "ORD-001"
    Then the order status should be "CANCELLED"
    And the stock of "P002" should be restored
```

### Step Definitions with Data Tables: `OrderSteps.java`

```java
package com.example.steps;

import com.example.dto.OrderRequest;
import com.example.model.Order;
import com.example.service.OrderService;
import com.example.service.ProductService;
import io.cucumber.datatable.DataTable;
import io.cucumber.java.en.*;

import java.util.List;
import java.util.Map;
import static org.assertj.core.api.Assertions.*;

public class OrderSteps {

    private final OrderService orderService;
    private final ProductService productService;

    private Order lastOrder;
    private Exception lastException;

    public OrderSteps(OrderService orderService, ProductService productService) {
        this.orderService = orderService;
        this.productService = productService;
    }

    @Given("the following products are available:")
    public void theFollowingProductsAreAvailable(DataTable dataTable) {
        List<Map<String, String>> rows = dataTable.asMaps();
        for (Map<String, String> row : rows) {
            productService.create(
                row.get("id"),
                row.get("name"),
                Double.parseDouble(row.get("price")),
                Integer.parseInt(row.get("stock"))
            );
        }
    }

    @When("I place an order for product {string} with quantity {int}")
    public void iPlaceAnOrderForProductWithQuantity(String productId, int quantity) {
        try {
            lastOrder = orderService.placeOrder(
                new OrderRequest(productId, quantity)
            );
        } catch (Exception e) {
            lastException = e;
        }
    }

    @Then("the order should be created with status {string}")
    public void theOrderShouldBeCreatedWithStatus(String expectedStatus) {
        assertThat(lastException).isNull();
        assertThat(lastOrder).isNotNull();
        assertThat(lastOrder.getStatus()).isEqualTo(expectedStatus);
    }

    @Then("the total price should be {double}")
    public void theTotalPriceShouldBe(double expectedTotal) {
        assertThat(lastOrder.getTotalPrice()).isEqualTo(expectedTotal);
    }

    @Then("the order should fail with error {string}")
    public void theOrderShouldFailWithError(String expectedError) {
        assertThat(lastException).isNotNull();
        assertThat(lastException.getMessage()).contains(expectedError);
    }
}
```

---

## BDD with JavaScript (Jest + Cucumber)

### Setup

```bash
npm install --save-dev @cucumber/cucumber jest
```

### Directory Structure

```
project/
├── features/
│   ├── shopping-cart.feature
│   └── step_definitions/
│       └── cart.steps.js
├── src/
│   └── ShoppingCart.js
└── cucumber.js
```

### `cucumber.js` Configuration

```javascript
module.exports = {
  default: {
    paths: ['features/**/*.feature'],
    require: ['features/step_definitions/**/*.js'],
    format: ['progress-bar', 'html:reports/cucumber.html'],
    parallel: 2
  }
};
```

### Feature File: `shopping-cart.feature`

```gherkin
Feature: Shopping Cart
  As a shopper
  I want to manage my shopping cart
  So that I can buy multiple items at once

  Scenario: Add a single item to an empty cart
    Given I have an empty shopping cart
    When I add a product "T-Shirt" priced at 25.00 with quantity 1
    Then my cart should contain 1 item
    And my cart total should be 25.00

  Scenario: Add multiple items to the cart
    Given I have an empty shopping cart
    When I add a product "T-Shirt" priced at 25.00 with quantity 2
    And I add a product "Jeans" priced at 60.00 with quantity 1
    Then my cart should contain 2 items
    And my cart total should be 110.00

  Scenario: Remove an item from the cart
    Given I have a cart with the following items:
      | product   | price | quantity |
      | T-Shirt   | 25.00 | 2        |
      | Jeans     | 60.00 | 1        |
    When I remove "T-Shirt" from the cart
    Then my cart should contain 1 item
    And my cart total should be 60.00

  Scenario: Apply a discount coupon
    Given I have a cart with total 100.00
    When I apply coupon code "SAVE10"
    Then my cart total should be 90.00
    And the discount applied should be 10.00

  Scenario: Attempt to checkout with an empty cart
    Given I have an empty shopping cart
    When I try to checkout
    Then I should see the error "Cart is empty"
```

### Step Definitions: `cart.steps.js`

```javascript
const { Given, When, Then, Before } = require('@cucumber/cucumber');
const { expect } = require('@jest/globals');
const ShoppingCart = require('../../src/ShoppingCart');

// Store state between steps
let cart;
let checkoutError;
let appliedDiscount;

Before(() => {
  cart = null;
  checkoutError = null;
  appliedDiscount = null;
});

// ── Given ──────────────────────────────────────────────────

Given('I have an empty shopping cart', () => {
  cart = new ShoppingCart();
});

Given('I have a cart with the following items:', (dataTable) => {
  cart = new ShoppingCart();
  const rows = dataTable.hashes(); // [{ product, price, quantity }]
  rows.forEach(({ product, price, quantity }) => {
    cart.addItem(product, parseFloat(price), parseInt(quantity));
  });
});

Given('I have a cart with total {float}', (total) => {
  cart = new ShoppingCart();
  cart.addItem('Generic Item', total, 1);
});

// ── When ───────────────────────────────────────────────────

When('I add a product {string} priced at {float} with quantity {int}', (name, price, quantity) => {
  cart.addItem(name, price, quantity);
});

When('I remove {string} from the cart', (productName) => {
  cart.removeItem(productName);
});

When('I apply coupon code {string}', (couponCode) => {
  appliedDiscount = cart.applyCoupon(couponCode);
});

When('I try to checkout', () => {
  try {
    cart.checkout();
  } catch (error) {
    checkoutError = error.message;
  }
});

// ── Then ───────────────────────────────────────────────────

Then('my cart should contain {int} item(s)', (expectedCount) => {
  expect(cart.itemCount()).toBe(expectedCount);
});

Then('my cart total should be {float}', (expectedTotal) => {
  expect(cart.total()).toBeCloseTo(expectedTotal, 2);
});

Then('the discount applied should be {float}', (expectedDiscount) => {
  expect(appliedDiscount).toBeCloseTo(expectedDiscount, 2);
});

Then('I should see the error {string}', (expectedError) => {
  expect(checkoutError).toBe(expectedError);
});
```

### Source Class: `ShoppingCart.js`

```javascript
class ShoppingCart {
  constructor() {
    this.items = new Map();
    this.discountPercent = 0;
  }

  addItem(name, price, quantity) {
    if (this.items.has(name)) {
      const existing = this.items.get(name);
      this.items.set(name, { ...existing, quantity: existing.quantity + quantity });
    } else {
      this.items.set(name, { name, price, quantity });
    }
  }

  removeItem(name) {
    this.items.delete(name);
  }

  applyCoupon(code) {
    const coupons = { SAVE10: 10, SAVE20: 20, HALFOFF: 50 };
    if (!coupons[code]) throw new Error(`Invalid coupon: ${code}`);
    this.discountPercent = coupons[code];
    const discount = (this.subtotal() * this.discountPercent) / 100;
    return discount;
  }

  subtotal() {
    let total = 0;
    this.items.forEach(({ price, quantity }) => {
      total += price * quantity;
    });
    return total;
  }

  total() {
    const sub = this.subtotal();
    return sub - (sub * this.discountPercent) / 100;
  }

  itemCount() {
    return this.items.size;
  }

  checkout() {
    if (this.items.size === 0) {
      throw new Error('Cart is empty');
    }
    return { items: [...this.items.values()], total: this.total() };
  }
}

module.exports = ShoppingCart;
```

---

## BDD with Python (Behave)

### Installation

```bash
pip install behave
```

### Project Structure

```
project/
├── features/
│   ├── bank_account.feature
│   ├── environment.py       # Hooks (before/after)
│   └── steps/
│       └── bank_steps.py
└── src/
    └── bank_account.py
```

### Feature File: `bank_account.feature`

```gherkin
Feature: Bank Account Operations
  As a bank customer
  I want to manage my bank account
  So that I can save and withdraw money

  Background:
    Given I have a bank account with balance 500.00

  Scenario: Deposit money
    When I deposit 200.00 into my account
    Then my account balance should be 700.00

  Scenario: Withdraw money
    When I withdraw 100.00 from my account
    Then my account balance should be 400.00

  Scenario: Withdraw more than available balance
    When I try to withdraw 600.00 from my account
    Then I should get an error "Insufficient funds"
    And my account balance should remain 500.00

  Scenario Outline: Multiple transactions
    When I deposit <deposit> into my account
    And I withdraw <withdrawal> from my account
    Then my account balance should be <final_balance>

    Examples:
      | deposit | withdrawal | final_balance |
      | 100     | 50         | 550           |
      | 500     | 200        | 800           |
      | 0       | 100        | 400           |
```

### Step Definitions: `bank_steps.py`

```python
from behave import given, when, then
from src.bank_account import BankAccount

# ── Given ─────────────────────────────────────────────────

@given('I have a bank account with balance {balance:f}')
def step_given_account_with_balance(context, balance):
    context.account = BankAccount(initial_balance=balance)
    context.error = None

# ── When ──────────────────────────────────────────────────

@when('I deposit {amount:f} into my account')
def step_when_deposit(context, amount):
    context.account.deposit(amount)

@when('I withdraw {amount:f} from my account')
def step_when_withdraw(context, amount):
    context.account.withdraw(amount)

@when('I try to withdraw {amount:f} from my account')
def step_when_try_withdraw(context, amount):
    try:
        context.account.withdraw(amount)
    except ValueError as e:
        context.error = str(e)

# ── Then ──────────────────────────────────────────────────

@then('my account balance should be {expected:f}')
def step_then_balance(context, expected):
    assert context.account.balance == expected, \
        f"Expected balance {expected}, but got {context.account.balance}"

@then('my account balance should remain {expected:f}')
def step_then_balance_unchanged(context, expected):
    assert context.account.balance == expected, \
        f"Expected balance to remain {expected}, but got {context.account.balance}"

@then('I should get an error {message}')
def step_then_error(context, message):
    message = message.strip('"')
    assert context.error == message, \
        f"Expected error '{message}', but got '{context.error}'"
```

### `environment.py` (Hooks)

```python
def before_all(context):
    """Runs once before all tests."""
    print("Starting BDD test suite...")

def before_scenario(context, scenario):
    """Runs before each scenario."""
    context.error = None
    print(f"\nRunning: {scenario.name}")

def after_scenario(context, scenario):
    """Runs after each scenario."""
    if scenario.status == 'failed':
        print(f"FAILED: {scenario.name}")
    else:
        print(f"PASSED: {scenario.name}")

def after_all(context):
    """Runs once after all tests."""
    print("BDD test suite complete.")
```

### Source Class: `bank_account.py`

```python
class BankAccount:
    def __init__(self, initial_balance: float = 0.0):
        if initial_balance < 0:
            raise ValueError("Initial balance cannot be negative")
        self._balance = initial_balance

    @property
    def balance(self) -> float:
        return self._balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self._balance += amount

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")
        if amount > self._balance:
            raise ValueError("Insufficient funds")
        self._balance -= amount
```

---

## BDD in Spring Boot

### Dependencies (`pom.xml`)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-spring</artifactId>
        <version>7.15.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>7.15.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit-platform-engine</artifactId>
        <version>7.15.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Spring Cucumber Configuration

```java
// CucumberSpringConfiguration.java
package com.example.bdd;

import io.cucumber.spring.CucumberContextConfiguration;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.SpringBootTest.WebEnvironment;

@CucumberContextConfiguration
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
public class CucumberSpringConfiguration {
    // Required bridge between Cucumber and Spring context
}
```

### Feature File: `product-api.feature`

```gherkin
Feature: Product REST API
  As an API consumer
  I want to manage products via REST endpoints
  So that I can integrate with the product catalog

  Scenario: Get all products
    Given the product catalog has the following entries:
      | id | name       | price  | category    |
      | 1  | Laptop     | 999.00 | Electronics |
      | 2  | Headphones | 79.00  | Electronics |
    When I send a GET request to "/api/products"
    Then the response status should be 200
    And the response should contain 2 products

  Scenario: Create a new product
    When I send a POST request to "/api/products" with body:
      """
      {
        "name": "Wireless Keyboard",
        "price": 49.99,
        "category": "Electronics",
        "stock": 100
      }
      """
    Then the response status should be 201
    And the response body should contain "Wireless Keyboard"
    And the product should be persisted in the database

  Scenario: Get a product by ID
    Given a product with id 1 exists
    When I send a GET request to "/api/products/1"
    Then the response status should be 200
    And the response body should contain "id" with value "1"

  Scenario: Get a non-existent product
    When I send a GET request to "/api/products/9999"
    Then the response status should be 404
    And the response body should contain "Product not found"
```

### Spring Boot Step Definitions

```java
package com.example.bdd.steps;

import com.example.model.Product;
import com.example.repository.ProductRepository;
import io.cucumber.datatable.DataTable;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;

import java.util.List;
import java.util.Map;
import static org.assertj.core.api.Assertions.*;

public class ProductApiSteps {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private ProductRepository productRepository;

    private ResponseEntity<String> lastResponse;

    @Before
    public void setUp() {
        productRepository.deleteAll();
        lastResponse = null;
    }

    private String baseUrl() {
        return "http://localhost:" + port;
    }

    @Given("the product catalog has the following entries:")
    public void theProductCatalogHasTheFollowingEntries(DataTable dataTable) {
        List<Map<String, String>> rows = dataTable.asMaps();
        rows.forEach(row -> {
            Product product = new Product();
            product.setId(Long.parseLong(row.get("id")));
            product.setName(row.get("name"));
            product.setPrice(Double.parseDouble(row.get("price")));
            product.setCategory(row.get("category"));
            productRepository.save(product);
        });
    }

    @When("I send a GET request to {string}")
    public void iSendAGetRequestTo(String path) {
        lastResponse = restTemplate.getForEntity(baseUrl() + path, String.class);
    }

    @When("I send a POST request to {string} with body:")
    public void iSendAPostRequestToWithBody(String path, String body) {
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        HttpEntity<String> request = new HttpEntity<>(body, headers);
        lastResponse = restTemplate.postForEntity(baseUrl() + path, request, String.class);
    }

    @Then("the response status should be {int}")
    public void theResponseStatusShouldBe(int expectedStatus) {
        assertThat(lastResponse.getStatusCode().value()).isEqualTo(expectedStatus);
    }

    @Then("the response should contain {int} products")
    public void theResponseShouldContainProducts(int expectedCount) {
        // Parse JSON response and assert count
        String body = lastResponse.getBody();
        assertThat(body).isNotNull();
        // Using simple string check; use JSONPath or ObjectMapper for production
        long count = body.chars().filter(c -> c == '{').count();
        assertThat(count).isEqualTo(expectedCount);
    }

    @Then("the response body should contain {string}")
    public void theResponseBodyShouldContain(String expectedText) {
        assertThat(lastResponse.getBody()).contains(expectedText);
    }

    @Then("the product should be persisted in the database")
    public void theProductShouldBePersistedInTheDatabase() {
        assertThat(productRepository.count()).isGreaterThan(0);
    }
}
```

---

## Behavioral Design Patterns in BDD (Java)

Behavioral design patterns define how objects interact and communicate. BDD is an ideal way to document and test these patterns because each pattern has clear, describable behavior that maps naturally to Gherkin scenarios. Below, every pattern is illustrated with a `.feature` file and its matching Cucumber step definitions and production code.

---

### 1. Strategy Pattern

Defines a family of interchangeable algorithms. BDD verifies that the correct algorithm is selected and produces the right result.

#### Feature: `payment-strategy.feature`

```gherkin
Feature: Payment Processing Strategy
  As a customer
  I want to pay using my preferred payment method
  So that I can complete my purchase flexibly

  Scenario: Pay with Credit Card
    Given I have a shopping cart worth 150.00
    When I choose "CREDIT_CARD" as my payment method
    And I process the payment
    Then the payment should succeed
    And the payment method used should be "Credit Card"

  Scenario: Pay with PayPal
    Given I have a shopping cart worth 75.50
    When I choose "PAYPAL" as my payment method
    And I process the payment
    Then the payment should succeed
    And the payment method used should be "PayPal"

  Scenario: Pay with unsupported method
    Given I have a shopping cart worth 50.00
    When I choose "BITCOIN" as my payment method
    Then the payment should fail with "Unsupported payment method: BITCOIN"
```

#### Production Code

```java
// PaymentStrategy.java
public interface PaymentStrategy {
    PaymentResult pay(double amount);
    String methodName();
}

// CreditCardStrategy.java
public class CreditCardStrategy implements PaymentStrategy {
    @Override
    public PaymentResult pay(double amount) {
        return new PaymentResult(true, "Credit Card", amount);
    }
    @Override
    public String methodName() { return "Credit Card"; }
}

// PayPalStrategy.java
public class PayPalStrategy implements PaymentStrategy {
    @Override
    public PaymentResult pay(double amount) {
        return new PaymentResult(true, "PayPal", amount);
    }
    @Override
    public String methodName() { return "PayPal"; }
}

// PaymentResult.java
public record PaymentResult(boolean success, String methodName, double amount) {}

// PaymentProcessor.java
public class PaymentProcessor {

    private static final Map<String, PaymentStrategy> STRATEGIES = Map.of(
        "CREDIT_CARD", new CreditCardStrategy(),
        "PAYPAL",      new PayPalStrategy()
    );

    public PaymentStrategy getStrategy(String type) {
        PaymentStrategy strategy = STRATEGIES.get(type);
        if (strategy == null) {
            throw new IllegalArgumentException("Unsupported payment method: " + type);
        }
        return strategy;
    }
}
```

#### Step Definitions: `PaymentStrategySteps.java`

```java
package com.example.steps;

import com.example.PaymentProcessor;
import com.example.PaymentResult;
import com.example.PaymentStrategy;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import static org.assertj.core.api.Assertions.*;

public class PaymentStrategySteps {

    private final PaymentProcessor processor = new PaymentProcessor();

    private double cartAmount;
    private PaymentStrategy selectedStrategy;
    private PaymentResult result;
    private Exception caughtException;

    @Before
    public void reset() {
        result           = null;
        caughtException  = null;
        selectedStrategy = null;
    }

    @Given("I have a shopping cart worth {double}")
    public void iHaveAShoppingCartWorth(double amount) {
        this.cartAmount = amount;
    }

    @When("I choose {string} as my payment method")
    public void iChooseAsMyPaymentMethod(String type) {
        try {
            selectedStrategy = processor.getStrategy(type);
        } catch (IllegalArgumentException e) {
            caughtException = e;
        }
    }

    @When("I process the payment")
    public void iProcessThePayment() {
        result = selectedStrategy.pay(cartAmount);
    }

    @Then("the payment should succeed")
    public void thePaymentShouldSucceed() {
        assertThat(result.success()).isTrue();
    }

    @Then("the payment method used should be {string}")
    public void thePaymentMethodUsedShouldBe(String expectedMethod) {
        assertThat(result.methodName()).isEqualTo(expectedMethod);
    }

    @Then("the payment should fail with {string}")
    public void thePaymentShouldFailWith(String expectedError) {
        assertThat(caughtException)
            .isNotNull()
            .hasMessageContaining(expectedError);
    }
}
```

---

### 2. Observer Pattern

One subject notifies multiple observers when its state changes. BDD verifies that observers are called correctly and in isolation.

#### Feature: `stock-observer.feature`

```gherkin
Feature: Stock Price Notification
  As a subscribed investor
  I want to be notified when a stock price changes
  So that I can react to market movements in real time

  Background:
    Given the stock "AAPL" has a current price of 175.00

  Scenario: Single observer is notified of a price change
    Given investor "Alice" is subscribed to "AAPL"
    When the price of "AAPL" changes to 180.00
    Then "Alice" should have received 1 notification
    And "Alice"'s last notification should show price 180.00

  Scenario: Multiple observers are all notified
    Given investor "Alice" is subscribed to "AAPL"
    And investor "Bob" is subscribed to "AAPL"
    When the price of "AAPL" changes to 190.00
    Then "Alice" should have received 1 notification
    And "Bob" should have received 1 notification

  Scenario: Unsubscribed observer is not notified
    Given investor "Alice" is subscribed to "AAPL"
    And investor "Alice" unsubscribes from "AAPL"
    When the price of "AAPL" changes to 200.00
    Then "Alice" should have received 0 notifications
```

#### Production Code

```java
// StockObserver.java
public interface StockObserver {
    void onPriceChange(String ticker, double newPrice);
}

// Investor.java
public class Investor implements StockObserver {
    private final String name;
    private final List<Double> receivedPrices = new ArrayList<>();

    public Investor(String name) { this.name = name; }

    @Override
    public void onPriceChange(String ticker, double newPrice) {
        receivedPrices.add(newPrice);
    }

    public int getNotificationCount()  { return receivedPrices.size(); }
    public double getLastPrice()       { return receivedPrices.get(receivedPrices.size() - 1); }
    public String getName()            { return name; }
}

// Stock.java
public class Stock {
    private final String ticker;
    private double price;
    private final List<StockObserver> observers = new ArrayList<>();

    public Stock(String ticker, double initialPrice) {
        this.ticker = ticker;
        this.price  = initialPrice;
    }

    public void subscribe(StockObserver observer)   { observers.add(observer); }
    public void unsubscribe(StockObserver observer) { observers.remove(observer); }

    public void setPrice(double newPrice) {
        this.price = newPrice;
        observers.forEach(o -> o.onPriceChange(ticker, newPrice));
    }

    public double getPrice() { return price; }
}
```

#### Step Definitions: `StockObserverSteps.java`

```java
package com.example.steps;

import com.example.Investor;
import com.example.Stock;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;

import java.util.HashMap;
import java.util.Map;
import static org.assertj.core.api.Assertions.*;

public class StockObserverSteps {

    private final Map<String, Stock>    stocks    = new HashMap<>();
    private final Map<String, Investor> investors = new HashMap<>();

    @Before
    public void reset() {
        stocks.clear();
        investors.clear();
    }

    @Given("the stock {string} has a current price of {double}")
    public void theStockHasCurrentPrice(String ticker, double price) {
        stocks.put(ticker, new Stock(ticker, price));
    }

    @Given("investor {string} is subscribed to {string}")
    public void investorIsSubscribedTo(String name, String ticker) {
        Investor investor = investors.computeIfAbsent(name, Investor::new);
        stocks.get(ticker).subscribe(investor);
    }

    @Given("investor {string} unsubscribes from {string}")
    public void investorUnsubscribes(String name, String ticker) {
        stocks.get(ticker).unsubscribe(investors.get(name));
    }

    @When("the price of {string} changes to {double}")
    public void thePriceChangesTo(String ticker, double newPrice) {
        stocks.get(ticker).setPrice(newPrice);
    }

    @Then("{string} should have received {int} notification(s)")
    public void shouldHaveReceivedNotifications(String name, int expected) {
        assertThat(investors.get(name).getNotificationCount()).isEqualTo(expected);
    }

    @Then("{string}'s last notification should show price {double}")
    public void lastNotificationShouldShowPrice(String name, double expectedPrice) {
        assertThat(investors.get(name).getLastPrice()).isEqualTo(expectedPrice);
    }
}
```

---

### 3. Command Pattern

Encapsulates requests as objects, enabling undo/redo and operation queuing. BDD verifies the execute and undo lifecycles.

#### Feature: `text-editor-command.feature`

```gherkin
Feature: Text Editor with Undo/Redo
  As a user
  I want to type and undo text edits
  So that I can correct mistakes without losing work

  Scenario: Type text and undo
    Given I have an empty document
    When I type "Hello"
    And I type " World"
    Then the document should contain "Hello World"
    When I undo
    Then the document should contain "Hello"
    When I undo
    Then the document should be empty

  Scenario: Undo then redo
    Given I have an empty document
    When I type "Java"
    And I type " Rocks"
    And I undo
    Then the document should contain "Java"
    When I redo
    Then the document should contain "Java Rocks"

  Scenario: Delete text and undo deletion
    Given I have an empty document
    When I type "Hello World"
    And I delete the last 6 characters
    Then the document should contain "Hello"
    When I undo
    Then the document should contain "Hello World"
```

#### Production Code

```java
// EditorCommand.java
public interface EditorCommand {
    void execute();
    void undo();
}

// Document.java
public class Document {
    private StringBuilder content = new StringBuilder();

    public void append(String text)     { content.append(text); }
    public void removeLast(int length)  { content.delete(content.length() - length, content.length()); }
    public String getContent()          { return content.toString(); }
}

// TypeCommand.java
public class TypeCommand implements EditorCommand {
    private final Document document;
    private final String   text;

    public TypeCommand(Document document, String text) {
        this.document = document;
        this.text     = text;
    }

    @Override public void execute() { document.append(text); }
    @Override public void undo()    { document.removeLast(text.length()); }
}

// DeleteCommand.java
public class DeleteCommand implements EditorCommand {
    private final Document document;
    private final int      length;
    private String         deletedText;

    public DeleteCommand(Document document, int length) {
        this.document = document;
        this.length   = length;
    }

    @Override
    public void execute() {
        String content = document.getContent();
        deletedText = content.substring(content.length() - length);
        document.removeLast(length);
    }

    @Override
    public void undo() { document.append(deletedText); }
}

// CommandHistory.java
public class CommandHistory {
    private final Deque<EditorCommand> history = new ArrayDeque<>();
    private final Deque<EditorCommand> redoStack = new ArrayDeque<>();

    public void execute(EditorCommand command) {
        command.execute();
        history.push(command);
        redoStack.clear();
    }

    public void undo() {
        if (!history.isEmpty()) {
            EditorCommand cmd = history.pop();
            cmd.undo();
            redoStack.push(cmd);
        }
    }

    public void redo() {
        if (!redoStack.isEmpty()) {
            EditorCommand cmd = redoStack.pop();
            cmd.execute();
            history.push(cmd);
        }
    }
}
```

#### Step Definitions: `EditorCommandSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import static org.assertj.core.api.Assertions.*;

public class EditorCommandSteps {

    private Document       document;
    private CommandHistory history;

    @Before
    public void setUp() {
        document = new Document();
        history  = new CommandHistory();
    }

    @Given("I have an empty document")
    public void iHaveAnEmptyDocument() {
        assertThat(document.getContent()).isEmpty();
    }

    @When("I type {string}")
    public void iType(String text) {
        history.execute(new TypeCommand(document, text));
    }

    @When("I delete the last {int} characters")
    public void iDeleteTheLastCharacters(int count) {
        history.execute(new DeleteCommand(document, count));
    }

    @When("I undo")
    public void iUndo() { history.undo(); }

    @When("I redo")
    public void iRedo() { history.redo(); }

    @Then("the document should contain {string}")
    public void theDocumentShouldContain(String expected) {
        assertThat(document.getContent()).isEqualTo(expected);
    }

    @Then("the document should be empty")
    public void theDocumentShouldBeEmpty() {
        assertThat(document.getContent()).isEmpty();
    }
}
```

---

### 4. State Pattern

Allows an object to change its behavior when its state changes. BDD explicitly documents every legal and illegal state transition.

#### Feature: `order-state.feature`

```gherkin
Feature: Order State Machine
  As an order management system
  I want each order to transition through well-defined states
  So that invalid operations are prevented at every stage

  Scenario: Full happy-path order lifecycle
    Given a new order "ORD-001" is created
    Then the order status should be "PENDING"
    When the order "ORD-001" is confirmed
    Then the order status should be "PROCESSING"
    When the order "ORD-001" is shipped
    Then the order status should be "SHIPPED"
    When the order "ORD-001" is delivered
    Then the order status should be "DELIVERED"

  Scenario: Cancel a pending order
    Given a new order "ORD-002" is created
    When the order "ORD-002" is cancelled
    Then the order status should be "CANCELLED"

  Scenario: Cannot ship an unconfirmed order
    Given a new order "ORD-003" is created
    When the order "ORD-003" is shipped
    Then the operation should fail with "Cannot ship a PENDING order"

  Scenario: Cannot cancel a delivered order
    Given a new order "ORD-004" is created
    When the order "ORD-004" is confirmed
    And the order "ORD-004" is shipped
    And the order "ORD-004" is delivered
    When the order "ORD-004" is cancelled
    Then the operation should fail with "Cannot cancel a DELIVERED order"
```

#### Production Code

```java
// OrderStatus.java
public enum OrderStatus { PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELLED }

// OrderState.java
public interface OrderState {
    void confirm(Order order);
    void ship(Order order);
    void deliver(Order order);
    void cancel(Order order);
    OrderStatus status();
}

// PendingState.java
public class PendingState implements OrderState {
    @Override public void confirm(Order o) { o.setState(new ProcessingState()); }
    @Override public void ship(Order o)    { throw new IllegalStateException("Cannot ship a PENDING order"); }
    @Override public void deliver(Order o) { throw new IllegalStateException("Cannot deliver a PENDING order"); }
    @Override public void cancel(Order o)  { o.setState(new CancelledState()); }
    @Override public OrderStatus status()  { return OrderStatus.PENDING; }
}

// ProcessingState.java
public class ProcessingState implements OrderState {
    @Override public void confirm(Order o) { throw new IllegalStateException("Order already confirmed"); }
    @Override public void ship(Order o)    { o.setState(new ShippedState()); }
    @Override public void deliver(Order o) { throw new IllegalStateException("Cannot deliver a PROCESSING order"); }
    @Override public void cancel(Order o)  { o.setState(new CancelledState()); }
    @Override public OrderStatus status()  { return OrderStatus.PROCESSING; }
}

// ShippedState.java
public class ShippedState implements OrderState {
    @Override public void confirm(Order o) { throw new IllegalStateException("Order already shipped"); }
    @Override public void ship(Order o)    { throw new IllegalStateException("Order already shipped"); }
    @Override public void deliver(Order o) { o.setState(new DeliveredState()); }
    @Override public void cancel(Order o)  { throw new IllegalStateException("Cannot cancel a SHIPPED order"); }
    @Override public OrderStatus status()  { return OrderStatus.SHIPPED; }
}

// DeliveredState.java
public class DeliveredState implements OrderState {
    @Override public void confirm(Order o) { throw new IllegalStateException("Order already delivered"); }
    @Override public void ship(Order o)    { throw new IllegalStateException("Order already delivered"); }
    @Override public void deliver(Order o) { throw new IllegalStateException("Order already delivered"); }
    @Override public void cancel(Order o)  { throw new IllegalStateException("Cannot cancel a DELIVERED order"); }
    @Override public OrderStatus status()  { return OrderStatus.DELIVERED; }
}

// CancelledState.java
public class CancelledState implements OrderState {
    @Override public void confirm(Order o) { throw new IllegalStateException("Order is cancelled"); }
    @Override public void ship(Order o)    { throw new IllegalStateException("Order is cancelled"); }
    @Override public void deliver(Order o) { throw new IllegalStateException("Order is cancelled"); }
    @Override public void cancel(Order o)  { throw new IllegalStateException("Already cancelled"); }
    @Override public OrderStatus status()  { return OrderStatus.CANCELLED; }
}

// Order.java
public class Order {
    private final String id;
    private OrderState state = new PendingState();

    public Order(String id) { this.id = id; }

    public void setState(OrderState state) { this.state = state; }
    public OrderStatus getStatus()         { return state.status(); }
    public void confirm()                  { state.confirm(this); }
    public void ship()                     { state.ship(this); }
    public void deliver()                  { state.deliver(this); }
    public void cancel()                   { state.cancel(this); }
}
```

#### Step Definitions: `OrderStateSteps.java`

```java
package com.example.steps;

import com.example.Order;
import com.example.OrderStatus;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;

import java.util.HashMap;
import java.util.Map;
import static org.assertj.core.api.Assertions.*;

public class OrderStateSteps {

    private final Map<String, Order> orders = new HashMap<>();
    private Exception caughtException;

    @Before
    public void reset() {
        orders.clear();
        caughtException = null;
    }

    @Given("a new order {string} is created")
    public void aNewOrderIsCreated(String orderId) {
        orders.put(orderId, new Order(orderId));
    }

    @When("the order {string} is confirmed")
    public void theOrderIsConfirmed(String orderId) {
        tryOperation(() -> orders.get(orderId).confirm());
    }

    @When("the order {string} is shipped")
    public void theOrderIsShipped(String orderId) {
        tryOperation(() -> orders.get(orderId).ship());
    }

    @When("the order {string} is delivered")
    public void theOrderIsDelivered(String orderId) {
        tryOperation(() -> orders.get(orderId).deliver());
    }

    @When("the order {string} is cancelled")
    public void theOrderIsCancelled(String orderId) {
        tryOperation(() -> orders.get(orderId).cancel());
    }

    @Then("the order status should be {string}")
    public void theOrderStatusShouldBe(String expected) {
        // find the last-touched order from the scenario context
        Order order = orders.values().stream().reduce((a, b) -> b).orElseThrow();
        assertThat(order.getStatus()).isEqualTo(OrderStatus.valueOf(expected));
    }

    @Then("the operation should fail with {string}")
    public void theOperationShouldFailWith(String expectedMessage) {
        assertThat(caughtException)
            .isNotNull()
            .hasMessageContaining(expectedMessage);
    }

    private void tryOperation(Runnable op) {
        try { op.run(); } catch (IllegalStateException e) { caughtException = e; }
    }
}
```

---

### 5. Template Method Pattern

Defines an algorithm skeleton in a base class and defers the variable steps to subclasses. BDD verifies the overall pipeline as well as each variant.

#### Feature: `report-generator.feature`

```gherkin
Feature: Report Generation Pipeline
  As a reporting system
  I want to generate reports by following a fixed pipeline
  So that all report types share the same structure but differ in content

  Scenario: Generate a Sales Report
    Given report data with period "Q1 2026" and 3 sales entries
    When I generate a "SALES" report
    Then the report should start with "=== Sales Report ==="
    And the report should contain the period "Q1 2026"
    And the report should contain 3 data rows
    And the report footer should contain today's date

  Scenario: Generate a User Activity Report
    Given report data with 5 active users
    When I generate a "USER_ACTIVITY" report
    Then the report should start with "=== User Activity Report ==="
    And the report should contain "Total users: 5"
    And the report footer should contain today's date

  Scenario: Generate a report with no data
    Given report data with 0 sales entries
    When I generate a "SALES" report
    Then the report should contain "No data available"
```

#### Production Code

```java
// ReportGenerator.java  (Template)
public abstract class ReportGenerator {

    // Template method — fixed skeleton
    public final String generate(ReportData data) {
        String title  = buildTitle();
        String header = buildHeader(data);
        String body   = data.isEmpty() ? "No data available" : buildBody(data);
        String footer = buildFooter();
        return String.join("\n", title, header, body, footer);
    }

    protected abstract String buildTitle();
    protected abstract String buildHeader(ReportData data);
    protected abstract String buildBody(ReportData data);

    // Hook with default implementation
    protected String buildFooter() {
        return "Generated on: " + LocalDate.now();
    }
}

// SalesReportGenerator.java
public class SalesReportGenerator extends ReportGenerator {
    @Override
    protected String buildTitle()  { return "=== Sales Report ==="; }

    @Override
    protected String buildHeader(ReportData data) {
        return "Period: " + data.getPeriod();
    }

    @Override
    protected String buildBody(ReportData data) {
        return data.getEntries().stream()
            .map(e -> e.getLabel() + ": $" + e.getValue())
            .collect(Collectors.joining("\n"));
    }
}

// UserActivityReportGenerator.java
public class UserActivityReportGenerator extends ReportGenerator {
    @Override
    protected String buildTitle()  { return "=== User Activity Report ==="; }

    @Override
    protected String buildHeader(ReportData data) {
        return "Total users: " + data.getEntries().size();
    }

    @Override
    protected String buildBody(ReportData data) {
        return data.getEntries().stream()
            .map(e -> "- " + e.getLabel())
            .collect(Collectors.joining("\n"));
    }
}

// ReportFactory.java
public class ReportFactory {
    public static ReportGenerator create(String type) {
        return switch (type) {
            case "SALES"         -> new SalesReportGenerator();
            case "USER_ACTIVITY" -> new UserActivityReportGenerator();
            default -> throw new IllegalArgumentException("Unknown report type: " + type);
        };
    }
}
```

#### Step Definitions: `ReportTemplateSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.java.en.*;

import java.time.LocalDate;
import java.util.stream.IntStream;
import static org.assertj.core.api.Assertions.*;

public class ReportTemplateSteps {

    private ReportData data;
    private String     generatedReport;

    @Given("report data with period {string} and {int} sales entries")
    public void reportDataWithPeriodAndSalesEntries(String period, int count) {
        data = new ReportData(period);
        IntStream.rangeClosed(1, count)
            .forEach(i -> data.addEntry(new ReportEntry("Product " + i, i * 100.0)));
    }

    @Given("report data with {int} active users")
    public void reportDataWithActiveUsers(int count) {
        data = new ReportData("N/A");
        IntStream.rangeClosed(1, count)
            .forEach(i -> data.addEntry(new ReportEntry("User " + i, 0)));
    }

    @Given("report data with {int} sales entries")
    public void reportDataWithSalesEntries(int count) {
        data = new ReportData("N/A");
        // zero entries → empty report
    }

    @When("I generate a {string} report")
    public void iGenerateAReport(String type) {
        generatedReport = ReportFactory.create(type).generate(data);
    }

    @Then("the report should start with {string}")
    public void theReportShouldStartWith(String expected) {
        assertThat(generatedReport).startsWith(expected);
    }

    @Then("the report should contain the period {string}")
    public void theReportShouldContainPeriod(String period) {
        assertThat(generatedReport).contains(period);
    }

    @Then("the report should contain {int} data rows")
    public void theReportShouldContainDataRows(int count) {
        long rows = generatedReport.lines()
            .filter(l -> l.startsWith("Product "))
            .count();
        assertThat(rows).isEqualTo(count);
    }

    @Then("the report should contain {string}")
    public void theReportShouldContain(String text) {
        assertThat(generatedReport).contains(text);
    }

    @Then("the report footer should contain today's date")
    public void theReportFooterShouldContainTodaysDate() {
        assertThat(generatedReport).contains(LocalDate.now().toString());
    }
}
```

---

### 6. Chain of Responsibility Pattern

Passes a request along a chain of handlers, each deciding whether to process it or forward it. BDD verifies which handler processes the request and in what order.

#### Feature: `support-ticket.feature`

```gherkin
Feature: Support Ticket Escalation
  As a customer support system
  I want support tickets to be escalated through a handler chain
  So that each ticket is handled by the right team

  Scenario: Low-priority ticket handled by Level-1 support
    Given a support ticket with priority "LOW"
    When the ticket is submitted to the support chain
    Then the ticket should be handled by "Level-1 Support"

  Scenario: Medium-priority ticket escalated to Level-2
    Given a support ticket with priority "MEDIUM"
    When the ticket is submitted to the support chain
    Then the ticket should be handled by "Level-2 Support"

  Scenario: High-priority ticket escalated to Level-3
    Given a support ticket with priority "HIGH"
    When the ticket is submitted to the support chain
    Then the ticket should be handled by "Level-3 Support"

  Scenario: Critical ticket escalated to Management
    Given a support ticket with priority "CRITICAL"
    When the ticket is submitted to the support chain
    Then the ticket should be handled by "Management"

  Scenario: All handlers refuse an unknown priority
    Given a support ticket with priority "UNKNOWN"
    When the ticket is submitted to the support chain
    Then the ticket should remain unhandled
```

#### Production Code

```java
// Priority.java
public enum Priority { LOW, MEDIUM, HIGH, CRITICAL, UNKNOWN }

// SupportTicket.java
public class SupportTicket {
    private final Priority priority;
    private String         handledBy;

    public SupportTicket(Priority priority) { this.priority = priority; }
    public Priority getPriority()           { return priority; }
    public void setHandledBy(String team)   { this.handledBy = team; }
    public String getHandledBy()            { return handledBy; }
    public boolean isHandled()              { return handledBy != null; }
}

// SupportHandler.java  (abstract handler)
public abstract class SupportHandler {
    private SupportHandler next;

    public SupportHandler setNext(SupportHandler next) {
        this.next = next;
        return next;
    }

    public void handle(SupportTicket ticket) {
        if (canHandle(ticket)) {
            process(ticket);
        } else if (next != null) {
            next.handle(ticket);
        }
    }

    protected abstract boolean canHandle(SupportTicket ticket);
    protected abstract void    process(SupportTicket ticket);
}

// Level1Handler.java
public class Level1Handler extends SupportHandler {
    @Override protected boolean canHandle(SupportTicket t) { return t.getPriority() == Priority.LOW; }
    @Override protected void    process(SupportTicket t)   { t.setHandledBy("Level-1 Support"); }
}

// Level2Handler.java
public class Level2Handler extends SupportHandler {
    @Override protected boolean canHandle(SupportTicket t) { return t.getPriority() == Priority.MEDIUM; }
    @Override protected void    process(SupportTicket t)   { t.setHandledBy("Level-2 Support"); }
}

// Level3Handler.java
public class Level3Handler extends SupportHandler {
    @Override protected boolean canHandle(SupportTicket t) { return t.getPriority() == Priority.HIGH; }
    @Override protected void    process(SupportTicket t)   { t.setHandledBy("Level-3 Support"); }
}

// ManagementHandler.java
public class ManagementHandler extends SupportHandler {
    @Override protected boolean canHandle(SupportTicket t) { return t.getPriority() == Priority.CRITICAL; }
    @Override protected void    process(SupportTicket t)   { t.setHandledBy("Management"); }
}

// SupportChainFactory.java
public class SupportChainFactory {
    public static SupportHandler buildChain() {
        SupportHandler l1 = new Level1Handler();
        SupportHandler l2 = new Level2Handler();
        SupportHandler l3 = new Level3Handler();
        SupportHandler mg = new ManagementHandler();
        l1.setNext(l2).setNext(l3).setNext(mg);  // chaining via setNext return
        // wait — setNext returns the next, so chain correctly:
        return l1;
    }
}
```

#### Step Definitions: `SupportChainSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.java.en.*;
import static org.assertj.core.api.Assertions.*;

public class SupportChainSteps {

    private SupportTicket ticket;

    @Given("a support ticket with priority {string}")
    public void aSupportTicketWithPriority(String priorityStr) {
        ticket = new SupportTicket(Priority.valueOf(priorityStr));
    }

    @When("the ticket is submitted to the support chain")
    public void theTicketIsSubmittedToTheSupportChain() {
        SupportChainFactory.buildChain().handle(ticket);
    }

    @Then("the ticket should be handled by {string}")
    public void theTicketShouldBeHandledBy(String expectedTeam) {
        assertThat(ticket.isHandled()).isTrue();
        assertThat(ticket.getHandledBy()).isEqualTo(expectedTeam);
    }

    @Then("the ticket should remain unhandled")
    public void theTicketShouldRemainUnhandled() {
        assertThat(ticket.isHandled()).isFalse();
    }
}
```

---

### 7. Mediator Pattern

Centralises communication between objects so they don't refer to each other directly. BDD verifies message routing and decoupling.

#### Feature: `chat-mediator.feature`

```gherkin
Feature: Chat Room Mediator
  As a chat application
  I want all messages to pass through a central chat room
  So that users are decoupled from each other

  Background:
    Given the following users are in the chat room:
      | username |
      | Alice    |
      | Bob      |
      | Carol    |

  Scenario: Broadcast message reaches all other users
    When "Alice" sends the message "Hello everyone!"
    Then "Bob" should have received the message "Hello everyone!" from "Alice"
    And "Carol" should have received the message "Hello everyone!" from "Alice"
    And "Alice" should NOT have received her own message

  Scenario: Private message reaches only the recipient
    When "Alice" sends a private message "Hey Bob!" to "Bob"
    Then "Bob" should have received the message "Hey Bob!" from "Alice"
    And "Carol" should NOT have received any message

  Scenario: User who leaves the room stops receiving messages
    Given "Carol" leaves the chat room
    When "Alice" sends the message "Is anyone there?"
    Then "Bob" should have received the message "Is anyone there?" from "Alice"
    And "Carol" should NOT have received any message
```

#### Production Code

```java
// ChatMediator.java
public interface ChatMediator {
    void register(ChatUser user);
    void unregister(ChatUser user);
    void sendBroadcast(String message, ChatUser from);
    void sendPrivate(String message, ChatUser from, String toUsername);
}

// ChatUser.java
public class ChatUser {
    private final String         username;
    private final ChatMediator   mediator;
    private final List<String>   inbox = new ArrayList<>();

    public ChatUser(String username, ChatMediator mediator) {
        this.username = username;
        this.mediator = mediator;
        mediator.register(this);
    }

    public void send(String message) {
        mediator.sendBroadcast(message, this);
    }

    public void sendTo(String message, String recipient) {
        mediator.sendPrivate(message, this, recipient);
    }

    public void receive(String message, String from) {
        inbox.add(from + ": " + message);
    }

    public boolean hasReceived(String message, String from) {
        return inbox.contains(from + ": " + message);
    }

    public boolean hasAnyMessage() { return !inbox.isEmpty(); }
    public String  getUsername()   { return username; }
    public void    leave()         { mediator.unregister(this); }
}

// ChatRoom.java
public class ChatRoom implements ChatMediator {
    private final Map<String, ChatUser> users = new LinkedHashMap<>();

    @Override
    public void register(ChatUser user) {
        users.put(user.getUsername(), user);
    }

    @Override
    public void unregister(ChatUser user) {
        users.remove(user.getUsername());
    }

    @Override
    public void sendBroadcast(String message, ChatUser from) {
        users.values().stream()
            .filter(u -> !u.getUsername().equals(from.getUsername()))
            .forEach(u -> u.receive(message, from.getUsername()));
    }

    @Override
    public void sendPrivate(String message, ChatUser from, String toUsername) {
        ChatUser recipient = users.get(toUsername);
        if (recipient != null) {
            recipient.receive(message, from.getUsername());
        }
    }
}
```

#### Step Definitions: `ChatMediatorSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.datatable.DataTable;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;

import java.util.HashMap;
import java.util.Map;
import static org.assertj.core.api.Assertions.*;

public class ChatMediatorSteps {

    private ChatRoom             chatRoom;
    private Map<String, ChatUser> users;

    @Before
    public void setUp() {
        chatRoom = new ChatRoom();
        users    = new HashMap<>();
    }

    @Given("the following users are in the chat room:")
    public void theFollowingUsersAreInTheChatRoom(DataTable table) {
        table.asList().stream()
            .skip(1)   // skip header "username"
            .forEach(name -> users.put(name, new ChatUser(name, chatRoom)));
    }

    @Given("{string} leaves the chat room")
    public void leavesTheChatRoom(String username) {
        users.get(username).leave();
    }

    @When("{string} sends the message {string}")
    public void sendsBroadcast(String from, String message) {
        users.get(from).send(message);
    }

    @When("{string} sends a private message {string} to {string}")
    public void sendsPrivateMessage(String from, String message, String to) {
        users.get(from).sendTo(message, to);
    }

    @Then("{string} should have received the message {string} from {string}")
    public void shouldHaveReceivedMessageFrom(String recipient, String message, String sender) {
        assertThat(users.get(recipient).hasReceived(message, sender)).isTrue();
    }

    @Then("{string} should NOT have received her own message")
    public void shouldNotHaveReceivedOwnMessage(String username) {
        assertThat(users.get(username).hasAnyMessage()).isFalse();
    }

    @Then("{string} should NOT have received any message")
    public void shouldNotHaveReceivedAnyMessage(String username) {
        assertThat(users.get(username).hasAnyMessage()).isFalse();
    }
}
```

---

### 8. Visitor Pattern

Adds new operations to a class hierarchy without modifying the classes. BDD verifies that each visitor produces the correct output for every element type.

#### Feature: `shape-visitor.feature`

```gherkin
Feature: Shape Visitor Operations
  As a geometry engine
  I want to perform different operations on shapes
  Without changing the shape classes themselves

  Scenario Outline: Calculate area of shapes
    Given a <shape> with dimensions <dimensions>
    When I apply the "AREA" visitor
    Then the result should be <expected_area>

    Examples:
      | shape     | dimensions       | expected_area |
      | circle    | radius=5         | 78.54         |
      | rectangle | width=4,height=6 | 24.0          |
      | triangle  | base=3,height=4  | 6.0           |

  Scenario Outline: Calculate perimeter of shapes
    Given a <shape> with dimensions <dimensions>
    When I apply the "PERIMETER" visitor
    Then the result should be <expected_perimeter>

    Examples:
      | shape     | dimensions       | expected_perimeter |
      | circle    | radius=5         | 31.42             |
      | rectangle | width=4,height=6 | 20.0              |

  Scenario: Export multiple shapes to SVG
    Given the following shapes:
      | shape     | dimensions       |
      | circle    | radius=3         |
      | rectangle | width=5,height=2 |
    When I apply the "SVG" visitor to all shapes
    Then the SVG output should contain "<circle"
    And the SVG output should contain "<rect"

  Scenario: Apply two different visitors to the same shape without modifying it
    Given a circle with dimensions radius=7
    When I apply the "AREA" visitor
    Then the result should be 153.94
    When I apply the "PERIMETER" visitor
    Then the result should be 43.98
```

#### Production Code

```java
// Shape.java  (Element interface)
public interface Shape {
    <T> T accept(ShapeVisitor<T> visitor);
}

// ShapeVisitor.java  (Visitor interface)
public interface ShapeVisitor<T> {
    T visitCircle(Circle circle);
    T visitRectangle(Rectangle rectangle);
    T visitTriangle(Triangle triangle);
}

// Circle.java
public class Circle implements Shape {
    private final double radius;
    public Circle(double radius)          { this.radius = radius; }
    public double getRadius()             { return radius; }
    @Override
    public <T> T accept(ShapeVisitor<T> v) { return v.visitCircle(this); }
}

// Rectangle.java
public class Rectangle implements Shape {
    private final double width, height;
    public Rectangle(double width, double height) { this.width = width; this.height = height; }
    public double getWidth()  { return width; }
    public double getHeight() { return height; }
    @Override
    public <T> T accept(ShapeVisitor<T> v) { return v.visitRectangle(this); }
}

// Triangle.java
public class Triangle implements Shape {
    private final double base, height;
    public Triangle(double base, double height) { this.base = base; this.height = height; }
    public double getBase()   { return base; }
    public double getHeight() { return height; }
    @Override
    public <T> T accept(ShapeVisitor<T> v) { return v.visitTriangle(this); }
}

// AreaVisitor.java
public class AreaVisitor implements ShapeVisitor<Double> {
    @Override public Double visitCircle(Circle c)       { return Math.PI * c.getRadius() * c.getRadius(); }
    @Override public Double visitRectangle(Rectangle r) { return r.getWidth() * r.getHeight(); }
    @Override public Double visitTriangle(Triangle t)   { return 0.5 * t.getBase() * t.getHeight(); }
}

// PerimeterVisitor.java
public class PerimeterVisitor implements ShapeVisitor<Double> {
    @Override public Double visitCircle(Circle c)       { return 2 * Math.PI * c.getRadius(); }
    @Override public Double visitRectangle(Rectangle r) { return 2 * (r.getWidth() + r.getHeight()); }
    @Override public Double visitTriangle(Triangle t) {
        double hypotenuse = Math.sqrt(t.getBase() * t.getBase() + t.getHeight() * t.getHeight());
        return t.getBase() + t.getHeight() + hypotenuse;
    }
}

// SvgVisitor.java
public class SvgVisitor implements ShapeVisitor<String> {
    @Override public String visitCircle(Circle c)       { return String.format("<circle r=\"%.0f\" cx=\"50\" cy=\"50\"/>", c.getRadius()); }
    @Override public String visitRectangle(Rectangle r) { return String.format("<rect width=\"%.0f\" height=\"%.0f\"/>", r.getWidth(), r.getHeight()); }
    @Override public String visitTriangle(Triangle t)   { return String.format("<polygon points=\"0,%.0f %.0f,%.0f %.0f,0\"/>", t.getHeight(), t.getBase(), t.getHeight(), t.getBase() / 2); }
}

// VisitorFactory.java
public class VisitorFactory {
    public static ShapeVisitor<Double> numericVisitor(String type) {
        return switch (type) {
            case "AREA"      -> new AreaVisitor();
            case "PERIMETER" -> new PerimeterVisitor();
            default -> throw new IllegalArgumentException("Unknown visitor: " + type);
        };
    }
    public static SvgVisitor svgVisitor() { return new SvgVisitor(); }
}

// ShapeFactory.java
public class ShapeFactory {
    public static Shape parse(String shapeType, String dimensions) {
        Map<String, Double> dims = parseDimensions(dimensions);
        return switch (shapeType.toLowerCase()) {
            case "circle"    -> new Circle(dims.get("radius"));
            case "rectangle" -> new Rectangle(dims.get("width"), dims.get("height"));
            case "triangle"  -> new Triangle(dims.get("base"), dims.get("height"));
            default -> throw new IllegalArgumentException("Unknown shape: " + shapeType);
        };
    }

    private static Map<String, Double> parseDimensions(String raw) {
        Map<String, Double> map = new HashMap<>();
        for (String pair : raw.split(",")) {
            String[] kv = pair.split("=");
            map.put(kv[0].trim(), Double.parseDouble(kv[1].trim()));
        }
        return map;
    }
}
```

#### Step Definitions: `ShapeVisitorSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.datatable.DataTable;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;

import java.util.ArrayList;
import java.util.List;
import static org.assertj.core.api.Assertions.*;

public class ShapeVisitorSteps {

    private Shape        currentShape;
    private List<Shape>  shapeList;
    private double       numericResult;
    private String       svgResult;

    @Before
    public void reset() {
        currentShape  = null;
        shapeList     = new ArrayList<>();
        numericResult = 0;
        svgResult     = "";
    }

    @Given("a {word} with dimensions {string}")
    public void aShapeWithDimensions(String shapeType, String dimensions) {
        currentShape = ShapeFactory.parse(shapeType, dimensions);
    }

    @Given("the following shapes:")
    public void theFollowingShapes(DataTable table) {
        table.asMaps().forEach(row ->
            shapeList.add(ShapeFactory.parse(row.get("shape"), row.get("dimensions")))
        );
    }

    @When("I apply the {string} visitor")
    public void iApplyTheVisitor(String visitorType) {
        numericResult = currentShape.accept(VisitorFactory.numericVisitor(visitorType));
    }

    @When("I apply the {string} visitor to all shapes")
    public void iApplyTheVisitorToAllShapes(String visitorType) {
        SvgVisitor svg = VisitorFactory.svgVisitor();
        StringBuilder sb = new StringBuilder();
        shapeList.forEach(s -> sb.append(s.accept(svg)).append("\n"));
        svgResult = sb.toString();
    }

    @Then("the result should be {double}")
    public void theResultShouldBe(double expected) {
        assertThat(numericResult).isCloseTo(expected, within(0.01));
    }

    @Then("the SVG output should contain {string}")
    public void theSvgOutputShouldContain(String expected) {
        assertThat(svgResult).contains(expected);
    }
}
```

---

### 9. Memento Pattern

Captures and restores an object's state without breaking encapsulation. BDD verifies that undo restores prior state and redo re-applies it.

#### Feature: `canvas-memento.feature`

```gherkin
Feature: Canvas Drawing with Undo/Redo
  As a drawing application user
  I want to undo and redo drawing actions
  So that I can freely experiment without fear of losing work

  Scenario: Draw shapes and undo the last action
    Given I have a blank canvas
    When I draw a "circle" at position (10, 20)
    And I draw a "rectangle" at position (30, 40)
    Then the canvas should contain 2 shapes
    When I undo the last action
    Then the canvas should contain 1 shape
    And the canvas should contain a "circle"

  Scenario: Undo all actions to reach the blank state
    Given I have a blank canvas
    When I draw a "circle" at position (10, 20)
    And I draw a "triangle" at position (50, 60)
    And I undo the last action
    And I undo the last action
    Then the canvas should be empty

  Scenario: Undo then redo restores the drawing
    Given I have a blank canvas
    When I draw a "circle" at position (10, 20)
    And I draw a "rectangle" at position (30, 40)
    And I undo the last action
    Then the canvas should contain 1 shape
    When I redo the last undone action
    Then the canvas should contain 2 shapes
    And the canvas should contain a "rectangle"

  Scenario: Cannot undo beyond the initial state
    Given I have a blank canvas
    When I undo the last action
    Then the canvas should be empty
    And an undo warning "Nothing to undo" should be issued

  Scenario: Save and restore a named snapshot
    Given I have a blank canvas
    When I draw a "circle" at position (5, 5)
    And I save the canvas state as "checkpoint-1"
    And I draw a "rectangle" at position (10, 10)
    And I draw a "triangle" at position (20, 20)
    Then the canvas should contain 3 shapes
    When I restore the canvas state "checkpoint-1"
    Then the canvas should contain 1 shape
    And the canvas should contain a "circle"
```

#### Production Code

```java
// DrawingShape.java
public record DrawingShape(String type, int x, int y) {}

// CanvasMemento.java  (Memento)
public class CanvasMemento {
    private final List<DrawingShape> snapshot;
    private final String             label;

    public CanvasMemento(List<DrawingShape> shapes, String label) {
        this.snapshot = List.copyOf(shapes);   // immutable copy
        this.label    = label;
    }

    public List<DrawingShape> getSnapshot() { return snapshot; }
    public String             getLabel()    { return label; }
}

// Canvas.java  (Originator)
public class Canvas {
    private List<DrawingShape> shapes = new ArrayList<>();

    public void draw(String type, int x, int y) {
        shapes.add(new DrawingShape(type, x, y));
    }

    public List<DrawingShape> getShapes() { return Collections.unmodifiableList(shapes); }

    public int shapeCount() { return shapes.size(); }

    public boolean contains(String type) {
        return shapes.stream().anyMatch(s -> s.type().equalsIgnoreCase(type));
    }

    /** Save current state to a memento */
    public CanvasMemento save(String label) {
        return new CanvasMemento(shapes, label);
    }

    /** Restore state from a memento */
    public void restore(CanvasMemento memento) {
        this.shapes = new ArrayList<>(memento.getSnapshot());
    }
}

// CanvasHistory.java  (Caretaker)
public class CanvasHistory {
    private final Canvas              canvas;
    private final Deque<CanvasMemento> undoStack  = new ArrayDeque<>();
    private final Deque<CanvasMemento> redoStack  = new ArrayDeque<>();
    private final Map<String, CanvasMemento> named = new LinkedHashMap<>();
    private String                     lastWarning;

    public CanvasHistory(Canvas canvas) {
        this.canvas = canvas;
        undoStack.push(canvas.save("initial"));  // save blank state
    }

    public void recordState() {
        undoStack.push(canvas.save("auto"));
        redoStack.clear();
    }

    public void undo() {
        if (undoStack.size() <= 1) {       // always keep the initial snapshot
            lastWarning = "Nothing to undo";
            return;
        }
        lastWarning = null;
        CanvasMemento current = undoStack.pop();
        redoStack.push(current);
        canvas.restore(undoStack.peek());
    }

    public void redo() {
        if (redoStack.isEmpty()) {
            lastWarning = "Nothing to redo";
            return;
        }
        lastWarning = null;
        CanvasMemento next = redoStack.pop();
        undoStack.push(next);
        canvas.restore(next);
    }

    public void saveNamed(String label) {
        named.put(label, canvas.save(label));
    }

    public void restoreNamed(String label) {
        CanvasMemento m = named.get(label);
        if (m == null) throw new IllegalArgumentException("No snapshot named: " + label);
        canvas.restore(m);
    }

    public String getLastWarning() { return lastWarning; }
}
```

#### Step Definitions: `CanvasMementoSteps.java`

```java
package com.example.steps;

import com.example.*;
import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import static org.assertj.core.api.Assertions.*;

public class CanvasMementoSteps {

    private Canvas        canvas;
    private CanvasHistory history;

    @Before
    public void setUp() {
        canvas  = new Canvas();
        history = new CanvasHistory(canvas);
    }

    @Given("I have a blank canvas")
    public void iHaveABlankCanvas() {
        assertThat(canvas.shapeCount()).isZero();
    }

    @When("I draw a {string} at position \\({int}, {int}\\)")
    public void iDrawAShapeAtPosition(String type, int x, int y) {
        canvas.draw(type, x, y);
        history.recordState();
    }

    @When("I undo the last action")
    public void iUndoTheLastAction() {
        history.undo();
    }

    @When("I redo the last undone action")
    public void iRedoTheLastUndoneAction() {
        history.redo();
    }

    @When("I save the canvas state as {string}")
    public void iSaveTheCanvasStateAs(String label) {
        history.saveNamed(label);
    }

    @When("I restore the canvas state {string}")
    public void iRestoreTheCanvasState(String label) {
        history.restoreNamed(label);
    }

    @Then("the canvas should contain {int} shape(s)")
    public void theCanvasShouldContainShapes(int expected) {
        assertThat(canvas.shapeCount()).isEqualTo(expected);
    }

    @Then("the canvas should be empty")
    public void theCanvasShouldBeEmpty() {
        assertThat(canvas.shapeCount()).isZero();
    }

    @Then("the canvas should contain a {string}")
    public void theCanvasShouldContainA(String type) {
        assertThat(canvas.contains(type)).isTrue();
    }

    @Then("an undo warning {string} should be issued")
    public void anUndoWarningShouldBeIssued(String expectedWarning) {
        assertThat(history.getLastWarning()).isEqualTo(expectedWarning);
    }
}
```

---

### Pattern Summary

| Pattern | Core Idea | BDD Focus |
|---------|-----------|-----------|
| **Strategy** | Swap algorithms at runtime | Correct algorithm selected per context |
| **Observer** | Notify dependents on state change | Right observers notified the right number of times |
| **Command** | Encapsulate requests as objects | Execute, undo, and redo behave correctly |
| **State** | Behaviour changes with state | Legal transitions succeed, illegal ones throw |
| **Template Method** | Fixed skeleton, pluggable steps | Pipeline runs in order; variant steps differ |
| **Chain of Responsibility** | Pass request along a handler chain | Correct handler picks it up; unknown requests fall through |
| **Mediator** | Central hub decouples communicators | Messages routed correctly; no direct coupling |
| **Visitor** | Add operations without changing element classes | Each visitor produces the correct result per shape type |
| **Memento** | Capture and restore object state | Undo/redo and named snapshots restore the exact prior state |

---

## BDD vs TDD vs ATDD

| Aspect | TDD | BDD | ATDD |
|--------|-----|-----|------|
| **Focus** | Implementation correctness | System behavior | Acceptance criteria |
| **Audience** | Developers | Dev + QA + Business | Dev + QA + Business |
| **Language** | Programming language | Gherkin / plain English | Various |
| **Test level** | Unit tests | All levels | Acceptance tests |
| **Drive by** | Unit test failures | Failing scenarios | Acceptance test failures |
| **Tools** | JUnit, Jest, pytest | Cucumber, Behave, SpecFlow | FitNesse, Robot Framework |
| **Documentation** | Code comments | Feature files | Test tables |

### Comparison by Example

**TDD (JUnit)**
```java
@Test
void shouldCalculateDiscountedPrice() {
    // Focuses on the method logic
    PriceCalculator calculator = new PriceCalculator();
    double result = calculator.applyDiscount(100.0, 10);
    assertEquals(90.0, result);
}
```

**BDD (Cucumber / Gherkin)**
```gherkin
Scenario: Apply 10% discount to an order
  Given an order with total price 100.00
  When a 10% discount is applied
  Then the final price should be 90.00
```

**ATDD (Robot Framework)**
```robot
*** Test Cases ***
Apply Discount To Order
    Given An Order With Total Price    100.00
    When A Discount Of 10 Percent Is Applied
    Then The Final Price Should Be    90.00
```

---

## Scenario Patterns

### 1. Happy Path Pattern

Tests the expected, successful flow:

```gherkin
Scenario: Successful password reset
  Given a user with email "user@example.com" exists
  When the user requests a password reset for "user@example.com"
  Then a reset link should be sent to "user@example.com"
  And the link should expire in 24 hours
```

### 2. Negative Path Pattern

Tests failure conditions:

```gherkin
Scenario: Password reset for unknown email
  Given no user exists with email "ghost@example.com"
  When the user requests a password reset for "ghost@example.com"
  Then no email should be sent
  And the system should return a generic message "If the email exists, a reset link was sent"
```

### 3. Boundary Value Pattern

Tests edge cases at limits:

```gherkin
Scenario Outline: Username length validation
  When I register with username "<username>"
  Then I should see "<result>"

  Examples:
    | username    | result                            |
    | ab          | Username must be at least 3 chars |
    | abc         | Registration successful           |
    | abcdefghijk | Registration successful           |
    | abcdefghijkl| Username cannot exceed 11 chars   |
```

### 4. State Transition Pattern

Tests transitions between states:

```gherkin
Scenario: Order lifecycle
  Given an order is in "PENDING" state
  When the payment is confirmed
  Then the order should move to "PROCESSING" state
  When the order is shipped
  Then the order should move to "SHIPPED" state
  When the order is delivered
  Then the order should move to "DELIVERED" state
```

### 5. Context Building Pattern

Uses Background for shared setup:

```gherkin
Background:
  Given I am logged in as an admin
  And the system has 10 active users

Scenario: Admin views user list
  When I navigate to "/admin/users"
  Then I should see 10 users listed

Scenario: Admin deactivates a user
  When I deactivate user "bob@example.com"
  Then the active user count should be 9
```

---

## Page Object Model with BDD

Combines BDD scenarios with the Page Object Model (POM) pattern for UI testing:

### Feature: `checkout.feature`

```gherkin
Feature: E-commerce Checkout
  As a shopper
  I want to complete the checkout process
  So that I can receive my purchased items

  Scenario: Complete checkout with valid payment
    Given I am on the shopping cart page with 2 items
    When I proceed to checkout
    And I fill in shipping address:
      | field      | value           |
      | firstName  | John            |
      | lastName   | Doe             |
      | street     | 123 Main St     |
      | city       | Springfield     |
      | zipCode    | 62701           |
    And I enter payment details with card "4111111111111111"
    And I click "Place Order"
    Then I should see the order confirmation page
    And I should see the order number
```

### Page Objects (Java + Selenium)

```java
// CartPage.java
public class CartPage {
    private final WebDriver driver;

    @FindBy(css = ".proceed-checkout-btn")
    private WebElement proceedButton;

    @FindBy(css = ".cart-item")
    private List<WebElement> cartItems;

    public CartPage(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }

    public int getItemCount() {
        return cartItems.size();
    }

    public CheckoutPage proceedToCheckout() {
        proceedButton.click();
        return new CheckoutPage(driver);
    }
}

// CheckoutPage.java
public class CheckoutPage {
    private final WebDriver driver;

    public CheckoutPage(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);
    }

    public void fillShippingAddress(Map<String, String> address) {
        driver.findElement(By.name("firstName")).sendKeys(address.get("firstName"));
        driver.findElement(By.name("lastName")).sendKeys(address.get("lastName"));
        driver.findElement(By.name("street")).sendKeys(address.get("street"));
        driver.findElement(By.name("city")).sendKeys(address.get("city"));
        driver.findElement(By.name("zipCode")).sendKeys(address.get("zipCode"));
    }

    public void enterCardNumber(String cardNumber) {
        driver.findElement(By.name("cardNumber")).sendKeys(cardNumber);
    }

    public OrderConfirmationPage placeOrder() {
        driver.findElement(By.cssSelector("button[type='submit']")).click();
        return new OrderConfirmationPage(driver);
    }
}
```

### Step Definitions using POM

```java
public class CheckoutSteps {

    private WebDriver driver;
    private CartPage cartPage;
    private CheckoutPage checkoutPage;
    private OrderConfirmationPage confirmationPage;

    @Before
    public void setUp() {
        driver = new ChromeDriver();
        driver.get("http://localhost:3000");
    }

    @After
    public void tearDown() {
        if (driver != null) driver.quit();
    }

    @Given("I am on the shopping cart page with {int} items")
    public void iAmOnTheShoppingCartPageWithItems(int itemCount) {
        cartPage = new CartPage(driver);
        assertThat(cartPage.getItemCount()).isEqualTo(itemCount);
    }

    @When("I proceed to checkout")
    public void iProceedToCheckout() {
        checkoutPage = cartPage.proceedToCheckout();
    }

    @When("I fill in shipping address:")
    public void iFillInShippingAddress(DataTable dataTable) {
        Map<String, String> address = dataTable.asMap(String.class, String.class);
        checkoutPage.fillShippingAddress(address);
    }

    @When("I enter payment details with card {string}")
    public void iEnterPaymentDetailsWithCard(String cardNumber) {
        checkoutPage.enterCardNumber(cardNumber);
    }

    @When("I click {string}")
    public void iClick(String buttonText) {
        confirmationPage = checkoutPage.placeOrder();
    }

    @Then("I should see the order confirmation page")
    public void iShouldSeeTheOrderConfirmationPage() {
        assertThat(confirmationPage.isDisplayed()).isTrue();
    }

    @Then("I should see the order number")
    public void iShouldSeeTheOrderNumber() {
        assertThat(confirmationPage.getOrderNumber()).isNotBlank();
    }
}
```

---

## BDD Anti-Patterns

### ❌ 1. Imperative Style (Too Technical)

```gherkin
# BAD - describes HOW, not WHAT
Scenario: Login
  Given I open the browser
  And I navigate to "http://app.com/login"
  And I find the element with id "email-input"
  And I type "user@example.com" into the element
  And I find the element with id "password-input"
  And I type "password123" into the element
  And I click the element with id "submit-btn"
  Then the URL should be "http://app.com/dashboard"
```

```gherkin
# GOOD - describes WHAT the user does
Scenario: Login
  Given I am on the login page
  When I log in as "user@example.com" with password "password123"
  Then I should be on the dashboard
```

### ❌ 2. Testing Implementation Details

```gherkin
# BAD - depends on internal implementation
Scenario: Save a user
  When the UserService.save() method is called with user data
  Then the SQL INSERT statement should be executed in the users table
```

```gherkin
# GOOD - tests behavior from user's perspective
Scenario: Register a new user
  When I register with email "user@example.com"
  Then the user account should be created
  And a welcome email should be sent
```

### ❌ 3. Multiple Actions in One Step

```gherkin
# BAD - too many actions in a single step
When I log in, add a product to cart, apply a coupon, and checkout
```

```gherkin
# GOOD - each step does one thing
When I log in as "user@example.com"
And I add "Laptop" to my cart
And I apply coupon "SAVE10"
And I proceed to checkout
```

### ❌ 4. Vague Assertions

```gherkin
# BAD - "works correctly" is not measurable
Then the system should work correctly
Then the page should look good
```

```gherkin
# GOOD - specific, measurable outcomes
Then the order total should be 89.99
Then I should see the message "Order placed successfully"
And the order ID should start with "ORD-"
```

### ❌ 5. Overly Long Scenarios

```gherkin
# BAD - 20+ steps in a single scenario makes it brittle
Scenario: Complete user journey
  Given I open the app
  When I register as a new user
  And I verify my email
  And I set up my profile
  And I add payment method
  And I browse products
  And I add to cart
  And I checkout
  # ... 15 more steps
```

```gherkin
# GOOD - break into focused scenarios
Scenario: User registration
  ...

Scenario: User adds product to cart
  Given I am a registered user
  ...

Scenario: User completes checkout
  Given I have items in my cart
  ...
```

---

## Best Practices

### 1. **Write Scenarios from the User's Perspective**
Describe what the user wants to achieve, not how the system does it.

### 2. **Keep Scenarios Short and Focused**
Each scenario should test one specific behavior. Aim for 3–7 steps per scenario.

### 3. **Use Declarative Language**
Focus on intent (what), not mechanics (how).

### 4. **Maintain a Ubiquitous Language**
Use the same domain vocabulary across feature files, step definitions, and source code.

### 5. **Reuse Step Definitions**
Write generic, reusable steps. Avoid duplicating step logic.

```java
// Reusable step
@When("I navigate to {string}")
public void iNavigateTo(String path) {
    driver.get(baseUrl + path);
}
```

### 6. **Use Tags Strategically**
Organize and filter tests with tags:

```gherkin
@smoke       # Fast, critical tests
@regression  # Full test suite
@wip         # Work in progress (excluded from CI)
@slow        # Long-running tests
@api         # API-level tests
@ui          # UI-level tests
```

Run specific tags:
```bash
# Cucumber CLI
mvn test -Dcucumber.filter.tags="@smoke and not @wip"

# Behave
behave --tags=smoke --tags=~wip
```

### 7. **Use Background for Shared Context**
Use `Background` instead of repeating Given steps in every scenario.

### 8. **Avoid Hard-Coded Test Data**
Prefer Scenario Outlines with Examples tables for parameterized tests.

### 9. **Keep Feature Files in Version Control**
Feature files are living documentation — they should be committed alongside source code.

### 10. **Generate Reports**
Always generate human-readable HTML/JSON reports:

```java
@ConfigurationParameter(
    key = "cucumber.plugin",
    value = "html:target/cucumber-reports/index.html, json:target/cucumber-reports/report.json"
)
```

---

## Tools & Frameworks

### By Language

| Language | Framework | Notes |
|----------|-----------|-------|
| Java | **Cucumber-JVM** | Most popular for Java BDD |
| Java | **JBehave** | Alternative to Cucumber |
| JavaScript | **Cucumber.js** | Official JS implementation |
| JavaScript | **Jest-Cucumber** | Integrates with Jest |
| Python | **Behave** | Most popular for Python BDD |
| Python | **pytest-bdd** | BDD plugin for pytest |
| Ruby | **RSpec** | Built-in BDD support |
| .NET | **SpecFlow** | Leading .NET BDD framework |
| .NET | **xBehave.net** | Fluent BDD for .NET |

### Supporting Tools

| Tool | Purpose |
|------|---------|
| **Allure** | Rich HTML test reports |
| **Serenity BDD** | BDD + reporting framework for Java |
| **Selenium** | Browser automation for UI steps |
| **Playwright** | Modern cross-browser automation |
| **WireMock** | HTTP mocking for step definitions |
| **TestContainers** | Docker-based integration test setup |
| **Gherkin Lint** | Linting for `.feature` files |

### CI/CD Integration

```yaml
# GitHub Actions example
name: BDD Tests

on: [push, pull_request]

jobs:
  bdd-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
      - name: Run BDD Tests
        run: mvn test -Dcucumber.filter.tags="not @wip"
      - name: Publish Cucumber Report
        uses: deblockt/cucumber-report-annotations-action@v1
        with:
          access-token: ${{ secrets.GITHUB_TOKEN }}
          path: target/cucumber-reports/report.json
```

---

## Quick Reference

### Gherkin Keywords Cheat Sheet

```gherkin
Feature: <title>           # Defines the feature
  As a <role>
  I want <goal>
  So that <benefit>

  Background:              # Runs before every scenario
    Given <precondition>

  @tag
  Scenario: <title>        # Single test case
    Given <context>
    When <action>
    Then <outcome>
    And <additional>
    But <exception>

  Scenario Outline: <title> # Parameterized scenarios
    Given <context with "<param>">
    When <action>
    Then <outcome with "<expected>">

    Examples:
      | param | expected |
      | val1  | result1  |
      | val2  | result2  |
```

### Cucumber Annotations (Java)

```java
@Given("^pattern$")             // Matches Given step
@When("^pattern$")              // Matches When step
@Then("^pattern$")              // Matches Then step
@And("^pattern$")               // Matches And step
@Before                         // Runs before each scenario
@After                          // Runs after each scenario
@BeforeAll                      // Runs once before all scenarios
@AfterAll                       // Runs once after all scenarios
@BeforeStep                     // Runs before each step
@AfterStep                      // Runs after each step
```

### Parameter Types (Cucumber)

```java
{string}    → "quoted text"     → String
{int}       → 42                → int / Integer
{float}     → 3.14              → float / Float
{double}    → 3.14159           → double / Double
{word}      → singleWord        → String
{bigdecimal}→ 10.50             → BigDecimal
{}          → anything          → String (greedy)
```

---

*BDD bridges the communication gap between business and engineering by making executable specifications the shared source of truth.*

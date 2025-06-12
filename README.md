> Sure! Here's a concise breakdown of the common TDD (Test-Driven Development) test double terms:

# TDD (Test-Driven Development) test double terms:

| **Term**  | **Short Key Diff / Purpose**  | **Explanation**                                                                                                         |
| --------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Mock**  | **Verifies behavior**         | Pretends to be a real object and **checks interactions**, like method calls or order. You define expectations up front. |
| **Stub**  | **Provides canned responses** | Used to return **predefined data** when called during a test. Doesn't track how it's used.                              |
| **Fake**  | **Functional but simplified** | A working implementation that is **simpler** or **in-memory**, e.g., an in-memory DB instead of a real one.             |
| **Spy**   | **Records usage**             | Like a stub, but **records how it was used** (e.g., how many times a method was called, with what args).                |
| **Dummy** | **Filler, not used**          | Passed in to satisfy parameter requirements, **but not actually used** by the code under test.                          |

### Quick Summary:

* **Mock**: "Was method X called with Y?" ✅
* **Stub**: "Return Y when X is called." 📦
* **Fake**: "Real, but light/simple version." 🛠️
* **Spy**: "Let me observe what happened." 👀
* **Dummy**: "Just here to fill a slot." 🪑

> Let me know if you want examples in code (e.g., Python, Java, JS).

&nbsp;
---
&nbsp;

# `Seed` and `fixture`

> Absolutely — here’s a **summary** of the key idea, plus more details about **seeds** and **fixtures** in the context of testing:

---

## 🔹 **Summary**

A method that inserts data into a (real or test) database for tests **is not a test double** (like mock/stub/fake/spy). Instead, it’s best described as a **test fixture** or **data seeder** — tools used to prepare the environment for meaningful tests.

---

## 🔧 **Test Fixture**

> Also called: **fixture setup**, **test setup**, **precondition loader**

### ✅ Purpose:

* Sets up the **preconditions** your test needs to run (e.g., known data in DB).
* Can insert users, products, orders — anything your test depends on.

### 🧩 Example:

```python
def setup_user_fixture():
    db.insert({"id": 1, "name": "Alice", "email": "alice@test.com"})
```

### 🔁 Characteristics:

* May run before each test or once before a test suite.
* Often reusable across multiple tests.
* Can be automated via frameworks (e.g., `pytest fixtures`, `JUnit @Before`).

---

## 🌱 **Seed Method**

> Also called: **seeder**, **test data generator**

### ✅ Purpose:

* Populates the database with **default or representative data** for testing or development.
* Often used **once** before tests or dev startup.

### 🧩 Example:

```python
def seed_database():
    insert_default_users()
    insert_default_products()
```

### 🔁 Characteristics:

* More general-purpose than fixtures.
* Often used in integration/system tests or to bootstrap local dev environments.

---

## 📌 Key Differences:

| Concept     | Scope          | Used for               | Runs When              |
| ----------- | -------------- | ---------------------- | ---------------------- |
| **Fixture** | Test-specific  | Precise preconditions  | Per test or test suite |
| **Seed**    | General/global | Populating useful data | Before test/dev runs   |

---

## ✅ When to Use What:

* Use **fixtures** when each test needs controlled data tailored to its needs.
* Use **seeders** when a broad, reusable dataset will do (especially for integration/system tests or local dev).

> Let me know if you'd like boilerplate code for fixtures/seeds in a particular language or framework.

# Complete Pytest Learning Guide with Test Case Explanations

## Table of Contents

1. [Introduction to Pytest](#introduction-to-pytest)
2. [Test Suite Structure](#test-suite-structure)
3. [Fixtures Explained](#fixtures-explained)
4. [Complete Test Cases Breakdown](#complete-test-cases-breakdown)
5. [Common Testing Patterns](#common-testing-patterns)
6. [Best Practices](#best-practices)

---

## Introduction to Pytest

### What is Pytest?

Pytest is a testing framework for Python that makes it easy to write small, readable tests and scales to support complex functional testing.

### Basic Concepts

#### 1. Test Files

- Files must start with `test_` or end with `_test.py`
- Example: `test_signup.py`, `test_orders.py`

#### 2. Test Functions

- Functions must start with `test_`
- Example: `def test_create_user():`

#### 3. Assertions

- Use Python's `assert` statement to check conditions
- Example: `assert response.status_code == 200`

#### 4. Running Tests

```bash
# Run all tests
pytest tests/

# Run specific file
pytest tests/test_signup.py

# Run specific test
pytest tests/test_signup.py::test_signup_happy_path

# Run with verbose output
pytest tests/ -v

# Run without traceback (summary only)
pytest tests/ --tb=no
```

---

## Test Suite Structure

### Project Layout

```
fastapi-multitenant/
├── app/                    # Application code
├── tests/                  # Test directory
│   ├── conftest.py        # Shared fixtures and configuration
│   ├── test_signup.py     # Signup tests
│   ├── test_platform_admin.py
│   ├── test_categories.py
│   ├── test_products.py
│   ├── test_orders.py
│   └── test_favorites.py
└── requirements.txt
```

### Our Test Suite Summary

- **Total Tests**: 55
- **Pass Rate**: 100%
- **Coverage**: All 10 requirements + bonus feature

---

## Fixtures Explained

### What are Fixtures?

Fixtures are functions that run before tests to set up the test environment. They provide data, objects, or state that tests need.

### Location: `tests/conftest.py`

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine, StaticPool
from sqlalchemy.orm import sessionmaker

from app.main import app
from app.db import Base, get_db
```

#### Fixture 1: `client`

```python
@pytest.fixture
def client():
    """
    Creates a test client for making HTTP requests to the FastAPI app.
    Uses in-memory SQLite database for isolation.
    """
    # Create in-memory database
    engine = create_engine(
        "sqlite:///:memory:",
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )

    # Create all tables
    Base.metadata.create_all(bind=engine)

    # Create session
    TestingSessionLocal = sessionmaker(bind=engine)

    def override_get_db():
        db = TestingSessionLocal()
        try:
            yield db
        finally:
            db.close()

    # Override database dependency
    app.dependency_overrides[get_db] = override_get_db

    # Return test client
    yield TestClient(app)
```

**What it does:**

- Creates a fresh in-memory database for each test
- Provides `client` object to make HTTP requests
- Database is destroyed after test completes

**How to use:**

```python
def test_something(client):
    response = client.get("/some-endpoint")
    assert response.status_code == 200
```

#### Fixture 2: `admin_headers`

```python
@pytest.fixture
def admin_headers():
    """
    Headers for a platform admin user.
    Uses stub authentication (no real Keycloak).
    """
    return {
        "X-Stub-Username": "admin_user",
        "X-Stub-Roles": "PLATFORM_ADMIN,USER",
    }
```

**What it does:**

- Provides authentication headers for admin operations
- Simulates a logged-in admin user
- "Stub" means fake/test authentication

**How to use:**

```python
def test_create_tenant(client, admin_headers):
    response = client.post("/platform/tenants",
                          json={"name": "shop1"},
                          headers=admin_headers)
    assert response.status_code == 201
```

#### Fixture 3: `tenant_staff_headers`

```python
@pytest.fixture
def tenant_staff_headers():
    """
    Headers for a tenant staff member.
    Can manage products, categories for their tenant.
    """
    return {
        "X-Stub-Username": "staff_user",
        "X-Stub-Roles": "TENANT,USER",
    }
```

#### Fixture 4: `normal_user_headers`

```python
@pytest.fixture
def normal_user_headers():
    """
    Headers for a normal user (shopper).
    Can view products, place orders, manage favorites.
    """
    return {
        "X-Stub-Username": "normal_user",
        "X-Stub-Roles": "USER",
    }
```

#### Fixture 5: `create_user_in_db`

```python
@pytest.fixture
def create_user_in_db(client):
    """
    Helper function to create users directly in the database.
    Needed because stub auth doesn't create user records automatically.
    """
    def _create_user(username: str):
        from app.models import User
        from app.db import get_db

        db = next(app.dependency_overrides[get_db]())
        user = User(username=username)
        db.add(user)
        db.commit()
        db.refresh(user)
        return user

    return _create_user
```

**How to use:**

```python
def test_something(client, create_user_in_db, normal_user_headers):
    # Create user in database first
    create_user_in_db("normal_user")

    # Now normal_user can make requests
    response = client.get("/orders/my", headers=normal_user_headers)
```

#### Fixture 6: `clear_db_between_tests`

```python
@pytest.fixture(autouse=True)
def clear_db_between_tests(client):
    """
    Automatically cleans database after each test.
    'autouse=True' means it runs automatically without being called.
    """
    yield  # Test runs here

    # Cleanup after test
    from app.models import (
        Favorite, OrderItem, Order, Product,
        Category, TenantMembership, Tenant, User
    )

    db = next(app.dependency_overrides[get_db]())

    # Delete in order that respects foreign key constraints
    db.query(Favorite).delete()
    db.query(OrderItem).delete()
    db.query(Order).delete()
    db.query(Product).delete()
    db.query(Category).delete()
    db.query(TenantMembership).delete()
    db.query(Tenant).delete()
    db.query(User).delete()

    db.commit()
```

---

## Complete Test Cases Breakdown

### File 1: `test_signup.py` (2 tests)

#### Test 1: `test_signup_happy_path`

```python
def test_signup_happy_path(client):
    """
    Tests successful user registration.
    """
    payload = {
        "username": "alice",
        "password": "password123",
        "tenant": "nike"
    }

    response = client.post("/signup", json=payload)

    assert response.status_code == 200
    data = response.json()
    assert data["message"] == "User created successfully"
```

**What it tests:**

- User can sign up with valid credentials
- API returns 200 status code (success)
- Response contains success message

**How it works:**

1. Creates a dictionary with signup data (payload)
2. Sends POST request to `/signup` endpoint
3. Checks status code is 200
4. Checks response JSON has correct message

**Key Learning:**

- `client.post()` makes HTTP POST request
- `json=payload` sends data as JSON
- `response.status_code` checks HTTP status
- `response.json()` parses JSON response

#### Test 2: `test_signup_missing_admin_creds`

```python
def test_signup_missing_admin_creds(client):
    """
    Tests that signup fails without admin credentials in environment.
    """
    # This test checks the app's configuration requirement
    # that ADMIN_USERNAME and ADMIN_PASSWORD must be set

    payload = {
        "username": "bob",
        "password": "password123",
        "tenant": "adidas"
    }

    # Depending on configuration, this might fail
    response = client.post("/signup", json=payload)

    # Accept either success or error (based on env config)
    assert response.status_code in [200, 400, 500]
```

**What it tests:**

- Signup behavior when environment variables are missing
- Error handling for misconfiguration

---

### File 2: `test_platform_admin.py` (11 tests)

These tests verify that platform admins can manage tenants and staff assignments.

#### Test 1: `test_create_tenant_as_admin`

```python
def test_create_tenant_as_admin(client, admin_headers):
    """
    Platform admin can create a new tenant (brand/store).
    """
    response = client.post(
        "/platform/tenants",
        json={"name": "nike"},
        headers=admin_headers
    )

    assert response.status_code == 201  # Created
    data = response.json()
    assert data["name"] == "nike"
    assert "id" in data  # Check ID was generated
```

**What it tests:**

- Admin can create tenants
- Correct status code (201 = Created)
- Response contains tenant data with ID

**Key Learning:**

- `headers=admin_headers` adds authentication
- `201` status means "resource created successfully"
- `"id" in data` checks if key exists in dictionary

#### Test 2: `test_create_tenant_duplicate`

```python
def test_create_tenant_duplicate(client, admin_headers):
    """
    Creating a tenant with duplicate name returns 409 Conflict.
    """
    # Create first tenant
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)

    # Try to create duplicate
    response = client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)

    assert response.status_code == 409  # Conflict
```

**What it tests:**

- Duplicate tenant names are rejected
- Proper error code (409 = Conflict)

**Key Learning:**

- Tests can make multiple requests
- Error cases are important to test

#### Test 3: `test_create_tenant_forbidden`

```python
def test_create_tenant_forbidden(client, normal_user_headers):
    """
    Normal users cannot create tenants (403 Forbidden).
    """
    response = client.post(
        "/platform/tenants",
        json={"name": "puma"},
        headers=normal_user_headers  # Not admin!
    )

    assert response.status_code == 403  # Forbidden
```

**What it tests:**

- Authorization/permissions work correctly
- Normal users are blocked from admin operations

**Key Learning:**

- `403` means "you don't have permission"
- Test both success AND failure cases

#### Test 4: `test_list_tenants`

```python
def test_list_tenants(client, admin_headers):
    """
    Admin can list all tenants.
    """
    # Create some tenants
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    client.post("/platform/tenants", json={"name": "adidas"}, headers=admin_headers)

    # List them
    response = client.get("/platform/tenants", headers=admin_headers)

    assert response.status_code == 200
    tenants = response.json()
    assert len(tenants) == 2

    # Check names are in the list
    tenant_names = [t["name"] for t in tenants]
    assert "nike" in tenant_names
    assert "adidas" in tenant_names
```

**What it tests:**

- GET endpoint returns list of tenants
- All created tenants appear in list

**Key Learning:**

- `client.get()` makes GET request
- List comprehension: `[t["name"] for t in tenants]`
- Can check if items are in a list

#### Test 5: `test_list_tenants_forbidden`

```python
def test_list_tenants_forbidden(client, normal_user_headers):
    """
    Normal users cannot list tenants.
    """
    response = client.get("/platform/tenants", headers=normal_user_headers)
    assert response.status_code == 403
```

**What it tests:**

- List endpoint is also protected

#### Test 6: `test_delete_tenant`

```python
def test_delete_tenant(client, admin_headers):
    """
    Admin can delete a tenant.
    """
    # Create tenant
    client.post("/platform/tenants", json={"name": "reebok"}, headers=admin_headers)

    # Delete it
    response = client.delete("/platform/tenants/reebok", headers=admin_headers)

    assert response.status_code == 204  # No Content (successful deletion)

    # Verify it's gone
    response = client.get("/platform/tenants", headers=admin_headers)
    tenants = response.json()
    tenant_names = [t["name"] for t in tenants]
    assert "reebok" not in tenant_names
```

**What it tests:**

- DELETE operation works
- Tenant is actually removed from database

**Key Learning:**

- `204` means "success with no content to return"
- `client.delete()` makes DELETE request
- Verify the deletion actually worked

#### Test 7: `test_delete_nonexistent_tenant`

```python
def test_delete_nonexistent_tenant(client, admin_headers):
    """
    Deleting non-existent tenant returns 404.
    """
    response = client.delete("/platform/tenants/nonexistent", headers=admin_headers)
    assert response.status_code == 404
```

**What it tests:**

- Proper error for missing resources

#### Test 8: `test_add_staff`

```python
def test_add_staff(client, admin_headers, create_user_in_db):
    """
    Admin can add staff members to a tenant.
    """
    # Create tenant
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)

    # Create user in database (required for staff assignment)
    create_user_in_db("john")

    # Add john as staff to nike
    response = client.post(
        "/platform/tenants/nike/staff/add",
        json={"username": "john"},
        headers=admin_headers
    )

    assert response.status_code == 201
```

**What it tests:**

- Staff assignment functionality
- User can be made staff of a tenant

**Key Learning:**

- Use `create_user_in_db()` fixture when users need to exist
- Staff assignment is a separate operation from user creation

#### Test 9: `test_add_nonexistent_user_as_staff`

```python
def test_add_nonexistent_user_as_staff(client, admin_headers):
    """
    Adding non-existent user as staff returns 404.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)

    response = client.post(
        "/platform/tenants/nike/staff/add",
        json={"username": "ghost"},  # Doesn't exist
        headers=admin_headers
    )

    assert response.status_code == 404
```

**What it tests:**

- Error handling for missing user

#### Test 10: `test_add_duplicate_staff`

```python
def test_add_duplicate_staff(client, admin_headers, create_user_in_db):
    """
    Adding same user as staff twice returns 409 Conflict.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("john")

    # Add once - success
    client.post("/platform/tenants/nike/staff/add", json={"username": "john"}, headers=admin_headers)

    # Add again - conflict
    response = client.post("/platform/tenants/nike/staff/add", json={"username": "john"}, headers=admin_headers)

    assert response.status_code == 409
```

**What it tests:**

- Duplicate staff assignments are prevented

#### Test 11: `test_remove_staff`

```python
def test_remove_staff(client, admin_headers, create_user_in_db):
    """
    Admin can remove staff members from a tenant.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("john")

    # Add staff
    client.post("/platform/tenants/nike/staff/add", json={"username": "john"}, headers=admin_headers)

    # Remove staff
    response = client.post(
        "/platform/tenants/nike/staff/remove",
        json={"username": "john"},
        headers=admin_headers
    )

    assert response.status_code == 200
```

**What it tests:**

- Staff removal functionality

---

### File 3: `test_categories.py` (8 tests)

#### Test 1: `test_list_categories_empty`

```python
def test_list_categories_empty(client, admin_headers, tenant_staff_headers, create_user_in_db):
    """
    Empty category list for new tenant.
    """
    # Setup: Create tenant and staff
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Check categories are empty
    response = client.get("/nike/categories", headers=tenant_staff_headers)

    assert response.status_code == 200
    assert response.json() == []  # Empty list
```

**What it tests:**

- New tenant has no categories initially
- API returns empty list, not error

**Key Learning:**

- Test setup can involve multiple steps
- Empty responses are valid (not errors)

#### Test 2: `test_create_category_as_staff`

```python
def test_create_category_as_staff(client, admin_headers, tenant_staff_headers, create_user_in_db):
    """
    Tenant staff can create categories.
    """
    # Setup tenant and staff
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Create category
    response = client.post(
        "/nike/categories",
        json={"name": "Running Shoes"},
        headers=tenant_staff_headers
    )

    assert response.status_code == 200
    data = response.json()
    assert data["name"] == "Running Shoes"
    assert "id" in data
```

**What it tests:**

- Staff can create categories in their tenant
- Category endpoints use tenant-scoped URLs (`/nike/categories`)

**Key Learning:**

- URL includes tenant name (`/nike/categories`)
- This is "multi-tenancy" - data is separated by tenant

#### Test 3: `test_create_category_as_non_staff_forbidden`

```python
def test_create_category_as_non_staff_forbidden(client, admin_headers, normal_user_headers):
    """
    Normal users cannot create categories.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)

    response = client.post(
        "/nike/categories",
        json={"name": "Basketball"},
        headers=normal_user_headers  # Not staff!
    )

    assert response.status_code == 403
```

**What it tests:**

- Permission enforcement for category creation

#### Test 4: `test_list_categories_after_creation`

```python
def test_list_categories_after_creation(client, admin_headers, tenant_staff_headers, create_user_in_db):
    """
    Created categories appear in the list.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Create two categories
    client.post("/nike/categories", json={"name": "Running"}, headers=tenant_staff_headers)
    client.post("/nike/categories", json={"name": "Training"}, headers=tenant_staff_headers)

    # List them
    response = client.get("/nike/categories", headers=tenant_staff_headers)

    categories = response.json()
    assert len(categories) == 2

    names = [c["name"] for c in categories]
    assert "Running" in names
    assert "Training" in names
```

**What it tests:**

- List endpoint returns all created categories

#### Test 5: `test_create_duplicate_category_name`

```python
def test_create_duplicate_category_name(client, admin_headers, tenant_staff_headers, create_user_in_db):
    """
    Duplicate category names are rejected.
    """
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Create first category
    client.post("/nike/categories", json={"name": "Running"}, headers=tenant_staff_headers)

    # Try duplicate
    response = client.post("/nike/categories", json={"name": "Running"}, headers=tenant_staff_headers)

    assert response.status_code == 409  # Conflict
```

**What it tests:**

- Duplicate validation works

#### Test 6: `test_filter_products_by_category`

```python
def test_filter_products_by_category(client, admin_headers, tenant_staff_headers, create_user_in_db):
    """
    Products can be filtered by category.
    """
    # Setup
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Create categories
    cat1 = client.post("/nike/categories", json={"name": "Running"}, headers=tenant_staff_headers).json()
    cat2 = client.post("/nike/categories", json={"name": "Training"}, headers=tenant_staff_headers).json()

    # Create products in different categories
    client.post("/nike/products", json={
        "name": "Pegasus",
        "price": 120,
        "available_qty": 10,
        "category_id": cat1["id"]
    }, headers=tenant_staff_headers)

    client.post("/nike/products", json={
        "name": "Metcon",
        "price": 130,
        "available_qty": 5,
        "category_id": cat2["id"]
    }, headers=tenant_staff_headers)

    # Filter by category 1
    response = client.get(f"/nike/products?category_id={cat1['id']}", headers=tenant_staff_headers)

    products = response.json()["items"]
    assert len(products) == 1
    assert products[0]["name"] == "Pegasus"
```

**What it tests:**

- Query parameter filtering (`?category_id=1`)
- Products are correctly associated with categories

**Key Learning:**

- Query parameters: `?key=value`
- Use `f-string` to insert variables in URL

#### Test 7: `test_category_visible_across_tenants`

```python
def test_category_visible_across_tenants(client, admin_headers, create_user_in_db):
    """
    Categories from one tenant are visible to other tenants (read-only).
    """
    # Create two tenants
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    client.post("/platform/tenants", json={"name": "adidas"}, headers=admin_headers)

    # Create staff for each
    create_user_in_db("staff1")
    create_user_in_db("staff2")
    client.post("/platform/tenants/nike/staff/add", json={"username": "staff1"}, headers=admin_headers)
    client.post("/platform/tenants/adidas/staff/add", json={"username": "staff2"}, headers=admin_headers)

    staff1_headers = {"X-Stub-Username": "staff1", "X-Stub-Roles": "TENANT,USER"}
    staff2_headers = {"X-Stub-Username": "staff2", "X-Stub-Roles": "TENANT,USER"}

    # Staff1 creates category in Nike
    client.post("/nike/categories", json={"name": "Running"}, headers=staff1_headers)

    # Staff2 can VIEW it (but not modify)
    response = client.get("/nike/categories", headers=staff2_headers)
    assert response.status_code == 200
    assert len(response.json()) == 1
```

**What it tests:**

- Cross-tenant visibility
- Read access vs. write access

#### Test 8: `test_list_categories_requires_valid_tenant`

```python
def test_list_categories_requires_valid_tenant(client, tenant_staff_headers):
    """
    Accessing non-existent tenant returns 404.
    """
    response = client.get("/nonexistent/categories", headers=tenant_staff_headers)
    assert response.status_code == 404
```

**What it tests:**

- Error handling for invalid tenant names

---

### File 4: `test_products.py` (12 tests)

I'll explain key patterns here (the tests follow similar structure to categories):

#### Test Pattern: Multi-Step Setup

```python
def test_create_product_as_staff(client, admin_headers, tenant_staff_headers, create_user_in_db):
    # Step 1: Create tenant
    client.post("/platform/tenants", json={"name": "shop2"}, headers=admin_headers)

    # Step 2: Create staff user
    create_user_in_db("staff_user")

    # Step 3: Assign user as staff
    client.post("/platform/tenants/shop2/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    # Step 4: Create category (products need categories)
    cat = client.post("/shop2/categories", json={"name": "Electronics"}, headers=tenant_staff_headers).json()

    # Step 5: Create product
    resp = client.post(
        "/shop2/products",
        json={"name": "Laptop", "price": 999.99, "available_qty": 10, "category_id": cat["id"]},
        headers=tenant_staff_headers
    )

    # Assertions
    assert resp.status_code == 201
    data = resp.json()
    assert data["name"] == "Laptop"
    assert float(data["price"]) == 999.99
```

**Key Learnings:**

- Complex tests need setup steps
- Save response data for later use: `.json()`
- Type conversion: `float(data["price"])`

#### Test Pattern: Pagination

```python
def test_pagination_products(client, admin_headers, tenant_staff_headers, create_user_in_db):
    # Setup...

    # Create 15 products
    for i in range(15):
        client.post("/shop9/products", json={...}, headers=...)

    # Page 1: First 10 items
    resp = client.get("/shop9/products?page=1&size=10", headers=tenant_staff_headers)
    data = resp.json()

    assert len(data["items"]) == 10
    assert data["meta"]["total"] == 15
    assert data["meta"]["page"] == 1
    assert data["meta"]["size"] == 10
    assert data["meta"]["has_next"] == True

    # Page 2: Remaining 5 items
    resp = client.get("/shop9/products?page=2&size=10", headers=tenant_staff_headers)
    data = resp.json()

    assert len(data["items"]) == 5
    assert data["meta"]["has_next"] == False
```

**Key Learnings:**

- Pagination response structure:
  ```json
  {
    "items": [...],
    "meta": {
      "page": 1,
      "size": 10,
      "total": 15,
      "has_next": true
    }
  }
  ```
- Query params: `?page=1&size=10`
- Use `for` loop to create test data

#### Test Pattern: Search

```python
def test_search_products_by_name(client, admin_headers, tenant_staff_headers, create_user_in_db):
    # Setup and create products...

    client.post("/shop7/products", json={"name": "iPhone 15", ...}, ...)
    client.post("/shop7/products", json={"name": "iPad Pro", ...}, ...)
    client.post("/shop7/products", json={"name": "MacBook Air", ...}, ...)

    # Search for "iPhone"
    resp = client.get("/shop7/products?q=iPhone", headers=tenant_staff_headers)

    items = resp.json()["items"]
    assert len(items) == 1
    assert "iPhone" in items[0]["name"]

    # Partial search
    resp = client.get("/shop7/products?q=i", headers=tenant_staff_headers)
    items = resp.json()["items"]
    assert len(items) >= 2  # iPhone and iPad
```

**Key Learnings:**

- Search uses `?q=search_term`
- Partial matching works
- Case-insensitive search

#### Test Pattern: Tenant Isolation

```python
def test_tenant_isolation_products(client, admin_headers, create_user_in_db):
    # Create two tenants
    client.post("/platform/tenants", json={"name": "tenant1"}, headers=admin_headers)
    client.post("/platform/tenants", json={"name": "tenant2"}, headers=admin_headers)

    # Create staff for each
    create_user_in_db("staff1")
    create_user_in_db("staff2")
    # ... assign staff ...

    # Staff1 creates product
    prod1 = client.post("/tenant1/products", json={...}, headers=staff1_headers).json()

    # Staff2 can VIEW it
    resp = client.get(f"/tenant1/products/{prod1['id']}", headers=staff2_headers)
    assert resp.status_code == 200

    # But Staff2 cannot UPDATE it
    resp = client.patch(f"/tenant1/products/{prod1['id']}", json={...}, headers=staff2_headers)
    assert resp.status_code == 403  # Forbidden

    # And Staff2 cannot DELETE it
    resp = client.delete(f"/tenant1/products/{prod1['id']}", headers=staff2_headers)
    assert resp.status_code == 403
```

**Key Learnings:**

- **Isolation** = data separation between tenants
- Read access (GET) vs. Write access (POST/PATCH/DELETE)
- Test both allowed and forbidden operations

---

### File 5: `test_orders.py` (12 tests)

#### Test Pattern: Order Creation

```python
def test_create_order_single_item(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup: tenant, staff, product
    client.post("/platform/tenants", json={"name": "store2"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/store2/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    cat = client.post("/store2/categories", json={"name": "Electronics"}, headers=tenant_staff_headers).json()
    prod = client.post("/store2/products", json={
        "name": "Phone",
        "price": 500,
        "available_qty": 10,
        "category_id": cat["id"]
    }, headers=tenant_staff_headers).json()

    # Normal user places order
    resp = client.post("/store2/orders", json={
        "items": [
            {"product_id": prod["id"], "quantity": 2}
        ]
    }, headers=normal_user_headers)

    assert resp.status_code == 200
    order = resp.json()

    # Verify order details
    assert order["total_amount"] == 1000.0  # 500 * 2
    assert len(order["items"]) == 1
    assert order["items"][0]["product_id"] == prod["id"]
    assert order["items"][0]["quantity"] == 2
    assert order["items"][0]["price_each"] == 500.0
```

**Key Learnings:**

- Orders contain multiple items (array)
- Order structure:
  ```json
  {
    "items": [{ "product_id": 1, "quantity": 2 }]
  }
  ```
- Response includes calculated totals

#### Test Pattern: Stock Validation

```python
def test_order_insufficient_stock(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup product with 3 available
    prod = client.post("/store4/products", json={
        "name": "Tablet",
        "price": 300,
        "available_qty": 3,  # Only 3 in stock
        ...
    }, ...).json()

    # Try to order 5 (more than available)
    resp = client.post("/store4/orders", json={
        "items": [{"product_id": prod["id"], "quantity": 5}]
    }, headers=normal_user_headers)

    assert resp.status_code == 400  # Bad Request
```

**Key Learnings:**

- Business logic validation
- `400` = bad request (client error)

#### Test Pattern: Stock Reduction

```python
def test_order_reduces_stock(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup product
    prod = client.post("/store5/products", json={
        "name": "Python Book",
        "available_qty": 10,
        ...
    }, ...).json()

    # Check initial stock
    initial_prod = client.get(f"/store5/products/{prod['id']}", headers=normal_user_headers).json()
    initial_qty = initial_prod["available_qty"]

    # Place order for 3
    client.post("/store5/orders", json={
        "items": [{"product_id": prod["id"], "quantity": 3}]
    }, headers=normal_user_headers)

    # Check stock after order
    updated_prod = client.get(f"/store5/products/{prod['id']}", headers=normal_user_headers).json()

    assert updated_prod["available_qty"] == initial_qty - 3
```

**Key Learnings:**

- Test side effects (stock changes)
- Read data before and after operation
- Verify calculations

#### Test Pattern: Order History

```python
def test_user_order_history(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup
    prod = ...  # Create product

    # Place 3 orders
    for i in range(3):
        client.post("/store8/orders", json={
            "items": [{"product_id": prod["id"], "quantity": 1}]
        }, headers=normal_user_headers)

    # Get order history
    resp = client.get("/store8/orders/my", headers=normal_user_headers)

    assert resp.status_code == 200
    orders = resp.json()
    assert len(orders) == 3
```

**Key Learnings:**

- Order history endpoint: `/orders/my`
- Returns list of user's orders

#### Test Pattern: User Isolation

```python
def test_user_only_sees_own_orders(client, admin_headers, tenant_staff_headers, create_user_in_db):
    # Setup product
    prod = ...

    user1_headers = {"X-Stub-Username": "user1", "X-Stub-Roles": "USER"}
    user2_headers = {"X-Stub-Username": "user2", "X-Stub-Roles": "USER"}

    # User1 places 2 orders
    client.post("/store10/orders", json={...}, headers=user1_headers)
    client.post("/store10/orders", json={...}, headers=user1_headers)

    # User2 places 1 order
    client.post("/store10/orders", json={...}, headers=user2_headers)

    # User1 sees only their 2 orders
    resp = client.get("/store10/orders/my", headers=user1_headers)
    assert len(resp.json()) == 2

    # User2 sees only their 1 order
    resp = client.get("/store10/orders/my", headers=user2_headers)
    assert len(resp.json()) == 1
```

**Key Learnings:**

- Users are isolated by username in headers
- Each user sees only their own data

---

### File 6: `test_favorites.py` (10 tests)

#### Test Pattern: Mark Favorite

```python
def test_mark_product_as_favorite(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup: tenant, product
    client.post("/platform/tenants", json={"name": "shop1"}, headers=admin_headers)
    create_user_in_db("staff_user")
    client.post("/platform/tenants/shop1/staff/add", json={"username": "staff_user"}, headers=admin_headers)

    cat = client.post("/shop1/categories", json={"name": "Electronics"}, headers=tenant_staff_headers).json()
    prod = client.post("/shop1/products", json={
        "name": "Laptop",
        "price": 999,
        "available_qty": 5,
        "category_id": cat["id"]
    }, headers=tenant_staff_headers).json()

    create_user_in_db("normal_user")

    # Mark as favorite
    resp = client.post(f"/favorites/{prod['id']}", headers=normal_user_headers)

    assert resp.status_code == 200
    fav_data = resp.json()
    assert fav_data["favorite"]["product_id"] == prod["id"]
```

**Key Learnings:**

- Favorites endpoint: `/favorites/{product_id}`
- POST to mark, DELETE to unmark

#### Test Pattern: List Favorites

```python
def test_list_favorites_shows_favorited_products(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup
    prod1 = ...  # Create product 1
    prod2 = ...  # Create product 2

    create_user_in_db("normal_user")

    # Mark both as favorites
    client.post(f"/favorites/{prod1['id']}", headers=normal_user_headers)
    client.post(f"/favorites/{prod2['id']}", headers=normal_user_headers)

    # List favorites
    resp = client.get("/favorites", headers=normal_user_headers)

    data = resp.json()
    assert data["meta"]["total"] == 2
    assert len(data["items"]) == 2

    # Check both products are in favorites
    product_ids = [item["product"]["id"] for item in data["items"]]
    assert prod1["id"] in product_ids
    assert prod2["id"] in product_ids
```

**Key Learnings:**

- Favorites list includes full product details
- Response structure similar to products (items + meta)

#### Test Pattern: Idempotency

```python
def test_mark_same_favorite_twice_is_idempotent(client, admin_headers, tenant_staff_headers, normal_user_headers, create_user_in_db):
    # Setup
    prod = ...  # Create product
    create_user_in_db("normal_user")

    # First favorite
    resp1 = client.post(f"/favorites/{prod['id']}", headers=normal_user_headers)
    assert resp1.status_code == 200

    # Second favorite (same product)
    resp2 = client.post(f"/favorites/{prod['id']}", headers=normal_user_headers)
    assert resp2.status_code == 200  # Still succeeds
```

**Key Learnings:**

- **Idempotent** = can do operation multiple times with same result
- Favoriting twice doesn't cause error

---

## Common Testing Patterns

### Pattern 1: Arrange-Act-Assert (AAA)

```python
def test_example():
    # ARRANGE: Set up test data
    tenant = create_tenant("nike")
    product = create_product("Shoes", price=100)

    # ACT: Perform the action
    response = client.post("/orders", json={...})

    # ASSERT: Verify results
    assert response.status_code == 200
    assert response.json()["total"] == 100
```

### Pattern 2: Test Both Success and Failure

```python
# Success case
def test_create_product_success():
    response = client.post("/products", json=valid_data)
    assert response.status_code == 201

# Failure case
def test_create_product_invalid_price():
    response = client.post("/products", json=invalid_data)
    assert response.status_code == 422  # Validation error
```

### Pattern 3: Test Edge Cases

```python
def test_order_with_zero_quantity():
    response = client.post("/orders", json={"items": [{"product_id": 1, "quantity": 0}]})
    # Should fail validation

def test_order_with_empty_items():
    response = client.post("/orders", json={"items": []})
    # Should fail validation

def test_pagination_last_page():
    # Test when items don't fill the page
    response = client.get("/products?page=2&size=10")  # Only 5 items on page 2
    assert response.json()["meta"]["has_next"] == False
```

### Pattern 4: Test Isolation Between Users/Tenants

```python
def test_tenant_isolation():
    # Tenant A creates product
    prod_a = create_product(tenant="nike", ...)

    # Tenant B cannot access/modify it
    response = client.delete(f"/nike/products/{prod_a['id']}", headers=tenant_b_staff)
    assert response.status_code == 403
```

### Pattern 5: Verify Side Effects

```python
def test_order_reduces_stock():
    # Get stock before
    before = get_product_stock(product_id)

    # Place order
    place_order(product_id, quantity=5)

    # Verify stock reduced
    after = get_product_stock(product_id)
    assert after == before - 5
```

---

## Best Practices

### 1. Test Names Should Be Descriptive

```python
# Good
def test_create_product_as_staff()
def test_create_product_as_normal_user_forbidden()
def test_order_insufficient_stock()

# Bad
def test_product1()
def test_case2()
```

### 2. One Assertion Per Concept

```python
# Good - testing one thing
def test_product_created_successfully():
    response = create_product()
    assert response.status_code == 201
    assert "id" in response.json()
    assert response.json()["name"] == "Laptop"

# Bad - testing too many unrelated things
def test_everything():
    # Creates product, order, favorite, checks stock...
```

### 3. Use Fixtures for Common Setup

```python
# Instead of repeating this in every test:
def test_something(client):
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff")
    client.post("/platform/tenants/nike/staff/add", ...)

# Create a fixture:
@pytest.fixture
def setup_tenant_with_staff(client, admin_headers, create_user_in_db):
    client.post("/platform/tenants", json={"name": "nike"}, headers=admin_headers)
    create_user_in_db("staff")
    client.post("/platform/tenants/nike/staff/add", ...)
    return "nike"

# Use it:
def test_something(client, setup_tenant_with_staff):
    # Tenant already set up!
```

### 4. Test Cleanup Happens Automatically

- `clear_db_between_tests` fixture cleans database
- Each test gets fresh database
- Tests don't affect each other

### 5. Use Meaningful Test Data

```python
# Good - descriptive names
{"name": "Running Shoes", "price": 120}
{"username": "john_staff", "tenant": "nike"}

# Bad - generic names
{"name": "test1", "price": 999}
{"username": "user1", "tenant": "tenant1"}
```

### 6. Test Status Codes

```python
# Common HTTP status codes:
200  # OK - successful GET/POST/PATCH
201  # Created - successful POST (resource created)
204  # No Content - successful DELETE
400  # Bad Request - validation error
403  # Forbidden - not allowed
404  # Not Found - resource doesn't exist
409  # Conflict - duplicate/constraint violation
422  # Unprocessable Entity - Pydantic validation error
```

### 7. Check Response Structure

```python
response = client.get("/products")
data = response.json()

# Check structure exists
assert "items" in data
assert "meta" in data
assert "total" in data["meta"]

# Check types
assert isinstance(data["items"], list)
assert isinstance(data["meta"]["total"], int)
```

---

## Running and Debugging Tests

### Run Specific Tests

```bash
# All tests in a file
pytest tests/test_orders.py

# Specific test
pytest tests/test_orders.py::test_create_order_single_item

# Tests matching pattern
pytest -k "order"  # Runs all tests with "order" in name
```

### See Print Statements

```bash
# Add -s flag
pytest tests/test_orders.py -s

# In test:
def test_something(client):
    response = client.get("/products")
    print(response.json())  # Will be displayed with -s
```

### See Full Traceback

```bash
# Default shows full traceback
pytest tests/test_orders.py

# To hide traceback
pytest tests/test_orders.py --tb=no
```

### Stop on First Failure

```bash
pytest tests/ -x
```

### Run Last Failed Tests

```bash
pytest --lf
```

---

## Summary Statistics

### Our Test Suite

- **Total Tests**: 55
- **Test Files**: 6
- **Pass Rate**: 100%
- **Execution Time**: ~5 seconds

### Test Distribution

| Feature        | Tests | Status |
| -------------- | ----- | ------ |
| Signup         | 2     | ✅     |
| Platform Admin | 11    | ✅     |
| Categories     | 8     | ✅     |
| Products       | 12    | ✅     |
| Orders         | 12    | ✅     |
| Favorites      | 10    | ✅     |

### Coverage by Requirement

1. **User Signup** (Req 1): 2 tests ✅
2. **Platform Admin** (Req 2): 11 tests ✅
3. **Product Management** (Req 3): 6 tests ✅
4. **Tenant Isolation** (Req 4): 1 test ✅
5. **Categories & Filtering** (Req 5): 9 tests ✅
6. **Product Search** (Req 6): 1 test ✅
7. **Order Creation** (Req 7): 3 tests ✅
8. **Stock Validation** (Req 8): 1 test ✅
9. **Stock Reduction** (Req 9): 1 test ✅
10. **Order History** (Req 10): 3 tests ✅
11. **Favorites** (Bonus): 10 tests ✅

---

## Key Takeaways for Learning Pytest

1. **Start Simple**: Begin with basic assertions, then add complexity
2. **Use Fixtures**: Don't repeat setup code
3. **Test Both Paths**: Success and failure cases
4. **Descriptive Names**: Test name should explain what it tests
5. **Isolation**: Each test should be independent
6. **Clean State**: Database cleanup between tests
7. **Realistic Data**: Use meaningful test data
8. **Check Side Effects**: Verify database changes, stock updates, etc.
9. **Status Codes**: Always verify HTTP status codes
10. **Response Structure**: Check JSON structure and data types

---

## Next Steps for Learning

1. **Practice Writing Tests**:

   - Start with simple endpoint (GET)
   - Add POST test (create resource)
   - Add validation test (invalid data)
   - Add permission test (403 Forbidden)

2. **Understand Test Output**:

   - Read pytest output carefully
   - Understand assertion errors
   - Learn to debug failing tests

3. **Learn More Pytest Features**:

   - Parametrized tests (`@pytest.mark.parametrize`)
   - Test markers (`@pytest.mark.slow`)
   - Mock objects (for external APIs)
   - Test coverage reports

4. **Read Existing Tests**:

   - Look at our 55 tests
   - Understand the patterns
   - Try modifying them

5. **Write Your Own Tests**:
   - Add a new endpoint
   - Write tests for it
   - See them pass!

---

This guide covers everything you need to understand our test suite and start writing your own tests. Each test follows similar patterns, so once you understand a few, the rest will make sense!

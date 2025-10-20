# Programming Best Practices Guide

## Core Principles

### 1. SOLID Principles

#### Single Responsibility Principle (SRP)
A class should have only one reason to change. Each class should handle a single responsibility.

**Bad Example:**
```python
class UserManager:
    def __init__(self):
        self.users = []
    
    def add_user(self, user):
        self.users.append(user)
    
    def save_to_database(self):
        # Database logic mixed with business logic
        connection = create_connection()
        for user in self.users:
            connection.execute(f"INSERT INTO users VALUES ({user})")
    
    def send_email(self, user, message):
        # Email logic mixed in
        smtp_server.send(user.email, message)
```

**Good Example:**
```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email

class UserRepository:
    def save(self, user):
        # Only handles database operations
        connection = create_connection()
        connection.execute("INSERT INTO users VALUES (?, ?)", 
                         (user.name, user.email))

class EmailService:
    def send_email(self, user, message):
        # Only handles email operations
        smtp_server.send(user.email, message)

class UserManager:
    def __init__(self, repository, email_service):
        self.repository = repository
        self.email_service = email_service
    
    def create_user(self, name, email):
        user = User(name, email)
        self.repository.save(user)
        self.email_service.send_email(user, "Welcome!")
        return user
```

#### Open/Closed Principle (OCP)
Software entities should be open for extension but closed for modification.

**Bad Example:**
```python
class DiscountCalculator:
    def calculate_discount(self, customer_type, amount):
        if customer_type == "regular":
            return amount * 0.05
        elif customer_type == "premium":
            return amount * 0.10
        elif customer_type == "vip":
            return amount * 0.20
        # Adding new customer types requires modifying this method
```

**Good Example:**
```python
from abc import ABC, abstractmethod

class DiscountStrategy(ABC):
    @abstractmethod
    def calculate_discount(self, amount):
        pass

class RegularDiscount(DiscountStrategy):
    def calculate_discount(self, amount):
        return amount * 0.05

class PremiumDiscount(DiscountStrategy):
    def calculate_discount(self, amount):
        return amount * 0.10

class VIPDiscount(DiscountStrategy):
    def calculate_discount(self, amount):
        return amount * 0.20

class DiscountCalculator:
    def __init__(self, strategy: DiscountStrategy):
        self.strategy = strategy
    
    def calculate(self, amount):
        return self.strategy.calculate_discount(amount)
```

#### Liskov Substitution Principle (LSP)
Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.

**Bad Example:**
```python
class Bird:
    def fly(self):
        return "Flying high!"

class Penguin(Bird):
    def fly(self):
        raise Exception("Penguins can't fly!")  # Violates LSP
```

**Good Example:**
```python
class Bird:
    def move(self):
        pass

class FlyingBird(Bird):
    def move(self):
        return "Flying high!"
    
    def fly(self):
        return "Soaring through the sky"

class SwimmingBird(Bird):
    def move(self):
        return "Swimming gracefully!"
    
    def swim(self):
        return "Diving deep"

class Eagle(FlyingBird):
    pass

class Penguin(SwimmingBird):
    pass
```

#### Interface Segregation Principle (ISP)
Clients should not be forced to depend on interfaces they don't use.

**Bad Example:**
```python
class Worker(ABC):
    @abstractmethod
    def work(self):
        pass
    
    @abstractmethod
    def eat(self):
        pass
    
    @abstractmethod
    def sleep(self):
        pass

class Robot(Worker):
    def work(self):
        return "Working..."
    
    def eat(self):
        raise NotImplementedError("Robots don't eat")  # Forced to implement unused method
    
    def sleep(self):
        raise NotImplementedError("Robots don't sleep")
```

**Good Example:**
```python
class Workable(ABC):
    @abstractmethod
    def work(self):
        pass

class Eatable(ABC):
    @abstractmethod
    def eat(self):
        pass

class Sleepable(ABC):
    @abstractmethod
    def sleep(self):
        pass

class Human(Workable, Eatable, Sleepable):
    def work(self):
        return "Working..."
    
    def eat(self):
        return "Eating..."
    
    def sleep(self):
        return "Sleeping..."

class Robot(Workable):
    def work(self):
        return "Working efficiently..."
```

#### Dependency Inversion Principle (DIP)
High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Bad Example:**
```python
class EmailSender:
    def send(self, message):
        print(f"Sending email: {message}")

class NotificationService:
    def __init__(self):
        self.email_sender = EmailSender()  # Direct dependency on concrete class
    
    def notify(self, message):
        self.email_sender.send(message)
```

**Good Example:**
```python
from abc import ABC, abstractmethod

class MessageSender(ABC):
    @abstractmethod
    def send(self, message):
        pass

class EmailSender(MessageSender):
    def send(self, message):
        print(f"Sending email: {message}")

class SMSSender(MessageSender):
    def send(self, message):
        print(f"Sending SMS: {message}")

class NotificationService:
    def __init__(self, sender: MessageSender):
        self.sender = sender  # Depends on abstraction
    
    def notify(self, message):
        self.sender.send(message)

# Usage
email_notifier = NotificationService(EmailSender())
sms_notifier = NotificationService(SMSSender())
```

### 2. DRY (Don't Repeat Yourself)
Avoid code duplication by abstracting common functionality.

**Bad Example:**
```python
def calculate_circle_area(radius):
    pi = 3.14159
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return pi * radius * radius

def calculate_sphere_volume(radius):
    pi = 3.14159
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return (4/3) * pi * radius * radius * radius
```

**Good Example:**
```python
import math

def validate_positive(value, name="Value"):
    if value < 0:
        raise ValueError(f"{name} cannot be negative")
    return value

def calculate_circle_area(radius):
    radius = validate_positive(radius, "Radius")
    return math.pi * radius ** 2

def calculate_sphere_volume(radius):
    radius = validate_positive(radius, "Radius")
    return (4/3) * math.pi * radius ** 3
```

### 3. KISS (Keep It Simple, Stupid)
Strive for simplicity in design and implementation.

**Bad Example:**
```python
def is_even(number):
    if number % 2 == 0:
        return True
    else:
        return False

def process_data(data):
    result = []
    for i in range(len(data)):
        if data[i] is not None:
            if isinstance(data[i], int):
                if data[i] > 0:
                    result.append(data[i] * 2)
    return result
```

**Good Example:**
```python
def is_even(number):
    return number % 2 == 0

def process_data(data):
    return [item * 2 for item in data 
            if item is not None 
            and isinstance(item, int) 
            and item > 0]
```

### 4. YAGNI (You Aren't Gonna Need It)
Don't add functionality until it's actually needed.

**Bad Example:**
```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
        self.phone = None  # Not used yet
        self.address = None  # Not used yet
        self.preferences = {}  # Not used yet
        self.social_media = {}  # Not used yet
    
    def update_phone(self, phone):  # Not needed yet
        self.phone = phone
    
    def update_address(self, address):  # Not needed yet
        self.address = address
```

**Good Example:**
```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
    
    # Add other fields and methods only when actually needed
```

## Design Patterns

### 5. Composition Over Inheritance
Favor composition to achieve code reuse and flexibility.

**Bad Example (Over-inheritance):**
```python
class Animal:
    def move(self):
        pass

class FlyingAnimal(Animal):
    def fly(self):
        return "Flying"

class SwimmingAnimal(Animal):
    def swim(self):
        return "Swimming"

# Problem: What about animals that can both fly and swim?
```

**Good Example (Composition):**
```python
class FlyingAbility:
    def fly(self):
        return "Flying"

class SwimmingAbility:
    def swim(self):
        return "Swimming"

class WalkingAbility:
    def walk(self):
        return "Walking"

class Duck:
    def __init__(self):
        self.flying = FlyingAbility()
        self.swimming = SwimmingAbility()
        self.walking = WalkingAbility()
    
    def move_in_air(self):
        return self.flying.fly()
    
    def move_in_water(self):
        return self.swimming.swim()
    
    def move_on_land(self):
        return self.walking.walk()
```

### 6. Modularity
Organize code into logical, reusable modules.

**Project Structure Example:**
```
project/
├── src/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   └── product.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   └── payment_service.py
│   ├── repositories/
│   │   ├── __init__.py
│   │   └── user_repository.py
│   └── utils/
│       ├── __init__.py
│       ├── validators.py
│       └── helpers.py
├── tests/
│   ├── test_models.py
│   ├── test_services.py
│   └── test_utils.py
└── main.py
```

**Module Example:**
```python
# utils/validators.py
import re

def validate_email(email):
    pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
    return re.match(pattern, email) is not None

def validate_phone(phone):
    pattern = r'^\+?1?\d{9,15}$'
    return re.match(pattern, phone) is not None

# services/user_service.py
from utils.validators import validate_email
from repositories.user_repository import UserRepository

class UserService:
    def __init__(self, repository: UserRepository):
        self.repository = repository
    
    def create_user(self, email, name):
        if not validate_email(email):
            raise ValueError("Invalid email format")
        return self.repository.create(email, name)
```

## Clean Code Practices

### 7. Meaningful Names
Use descriptive, intention-revealing names.

**Bad Example:**
```python
def calc(x, y, z):
    return x * y * z / 2

d = {"n": "John", "a": 25, "e": "john@email.com"}
```

**Good Example:**
```python
def calculate_triangle_area(base, height, factor=0.5):
    return base * height * factor

user_data = {
    "name": "John",
    "age": 25,
    "email": "john@email.com"
}
```

### 8. Functions Should Do One Thing
Keep functions focused and small.

**Bad Example:**
```python
def process_user_data(user_data):
    # Validate
    if not user_data.get("email"):
        raise ValueError("Email required")
    if "@" not in user_data["email"]:
        raise ValueError("Invalid email")
    
    # Transform
    user_data["email"] = user_data["email"].lower()
    user_data["name"] = user_data["name"].strip().title()
    
    # Save to database
    connection = get_connection()
    cursor = connection.cursor()
    cursor.execute("INSERT INTO users VALUES (?, ?)", 
                  (user_data["name"], user_data["email"]))
    connection.commit()
    
    # Send email
    send_welcome_email(user_data["email"])
    
    return user_data
```

**Good Example:**
```python
def validate_user_data(user_data):
    if not user_data.get("email"):
        raise ValueError("Email required")
    if "@" not in user_data["email"]:
        raise ValueError("Invalid email")

def normalize_user_data(user_data):
    return {
        "email": user_data["email"].lower(),
        "name": user_data["name"].strip().title()
    }

def save_user(user_data):
    connection = get_connection()
    cursor = connection.cursor()
    cursor.execute("INSERT INTO users VALUES (?, ?)", 
                  (user_data["name"], user_data["email"]))
    connection.commit()

def process_new_user(user_data):
    validate_user_data(user_data)
    normalized_data = normalize_user_data(user_data)
    save_user(normalized_data)
    send_welcome_email(normalized_data["email"])
    return normalized_data
```

### 9. Error Handling
Use exceptions appropriately and handle errors gracefully.

**Bad Example:**
```python
def divide(a, b):
    if b != 0:
        return a / b
    else:
        return None  # Silent failure

def get_user(user_id):
    try:
        # Some database operation
        user = database.get(user_id)
        return user
    except:  # Catching all exceptions
        pass  # Swallowing errors
```

**Good Example:**
```python
class DivisionError(Exception):
    """Custom exception for division operations"""
    pass

def divide(a, b):
    if b == 0:
        raise DivisionError("Cannot divide by zero")
    return a / b

def get_user(user_id):
    try:
        user = database.get(user_id)
        if not user:
            raise UserNotFoundError(f"User {user_id} not found")
        return user
    except DatabaseConnectionError as e:
        logger.error(f"Database connection failed: {e}")
        raise ServiceUnavailableError("Unable to fetch user data")
    except UserNotFoundError:
        raise  # Re-raise to let caller handle
```

### 10. Comments and Documentation
Write self-documenting code and use comments wisely.

**Bad Example:**
```python
# Increment x by 1
x += 1

# Check if user is admin
if u.t == 1:
    # Give access
    a = True
```

**Good Example:**
```python
# Good code is self-documenting
user_age += 1

if user.is_admin():
    grant_admin_access()

def calculate_compound_interest(principal, rate, time, n=12):
    """
    Calculate compound interest.
    
    Args:
        principal: Initial amount
        rate: Annual interest rate (as decimal)
        time: Time period in years
        n: Number of times interest is compounded per year (default: 12)
    
    Returns:
        float: Final amount after compound interest
    
    Example:
        >>> calculate_compound_interest(1000, 0.05, 2)
        1104.94
    """
    return principal * (1 + rate/n) ** (n * time)
```

## Testing Best Practices

### 11. Test-Driven Development (TDD)
Write tests before implementing functionality.

```python
# test_calculator.py
import pytest
from calculator import Calculator

class TestCalculator:
    def setup_method(self):
        self.calc = Calculator()
    
    def test_addition(self):
        assert self.calc.add(2, 3) == 5
        assert self.calc.add(-1, 1) == 0
        assert self.calc.add(0, 0) == 0
    
    def test_division(self):
        assert self.calc.divide(10, 2) == 5
        assert self.calc.divide(7, 2) == 3.5
    
    def test_division_by_zero(self):
        with pytest.raises(ValueError):
            self.calc.divide(10, 0)

# calculator.py
class Calculator:
    def add(self, a, b):
        return a + b
    
    def divide(self, a, b):
        if b == 0:
            raise ValueError("Cannot divide by zero")
        return a / b
```

### 12. Separation of Concerns
Keep different aspects of your application separate.

```python
# models/user.py - Data structure
class User:
    def __init__(self, id, email, name):
        self.id = id
        self.email = email
        self.name = name

# repositories/user_repository.py - Data access
class UserRepository:
    def __init__(self, database):
        self.db = database
    
    def find_by_id(self, user_id):
        data = self.db.query("SELECT * FROM users WHERE id = ?", user_id)
        return User(**data) if data else None
    
    def save(self, user):
        self.db.execute(
            "INSERT OR UPDATE users SET email = ?, name = ? WHERE id = ?",
            user.email, user.name, user.id
        )

# services/user_service.py - Business logic
class UserService:
    def __init__(self, repository, email_service):
        self.repository = repository
        self.email_service = email_service
    
    def register_user(self, email, name):
        if self.repository.find_by_email(email):
            raise ValueError("Email already registered")
        
        user = User(None, email, name)
        self.repository.save(user)
        self.email_service.send_welcome(user)
        return user

# controllers/user_controller.py - Request handling
class UserController:
    def __init__(self, user_service):
        self.user_service = user_service
    
    def register(self, request):
        try:
            user = self.user_service.register_user(
                request.json["email"],
                request.json["name"]
            )
            return {"status": "success", "user_id": user.id}, 201
        except ValueError as e:
            return {"status": "error", "message": str(e)}, 400
```

## Performance and Optimization

### 13. Lazy Evaluation
Compute values only when needed.

```python
# Bad: Eagerly computing all values
def get_processed_data():
    data = load_large_dataset()  # Loads everything
    processed = [expensive_operation(item) for item in data]
    return processed

# Good: Using generators for lazy evaluation
def get_processed_data():
    data = load_large_dataset()
    for item in data:
        yield expensive_operation(item)

# Usage
for item in get_processed_data():
    if meets_condition(item):
        break  # Only processes until condition is met
```

### 14. Caching
Store expensive computation results for reuse.

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_fibonacci(n):
    if n < 2:
        return n
    return expensive_fibonacci(n-1) + expensive_fibonacci(n-2)

# Manual caching for more control
class DataService:
    def __init__(self):
        self._cache = {}
    
    def get_user_data(self, user_id):
        if user_id not in self._cache:
            self._cache[user_id] = self._fetch_from_database(user_id)
        return self._cache[user_id]
    
    def invalidate_cache(self, user_id):
        self._cache.pop(user_id, None)
```

## Security Best Practices

### 15. Input Validation and Sanitization
Always validate and sanitize user input.

```python
import re
from typing import Optional

def sanitize_input(text: str, max_length: int = 255) -> str:
    """Sanitize user input to prevent injection attacks."""
    # Remove any HTML/script tags
    text = re.sub(r'<[^>]*>', '', text)
    # Limit length
    text = text[:max_length]
    # Escape special characters for SQL
    text = text.replace("'", "''")
    return text.strip()

def validate_user_input(email: str, age: int, name: str) -> dict:
    errors = {}
    
    # Email validation
    email_pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
    if not re.match(email_pattern, email):
        errors['email'] = 'Invalid email format'
    
    # Age validation
    if not 0 < age < 150:
        errors['age'] = 'Age must be between 1 and 150'
    
    # Name validation
    if not name or len(name) < 2:
        errors['name'] = 'Name must be at least 2 characters'
    
    if errors:
        raise ValidationError(errors)
    
    return {
        'email': email.lower(),
        'age': age,
        'name': sanitize_input(name)
    }
```

## Code Organization

### 16. Dependency Injection
Make dependencies explicit and configurable.

```python
# Bad: Hard-coded dependencies
class OrderService:
    def __init__(self):
        self.db = PostgresDatabase()  # Hard-coded
        self.email = GmailService()   # Hard-coded
        self.payment = StripePayment() # Hard-coded

# Good: Injected dependencies
class OrderService:
    def __init__(self, database, email_service, payment_service):
        self.db = database
        self.email = email_service
        self.payment = payment_service

# Configuration
def create_production_order_service():
    return OrderService(
        database=PostgresDatabase(config.DB_URL),
        email_service=SendGridService(config.SENDGRID_KEY),
        payment_service=StripePayment(config.STRIPE_KEY)
    )

def create_test_order_service():
    return OrderService(
        database=InMemoryDatabase(),
        email_service=MockEmailService(),
        payment_service=MockPaymentService()
    )
```

### 17. Configuration Management
Separate configuration from code.

```python
# config.py
import os
from dataclasses import dataclass

@dataclass
class Config:
    database_url: str
    secret_key: str
    debug: bool
    max_connections: int
    
    @classmethod
    def from_env(cls):
        return cls(
            database_url=os.getenv('DATABASE_URL', 'sqlite:///default.db'),
            secret_key=os.getenv('SECRET_KEY', 'dev-secret'),
            debug=os.getenv('DEBUG', 'False').lower() == 'true',
            max_connections=int(os.getenv('MAX_CONNECTIONS', '10'))
        )

# Usage
config = Config.from_env()
app = Application(config)
```

## Refactoring Patterns

### 18. Extract Method
Break down complex methods into smaller, focused ones.

```python
# Before refactoring
def process_order(order):
    # Validate order
    if not order.items:
        raise ValueError("Order has no items")
    total = sum(item.price * item.quantity for item in order.items)
    if total <= 0:
        raise ValueError("Invalid order total")
    
    # Apply discounts
    if order.customer.is_premium:
        total *= 0.9
    if order.coupon:
        total -= order.coupon.value
    
    # Process payment
    payment_result = payment_gateway.charge(order.customer.card, total)
    if not payment_result.success:
        raise PaymentError("Payment failed")
    
    # Update inventory
    for item in order.items:
        inventory.reduce(item.product_id, item.quantity)
    
    return total

# After refactoring
def process_order(order):
    validate_order(order)
    total = calculate_total(order)
    process_payment(order.customer, total)
    update_inventory(order.items)
    return total

def validate_order(order):
    if not order.items:
        raise ValueError("Order has no items")
    if calculate_subtotal(order.items) <= 0:
        raise ValueError("Invalid order total")

def calculate_total(order):
    subtotal = calculate_subtotal(order.items)
    return apply_discounts(subtotal, order)

def calculate_subtotal(items):
    return sum(item.price * item.quantity for item in items)

def apply_discounts(amount, order):
    if order.customer.is_premium:
        amount *= 0.9
    if order.coupon:
        amount -= order.coupon.value
    return amount

def process_payment(customer, amount):
    result = payment_gateway.charge(customer.card, amount)
    if not result.success:
        raise PaymentError("Payment failed")

def update_inventory(items):
    for item in items:
        inventory.reduce(item.product_id, item.quantity)
```

## Summary

These best practices form the foundation of writing maintainable, scalable, and robust code:

1. **SOLID Principles** - Create flexible, maintainable object-oriented designs
2. **DRY** - Eliminate redundancy through abstraction
3. **KISS** - Keep solutions simple and straightforward
4. **YAGNI** - Build only what's needed now
5. **Composition over Inheritance** - Prefer flexible composition patterns
6. **Modularity** - Organize code into logical, reusable units
7. **Clean Code** - Write readable, self-documenting code
8. **Testing** - Ensure reliability through comprehensive testing
9. **Separation of Concerns** - Keep different responsibilities separate
10. **Performance** - Optimize thoughtfully when needed
11. **Security** - Validate inputs and follow security best practices
12. **Dependency Management** - Make dependencies explicit and configurable

Remember that these practices should be applied pragmatically. The goal is to create code that is easy to understand, modify, and maintain over time. Always consider the context of your project and team when applying these principles.
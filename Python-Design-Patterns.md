# Common Design Patterns in Python

Design patterns are reusable solutions to common problems in software design. They represent best practices and provide a shared vocabulary for developers. This guide covers the most important design patterns with Python implementations.

## Table of Contents
1. [Creational Patterns](#creational-patterns)
2. [Structural Patterns](#structural-patterns)
3. [Behavioral Patterns](#behavioral-patterns)
4. [Python-Specific Patterns](#python-specific-patterns)

---

## Creational Patterns

Creational patterns deal with object creation mechanisms, trying to create objects in a manner suitable to the situation.

### 1. Singleton Pattern

Ensures a class has only one instance and provides global access to it.

```python
class Singleton:
    _instance = None
    _initialized = False
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    
    def __init__(self):
        if not self._initialized:
            self.data = []
            self._initialized = True

# Thread-safe version using decorator
import threading
from functools import wraps

def singleton(cls):
    instances = {}
    lock = threading.Lock()
    
    @wraps(cls)
    def wrapper(*args, **kwargs):
        if cls not in instances:
            with lock:
                if cls not in instances:
                    instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return wrapper

@singleton
class DatabaseConnection:
    def __init__(self):
        self.connection = "Connected to database"
```

### 2. Factory Pattern

Creates objects without specifying their exact classes.

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

class AnimalFactory:
    @staticmethod
    def create_animal(animal_type):
        animals = {
            'dog': Dog,
            'cat': Cat
        }
        animal_class = animals.get(animal_type.lower())
        if animal_class:
            return animal_class()
        raise ValueError(f"Unknown animal type: {animal_type}")

# Usage
factory = AnimalFactory()
dog = factory.create_animal('dog')
print(dog.speak())  # Output: Woof!
```

### 3. Builder Pattern

Constructs complex objects step by step.

```python
class House:
    def __init__(self):
        self.foundation = None
        self.walls = None
        self.roof = None
        self.interior = None

class HouseBuilder:
    def __init__(self):
        self.house = House()
    
    def build_foundation(self, foundation_type):
        self.house.foundation = foundation_type
        return self
    
    def build_walls(self, wall_type):
        self.house.walls = wall_type
        return self
    
    def build_roof(self, roof_type):
        self.house.roof = roof_type
        return self
    
    def build_interior(self, interior_type):
        self.house.interior = interior_type
        return self
    
    def get_house(self):
        return self.house

# Usage with method chaining
house = (HouseBuilder()
         .build_foundation("concrete")
         .build_walls("brick")
         .build_roof("tile")
         .build_interior("modern")
         .get_house())
```

---

## Structural Patterns

Structural patterns deal with object composition and relationships between entities.

### 4. Adapter Pattern

Allows incompatible interfaces to work together.

```python
class OldPrinter:
    def old_print(self, text):
        return f"Old printer: {text}"

class NewPrinter:
    def print(self, text):
        return f"New printer: {text}"

class PrinterAdapter:
    def __init__(self, old_printer):
        self.old_printer = old_printer
    
    def print(self, text):
        return self.old_printer.old_print(text)

# Usage
old_printer = OldPrinter()
adapter = PrinterAdapter(old_printer)
print(adapter.print("Hello World"))  # Output: Old printer: Hello World
```

### 5. Decorator Pattern

Adds new functionality to objects dynamically without altering their structure.

```python
from abc import ABC, abstractmethod

class Coffee(ABC):
    @abstractmethod
    def cost(self):
        pass
    
    @abstractmethod
    def description(self):
        pass

class SimpleCoffee(Coffee):
    def cost(self):
        return 2.0
    
    def description(self):
        return "Simple coffee"

class CoffeeDecorator(Coffee):
    def __init__(self, coffee):
        self._coffee = coffee
    
    def cost(self):
        return self._coffee.cost()
    
    def description(self):
        return self._coffee.description()

class MilkDecorator(CoffeeDecorator):
    def cost(self):
        return self._coffee.cost() + 0.5
    
    def description(self):
        return self._coffee.description() + ", milk"

class SugarDecorator(CoffeeDecorator):
    def cost(self):
        return self._coffee.cost() + 0.2
    
    def description(self):
        return self._coffee.description() + ", sugar"

# Usage
coffee = SimpleCoffee()
coffee = MilkDecorator(coffee)
coffee = SugarDecorator(coffee)
print(f"{coffee.description()}: ${coffee.cost()}")
# Output: Simple coffee, milk, sugar: $2.7
```

### 6. Facade Pattern

Provides a simplified interface to a complex subsystem.

```python
class CPU:
    def freeze(self):
        print("CPU frozen")
    
    def jump(self, position):
        print(f"CPU jumping to {position}")
    
    def execute(self):
        print("CPU executing")

class Memory:
    def load(self, position, data):
        print(f"Loading {data} into memory at {position}")

class HardDrive:
    def read(self, lba, size):
        return f"Data from sector {lba}"

class ComputerFacade:
    def __init__(self):
        self.cpu = CPU()
        self.memory = Memory()
        self.hard_drive = HardDrive()
    
    def start(self):
        print("Starting computer...")
        self.cpu.freeze()
        self.memory.load(0, self.hard_drive.read(0, 1024))
        self.cpu.jump(0)
        self.cpu.execute()
        print("Computer started!")

# Usage
computer = ComputerFacade()
computer.start()
```

---

## Behavioral Patterns

Behavioral patterns focus on communication between objects and the assignment of responsibilities.

### 7. Observer Pattern

Defines a one-to-many dependency between objects so that when one object changes state, all dependents are notified.

```python
from abc import ABC, abstractmethod

class Observer(ABC):
    @abstractmethod
    def update(self, subject):
        pass

class Subject:
    def __init__(self):
        self._observers = []
        self._state = None
    
    def attach(self, observer):
        self._observers.append(observer)
    
    def detach(self, observer):
        self._observers.remove(observer)
    
    def notify(self):
        for observer in self._observers:
            observer.update(self)
    
    @property
    def state(self):
        return self._state
    
    @state.setter
    def state(self, value):
        self._state = value
        self.notify()

class ConcreteObserver(Observer):
    def __init__(self, name):
        self.name = name
    
    def update(self, subject):
        print(f"{self.name} received update: {subject.state}")

# Usage
subject = Subject()
observer1 = ConcreteObserver("Observer 1")
observer2 = ConcreteObserver("Observer 2")

subject.attach(observer1)
subject.attach(observer2)
subject.state = "New State"  # Both observers get notified
```

### 8. Strategy Pattern

Defines a family of algorithms, encapsulates each one, and makes them interchangeable.

```python
from abc import ABC, abstractmethod

class PaymentStrategy(ABC):
    @abstractmethod
    def pay(self, amount):
        pass

class CreditCardPayment(PaymentStrategy):
    def __init__(self, card_number):
        self.card_number = card_number
    
    def pay(self, amount):
        return f"Paid ${amount} using credit card {self.card_number[-4:]}"

class PayPalPayment(PaymentStrategy):
    def __init__(self, email):
        self.email = email
    
    def pay(self, amount):
        return f"Paid ${amount} using PayPal account {self.email}"

class BankTransferPayment(PaymentStrategy):
    def __init__(self, account_number):
        self.account_number = account_number
    
    def pay(self, amount):
        return f"Paid ${amount} via bank transfer to {self.account_number}"

class PaymentContext:
    def __init__(self, strategy: PaymentStrategy):
        self._strategy = strategy
    
    def set_strategy(self, strategy: PaymentStrategy):
        self._strategy = strategy
    
    def execute_payment(self, amount):
        return self._strategy.pay(amount)

# Usage
payment = PaymentContext(CreditCardPayment("1234-5678-9012-3456"))
print(payment.execute_payment(100))

payment.set_strategy(PayPalPayment("user@example.com"))
print(payment.execute_payment(50))
```

### 9. Command Pattern

Encapsulates a request as an object, allowing you to parameterize clients with different requests.

```python
from abc import ABC, abstractmethod

class Command(ABC):
    @abstractmethod
    def execute(self):
        pass
    
    @abstractmethod
    def undo(self):
        pass

class Light:
    def __init__(self):
        self.is_on = False
    
    def turn_on(self):
        self.is_on = True
        print("Light is ON")
    
    def turn_off(self):
        self.is_on = False
        print("Light is OFF")

class LightOnCommand(Command):
    def __init__(self, light):
        self.light = light
    
    def execute(self):
        self.light.turn_on()
    
    def undo(self):
        self.light.turn_off()

class LightOffCommand(Command):
    def __init__(self, light):
        self.light = light
    
    def execute(self):
        self.light.turn_off()
    
    def undo(self):
        self.light.turn_on()

class RemoteControl:
    def __init__(self):
        self.command = None
        self.last_command = None
    
    def set_command(self, command):
        self.command = command
    
    def press_button(self):
        if self.command:
            self.command.execute()
            self.last_command = self.command
    
    def press_undo(self):
        if self.last_command:
            self.last_command.undo()

# Usage
light = Light()
light_on = LightOnCommand(light)
light_off = LightOffCommand(light)

remote = RemoteControl()
remote.set_command(light_on)
remote.press_button()  # Light is ON
remote.press_undo()    # Light is OFF
```

### 10. Template Method Pattern

Defines the skeleton of an algorithm in a base class, letting subclasses override specific steps.

```python
from abc import ABC, abstractmethod

class DataProcessor(ABC):
    def process(self):
        """Template method that defines the algorithm structure"""
        data = self.read_data()
        processed_data = self.process_data(data)
        self.save_data(processed_data)
    
    @abstractmethod
    def read_data(self):
        pass
    
    @abstractmethod
    def process_data(self, data):
        pass
    
    def save_data(self, data):
        # Default implementation
        print(f"Saving processed data: {data}")

class CSVProcessor(DataProcessor):
    def read_data(self):
        print("Reading CSV file")
        return "CSV data"
    
    def process_data(self, data):
        print(f"Processing {data} as CSV")
        return f"Processed {data}"

class JSONProcessor(DataProcessor):
    def read_data(self):
        print("Reading JSON file")
        return "JSON data"
    
    def process_data(self, data):
        print(f"Processing {data} as JSON")
        return f"Processed {data}"

# Usage
csv_processor = CSVProcessor()
csv_processor.process()

json_processor = JSONProcessor()
json_processor.process()
```

---

## Python-Specific Patterns

These patterns leverage Python's unique features and idioms.

### 11. Context Manager Pattern

Ensures proper resource management using `with` statements.

```python
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        print(f"Opening file {self.filename}")
        self.file = open(self.filename, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print(f"Closing file {self.filename}")
        if self.file:
            self.file.close()
        # Return False to propagate exceptions
        return False

# Usage
with FileManager('test.txt', 'w') as f:
    f.write("Hello, World!")

# Using contextlib for simpler context managers
from contextlib import contextmanager

@contextmanager
def database_transaction():
    print("Beginning transaction")
    try:
        yield "database_connection"
        print("Committing transaction")
    except Exception:
        print("Rolling back transaction")
        raise
    finally:
        print("Closing connection")

# Usage
with database_transaction() as db:
    print("Performing database operations")
```

### 12. Descriptor Pattern

Controls attribute access in classes.

```python
class Validator:
    def __init__(self, min_value=None, max_value=None):
        self.min_value = min_value
        self.max_value = max_value
    
    def __set_name__(self, owner, name):
        self.name = name
        self.private_name = f'_{name}'
    
    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.private_name)
    
    def __set__(self, obj, value):
        if self.min_value is not None and value < self.min_value:
            raise ValueError(f"{self.name} must be >= {self.min_value}")
        if self.max_value is not None and value > self.max_value:
            raise ValueError(f"{self.name} must be <= {self.max_value}")
        setattr(obj, self.private_name, value)

class Person:
    age = Validator(min_value=0, max_value=150)
    height = Validator(min_value=0)
    
    def __init__(self, age, height):
        self.age = age
        self.height = height

# Usage
person = Person(25, 175)
print(person.age)  # 25
# person.age = -5  # Raises ValueError
```

### 13. Property Pattern

Provides controlled access to attributes using getters and setters.

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius
    
    @property
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature cannot be below absolute zero")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        return self._celsius + 273.15
    
    @kelvin.setter
    def kelvin(self, value):
        self.celsius = value - 273.15

# Usage
temp = Temperature()
temp.celsius = 25
print(f"Celsius: {temp.celsius}")     # 25
print(f"Fahrenheit: {temp.fahrenheit}") # 77.0
print(f"Kelvin: {temp.kelvin}")       # 298.15
```

### 14. Iterator Pattern

Provides a way to access elements of a collection sequentially.

```python
class NumberSequence:
    def __init__(self, start, end):
        self.start = start
        self.end = end
    
    def __iter__(self):
        return NumberIterator(self.start, self.end)

class NumberIterator:
    def __init__(self, start, end):
        self.current = start
        self.end = end
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration
        else:
            self.current += 1
            return self.current - 1

# Generator-based iterator (more Pythonic)
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Usage
numbers = NumberSequence(1, 5)
for num in numbers:
    print(num)  # 1, 2, 3, 4

fib = fibonacci(10)
print(list(fib))  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### 15. State Pattern

Allows an object to alter its behavior when its internal state changes.

```python
from abc import ABC, abstractmethod

class State(ABC):
    @abstractmethod
    def handle(self, context):
        pass

class IdleState(State):
    def handle(self, context):
        print("Starting work...")
        context.state = WorkingState()

class WorkingState(State):
    def handle(self, context):
        print("Taking a break...")
        context.state = BreakState()

class BreakState(State):
    def handle(self, context):
        print("Back to work...")
        context.state = WorkingState()

class Worker:
    def __init__(self):
        self.state = IdleState()
    
    def work(self):
        self.state.handle(self)

# Usage
worker = Worker()
worker.work()  # Starting work...
worker.work()  # Taking a break...
worker.work()  # Back to work...
```

### 16. Chain of Responsibility Pattern

Passes requests along a chain of handlers until one handles it.

```python
from abc import ABC, abstractmethod

class Handler(ABC):
    def __init__(self):
        self._next_handler = None
    
    def set_next(self, handler):
        self._next_handler = handler
        return handler
    
    @abstractmethod
    def handle(self, request):
        if self._next_handler:
            return self._next_handler.handle(request)
        return None

class AuthenticationHandler(Handler):
    def handle(self, request):
        if request.get('authenticated'):
            print("Authentication passed")
            return super().handle(request)
        else:
            return "Authentication failed"

class AuthorizationHandler(Handler):
    def handle(self, request):
        if request.get('authorized'):
            print("Authorization passed")
            return super().handle(request)
        else:
            return "Authorization failed"

class ProcessingHandler(Handler):
    def handle(self, request):
        print("Processing request")
        return "Request processed successfully"

# Usage
auth_handler = AuthenticationHandler()
authz_handler = AuthorizationHandler()
process_handler = ProcessingHandler()

auth_handler.set_next(authz_handler).set_next(process_handler)

request = {'authenticated': True, 'authorized': True, 'data': 'some data'}
result = auth_handler.handle(request)
print(result)
```

### 17. Repository Pattern

Encapsulates data access logic and provides a more object-oriented view of the persistence layer.

```python
from abc import ABC, abstractmethod
from typing import List, Optional

class Repository(ABC):
    @abstractmethod
    def save(self, entity):
        pass
    
    @abstractmethod
    def find_by_id(self, entity_id):
        pass
    
    @abstractmethod
    def find_all(self):
        pass
    
    @abstractmethod
    def delete(self, entity_id):
        pass

class User:
    def __init__(self, user_id, name, email):
        self.id = user_id
        self.name = name
        self.email = email

class InMemoryUserRepository(Repository):
    def __init__(self):
        self._users = {}
        self._next_id = 1
    
    def save(self, user: User):
        if user.id is None:
            user.id = self._next_id
            self._next_id += 1
        self._users[user.id] = user
        return user
    
    def find_by_id(self, user_id: int) -> Optional[User]:
        return self._users.get(user_id)
    
    def find_all(self) -> List[User]:
        return list(self._users.values())
    
    def delete(self, user_id: int):
        if user_id in self._users:
            del self._users[user_id]

# Usage
repo = InMemoryUserRepository()
user = User(None, "John Doe", "john@example.com")
saved_user = repo.save(user)
found_user = repo.find_by_id(saved_user.id)
```

### 18. Dependency Injection Pattern

Provides dependencies to an object rather than having it create them internally.

```python
from abc import ABC, abstractmethod

class Database(ABC):
    @abstractmethod
    def save(self, data):
        pass

class MySQLDatabase(Database):
    def save(self, data):
        return f"Saving {data} to MySQL database"

class PostgreSQLDatabase(Database):
    def save(self, data):
        return f"Saving {data} to PostgreSQL database"

class EmailService(ABC):
    @abstractmethod
    def send(self, message):
        pass

class SMTPEmailService(EmailService):
    def send(self, message):
        return f"Sending email via SMTP: {message}"

class UserService:
    def __init__(self, database: Database, email_service: EmailService):
        self.database = database
        self.email_service = email_service
    
    def create_user(self, user_data):
        # Save user to database
        result = self.database.save(user_data)
        
        # Send welcome email
        email_result = self.email_service.send(f"Welcome {user_data['name']}!")
        
        return f"{result}, {email_result}"

# Dependency injection container
class DIContainer:
    def __init__(self):
        self._services = {}
    
    def register(self, interface, implementation):
        self._services[interface] = implementation
    
    def get(self, interface):
        return self._services.get(interface)

# Usage
container = DIContainer()
container.register(Database, MySQLDatabase())
container.register(EmailService, SMTPEmailService())

user_service = UserService(
    container.get(Database),
    container.get(EmailService)
)

result = user_service.create_user({'name': 'Alice', 'email': 'alice@example.com'})
print(result)
```

### 19. Model-View-Controller (MVC) Pattern

Separates application logic into three interconnected components.

```python
class Model:
    def __init__(self):
        self._data = {}
        self._observers = []
    
    def add_observer(self, observer):
        self._observers.append(observer)
    
    def notify_observers(self):
        for observer in self._observers:
            observer.update(self)
    
    def set_data(self, key, value):
        self._data[key] = value
        self.notify_observers()
    
    def get_data(self, key):
        return self._data.get(key)

class View:
    def __init__(self, model):
        self.model = model
        self.model.add_observer(self)
    
    def update(self, model):
        print(f"View updated: {model._data}")
    
    def display(self):
        print(f"Current data: {self.model._data}")

class Controller:
    def __init__(self, model, view):
        self.model = model
        self.view = view
    
    def update_data(self, key, value):
        self.model.set_data(key, value)
    
    def show_data(self):
        self.view.display()

# Usage
model = Model()
view = View(model)
controller = Controller(model, view)

controller.update_data('name', 'John')  # View updated: {'name': 'John'}
controller.update_data('age', 30)       # View updated: {'name': 'John', 'age': 30}
controller.show_data()                  # Current data: {'name': 'John', 'age': 30}
```

### 20. Mixin Pattern

Provides a way to add functionality to classes through multiple inheritance.

```python
class TimestampMixin:
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        from datetime import datetime
        self.created_at = datetime.now()
        self.updated_at = datetime.now()
    
    def touch(self):
        from datetime import datetime
        self.updated_at = datetime.now()

class ValidationMixin:
    def validate(self):
        errors = []
        for field, value in self.__dict__.items():
            if hasattr(self, f'validate_{field}'):
                validator = getattr(self, f'validate_{field}')
                try:
                    validator(value)
                except ValueError as e:
                    errors.append(str(e))
        return errors

class SerializationMixin:
    def to_dict(self):
        return {k: v for k, v in self.__dict__.items() 
                if not k.startswith('_')}
    
    def to_json(self):
        import json
        return json.dumps(self.to_dict(), default=str)

class User(TimestampMixin, ValidationMixin, SerializationMixin):
    def __init__(self, name, email):
        self.name = name
        self.email = email
        super().__init__()
    
    def validate_email(self, email):
        if '@' not in email:
            raise ValueError("Invalid email format")

# Usage
user = User("Alice", "alice@example.com")
print(user.to_json())
print(user.validate())  # []
```

### 21. Registry Pattern

Maintains a central registry of objects or services.

```python
class ServiceRegistry:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance._services = {}
        return cls._instance
    
    def register(self, name, service):
        self._services[name] = service
    
    def get(self, name):
        return self._services.get(name)
    
    def unregister(self, name):
        if name in self._services:
            del self._services[name]

# Usage
registry = ServiceRegistry()
registry.register('database', MySQLDatabase())
registry.register('email', SMTPEmailService())

# Anywhere in the application
db = registry.get('database')
email = registry.get('email')
```

### 22. Plugin Pattern

Allows extending functionality through dynamically loaded modules.

```python
import importlib
from abc import ABC, abstractmethod

class Plugin(ABC):
    @abstractmethod
    def execute(self, data):
        pass
    
    @property
    @abstractmethod
    def name(self):
        pass

class PluginManager:
    def __init__(self):
        self.plugins = {}
    
    def register_plugin(self, plugin: Plugin):
        self.plugins[plugin.name] = plugin
    
    def load_plugin(self, module_name, class_name):
        try:
            module = importlib.import_module(module_name)
            plugin_class = getattr(module, class_name)
            plugin = plugin_class()
            self.register_plugin(plugin)
            return True
        except (ImportError, AttributeError) as e:
            print(f"Failed to load plugin: {e}")
            return False
    
    def execute_plugin(self, plugin_name, data):
        if plugin_name in self.plugins:
            return self.plugins[plugin_name].execute(data)
        else:
            raise ValueError(f"Plugin {plugin_name} not found")

# Example plugin implementation
class DataProcessorPlugin(Plugin):
    @property
    def name(self):
        return "data_processor"
    
    def execute(self, data):
        return f"Processing data: {data}"

# Usage
manager = PluginManager()
plugin = DataProcessorPlugin()
manager.register_plugin(plugin)
result = manager.execute_plugin("data_processor", "sample data")
```

## Best Practices

### When to Use Each Pattern

**Creational Patterns:**
- **Singleton**: When you need exactly one instance (logging, caching, thread pools)
- **Factory**: When object creation logic is complex or varies
- **Builder**: When constructing complex objects with many optional parameters

**Structural Patterns:**
- **Adapter**: When integrating third-party libraries or legacy code
- **Decorator**: When you need to add responsibilities to objects dynamically
- **Facade**: When you want to simplify complex subsystem interfaces

**Behavioral Patterns:**
- **Observer**: When changes to one object require updating multiple dependent objects
- **Strategy**: When you have multiple ways to perform a task
- **Command**: When you need to queue, log, or undo operations

**Python-Specific Patterns:**
- **Context Manager**: For resource management (files, database connections)
- **Descriptor**: For reusable attribute validation and computed properties
- **Mixin**: For sharing common functionality across unrelated classes

### General Guidelines

1. **Favor composition over inheritance** when possible
2. **Use Python's built-in features** (`@property`, `__enter__`/`__exit__`, generators) over complex implementations
3. **Keep it simple** - don't use patterns unless they solve a real problem
4. **Consider Python alternatives** - sometimes a simple function or decorator is better than a full pattern
5. **Document your patterns** clearly so other developers understand the design decisions

### Anti-Patterns to Avoid

- **Overusing Singleton** - often a sign of poor design
- **Deep inheritance hierarchies** - prefer composition
- **Premature abstraction** - implement patterns when you need them, not "just in case"
- **Ignoring Python idioms** - use Python's strengths rather than forcing patterns from other languages

This guide provides a solid foundation for understanding and implementing design patterns in Python. Remember
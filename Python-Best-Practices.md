## Single Responsibility Principle (SRP)

> *"A module should have one, and only one, reason to change."* — Robert C. Martin

The common phrasing — "a class should do one thing" — is misleading. The real definition is about **stakeholders**: a module should be answerable to one actor. If the accounting team and the operations team can both force a change to the same class, that class has two responsibilities, even if it "does one thing" by some informal measure.

### Why it matters

When a module serves multiple actors, changes for one actor can break code relied upon by another. Bugs migrate across team boundaries.

### Example

```python
# Violates SRP — three reasons to change:
#   1. Payroll rules change (HR)
#   2. Hours reporting format changes (Operations)
#   3. Database schema changes (DBA)
class Employee:
    def calculate_pay(self): ...
    def report_hours(self): ...
    def save(self): ...

# Better — each class answers to one actor
class PayCalculator:        # HR
    def calculate_pay(self, employee): ...

class HoursReporter:        # Operations
    def report_hours(self, employee): ...

class EmployeeRepository:   # DBA
    def save(self, employee): ...
```

### Smell to watch for

A class with methods that import from very different domains (`render_html` next to `compute_tax` next to `write_to_s3`) is almost always serving multiple masters.

---

## Open-Closed Principle (OCP)

> *"Software entities should be open for extension, but closed for modification."* — Bertrand Meyer

Once a module is written, tested, and shipped, you should be able to add new behavior without editing its source. New behavior comes through new code — subclasses, plugins, strategy objects, configuration.

### Why it matters

Editing working code risks regressions in features unrelated to the new requirement. Extension via new code isolates risk.

### Example

```python
# Closed to extension — every new shape requires editing this function
def area(shape):
    if shape.kind == "circle":
        return 3.14159 * shape.radius ** 2
    elif shape.kind == "rectangle":
        return shape.width * shape.height
    # ...add Triangle? Edit this function.

# Open to extension — add a new shape by adding a new class
class Shape:
    def area(self) -> float: ...

class Circle(Shape):
    def __init__(self, radius): self.radius = radius
    def area(self): return 3.14159 * self.radius ** 2

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width, self.height = width, height
    def area(self): return self.width * self.height

def total_area(shapes: list[Shape]) -> float:
    return sum(s.area() for s in shapes)
```

### Pragmatic note

You can't predict every axis of future change. Apply OCP along axes where change is *likely* — not everywhere, or you'll over-engineer.

---

## Liskov Substitution Principle (LSP)

> *"Subtypes must be substitutable for their base types."* — Barbara Liskov

Anywhere code expects a `T`, you should be able to pass a subtype of `T` and have the program remain correct — not just compile, but *behave correctly*. This is **behavioral subtyping**, not just type compatibility.

### Why it matters

Violations of LSP are violations of polymorphism itself. Code that "looks generic" turns out to need `isinstance` checks to handle misbehaving subtypes, undoing the value of the abstraction.

### Example: the classic Rectangle/Square trap

```python
class Rectangle:
    def __init__(self, width, height):
        self.width, self.height = width, height
    def set_width(self, w): self.width = w
    def set_height(self, h): self.height = h
    def area(self): return self.width * self.height

class Square(Rectangle):  # "A square IS-A rectangle, right?"
    def set_width(self, w):
        self.width = self.height = w     # Surprise!
    def set_height(self, h):
        self.width = self.height = h     # Surprise!

def stretch(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(4)
    assert rect.area() == 20   # Holds for Rectangle, fails for Square
```

`Square` is not behaviorally substitutable for `Rectangle` even though the type system accepts it. The fix is usually to not model the relationship as inheritance at all.

### Rules a subtype must obey

- **Preconditions can't be strengthened** (don't reject inputs the parent accepted)
- **Postconditions can't be weakened** (don't return less than the parent promised)
- **Invariants must be preserved**
- **No new exceptions** that the parent's contract didn't allow

---

## Interface Segregation Principle (ISP)

> *"Clients should not be forced to depend on methods they do not use."*

Prefer many small, role-specific interfaces over one large general-purpose interface. A client that only needs to read shouldn't be forced to implement (or even know about) write methods.

### Why it matters

Fat interfaces create false coupling: a change to a method that client A doesn't use can still force a recompile, redeploy, or test re-run for client A because they share an interface.

### Example

```python
from typing import Protocol

# Too fat — a read-only consumer is forced to know about writes
class FileSystem(Protocol):
    def read(self, path: str) -> bytes: ...
    def write(self, path: str, data: bytes) -> None: ...
    def delete(self, path: str) -> None: ...
    def chmod(self, path: str, mode: int) -> None: ...

# Segregated — clients depend only on what they use
class Readable(Protocol):
    def read(self, path: str) -> bytes: ...

class Writable(Protocol):
    def write(self, path: str, data: bytes) -> None: ...

def load_config(fs: Readable) -> dict: ...   # doesn't need write access
```

### Practical heuristic

If your mock or test double has to stub out methods the test doesn't care about, the interface is probably too fat.

---

## Dependency Inversion Principle (DIP)

> *"High-level modules should not depend on low-level modules. Both should depend on abstractions."*
> *"Abstractions should not depend on details. Details should depend on abstractions."*

Business logic shouldn't import database drivers, HTTP clients, or file system APIs directly. It should depend on abstractions (interfaces, protocols) that those low-level modules implement.

### Why it matters

Without DIP, swapping Postgres for SQLite — or just writing a unit test that doesn't need a real database — means rewriting business logic. With DIP, the business logic doesn't care.

### Example

```python
# Violates DIP — business logic imports a concrete driver
import psycopg2

class OrderService:
    def __init__(self):
        self.conn = psycopg2.connect(...)   # locked to Postgres

    def place_order(self, order):
        self.conn.execute("INSERT INTO orders ...")

# Follows DIP — business logic depends on an abstraction
class OrderRepository(Protocol):
    def save(self, order: Order) -> None: ...

class OrderService:
    def __init__(self, repo: OrderRepository):
        self.repo = repo

    def place_order(self, order):
        self.repo.save(order)

class PostgresOrderRepository:
    def save(self, order): ...

class InMemoryOrderRepository:   # for tests
    def save(self, order): self.orders.append(order)
```

### Relation to OCP

DIP is the *mechanism* by which OCP is usually achieved. You can extend behavior without modifying high-level code because the high-level code only knows about the abstraction.

---

## Programming to an Interface, not an Implementation

A close cousin of DIP, but applied at the local level: declare variables, parameters, and return types using the most abstract type that still satisfies the need.

### Why it matters

Coupling to a concrete type forecloses substitution. Coupling to an interface preserves your options.

### Example

```python
# Coupled to a concrete class
def process(items: list[str]) -> None:
    for item in items:
        ...

# Coupled to an interface — accepts list, tuple, generator, set, ...
from typing import Iterable

def process(items: Iterable[str]) -> None:
    for item in items:
        ...
```

The second version doesn't care whether you pass a `list`, a generator from a database cursor, or the keys of a dict — as long as it's iterable.

### Heuristic

Ask "what's the minimum capability I actually need from this parameter?" and type it at that level.

---

## Composition over Inheritance

Prefer object composition (has-a) to class inheritance (is-a) when reusing behavior.

### Why it matters

Inheritance is the tightest form of coupling in OOP. A subclass is intimate with its parent's implementation, not just its interface. Override one method and you risk breaking invariants the parent relied on. Worse, inheritance hierarchies are static — chosen at class-definition time, immutable at runtime.

Composition gives you the same reuse with looser coupling and runtime flexibility.

### Example

```python
# Inheritance — rigid; what if a Duck doesn't fly?
class Bird:
    def fly(self): ...
    def lay_eggs(self): ...

class Penguin(Bird):       # Penguins don't fly. LSP violation incoming.
    def fly(self):
        raise NotImplementedError

# Composition — assemble behaviors
class FlyWithWings:
    def fly(self): print("flap flap")

class CantFly:
    def fly(self): pass

class Duck:
    def __init__(self):
        self.flight_behavior = FlyWithWings()
    def fly(self): self.flight_behavior.fly()

class Penguin:
    def __init__(self):
        self.flight_behavior = CantFly()
    def fly(self): self.flight_behavior.fly()
```

### When inheritance *is* appropriate

When the relationship truly is "is-a-kind-of" (not "is-implemented-like") and the subtype genuinely satisfies LSP. Sealed hierarchies of value types (e.g. `Shape` → `Circle`, `Rectangle`) are reasonable.

---

## DRY — Don't Repeat Yourself

> *"Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."* — Hunt & Thomas, *The Pragmatic Programmer*

DRY is about **knowledge**, not characters of code. Two functions that happen to have the same five lines may represent two independent facts that just look alike today — deduplicating them creates false coupling.

### Why it matters

When the same fact is encoded in multiple places, updates inevitably miss one. Bug reports trace back to "we fixed it over here but forgot it was also over there."

### Example

```python
# Knowledge duplication — the tax rate lives in two places
def price_with_tax(p): return p * 1.0875
def tax_on(p):        return p * 0.0875

# DRY
TAX_RATE = 0.0875
def price_with_tax(p): return p * (1 + TAX_RATE)
def tax_on(p):         return p * TAX_RATE
```

### Counter-example (false DRY)

```python
# Two functions, same shape, different concerns:
def format_user_email(user):
    return f"{user.name} <{user.email}>"

def format_order_summary(order):
    return f"{order.id} <{order.email}>"
```

Merging these into one `format_thing(x)` because they look alike couples user formatting to order formatting. They will diverge. Let them.

### The rule of thumb

Duplication is a smell, not a sin. Investigate it; deduplicate only when there's a single underlying concept.

---

## KISS — Keep It Simple, Stupid

Prefer the simplest design that solves the problem. Complexity must justify itself.

### Why it matters

Complexity is the dominant cost driver in long-lived software. Every layer of abstraction, every configuration knob, every "in case we need it later" is a tax on every reader, every debugger, every onboarding engineer for the life of the system.

### Example

```python
# Over-engineered — a factory for a thing with one implementation
class GreeterFactory:
    @staticmethod
    def create(kind: str) -> "Greeter":
        if kind == "default":
            return DefaultGreeter()
        raise ValueError(kind)

class Greeter(Protocol):
    def greet(self, name: str) -> str: ...

class DefaultGreeter:
    def greet(self, name): return f"Hello, {name}"

# KISS
def greet(name): return f"Hello, {name}"
```

### Heuristic

If you can't explain a design to a competent colleague in one sitting, it's probably too complex for its actual requirements.

---

## YAGNI — You Aren't Gonna Need It

> *"Always implement things when you actually need them, never when you just foresee that you need them."* — Ron Jeffries

Don't build for hypothetical requirements. Most predictions about future needs are wrong, and the code written to support them rots while waiting.

### Why it matters

- Speculative code still has to be **read**, **maintained**, and **tested** — costs that begin immediately.
- It often shapes the rest of the design around a future that never arrives, making the *actual* future harder to accommodate.
- When the real need comes, it's usually different in subtle ways from what you predicted.

### Example

```python
# YAGNI violation — we have one user type today
class User:
    def __init__(
        self,
        name,
        roles=None,            # in case we add RBAC
        preferences=None,      # in case we add settings
        audit_log=None,        # in case we add compliance
        feature_flags=None,    # in case we add experiments
        metadata=None,         # in case we need extensibility
    ):
        ...

# YAGNI applied
class User:
    def __init__(self, name):
        self.name = name
```

When you actually need roles, add them then. You'll know more about the real requirement.

### KISS vs YAGNI

KISS is about **how** you build something. YAGNI is about **whether** you build it at all.

---

## Law of Demeter (Principle of Least Knowledge)

> *"Only talk to your immediate friends."*

A method `m` on object `O` should only call methods on:

1. `O` itself
2. Parameters passed to `m`
3. Objects created within `m`
4. Direct components of `O`

It should *not* call methods on objects returned by methods on other objects. No long chains like `a.b().c().d()`.

### Why it matters

Method chains encode assumptions about the entire path: that `b()` exists, returns a non-null object of a specific type with a `c()` method, etc. Change any of those and the chain breaks. Even seemingly minor refactors ripple.

### Example

```python
# Violates Demeter — knows too much about the customer's address structure
def shipping_label(order):
    return order.customer.address.street + ", " + order.customer.address.city

# Better — ask the order for what you need
def shipping_label(order):
    return order.shipping_address_line()

class Order:
    def shipping_address_line(self):
        return self.customer.shipping_address_line()

class Customer:
    def shipping_address_line(self):
        return self.address.one_line()
```

Now the `Order → Customer → Address` plumbing is hidden. Restructure addresses freely.

### Caveat

Doesn't apply to fluent APIs or data-transformation pipelines like `df.filter(...).group_by(...).agg(...)` — these return the same conceptual object and chaining is the design intent.

---

## Separation of Concerns

> *"Let me try to explain to you, what to my taste is characteristic for all intelligent thinking. It is, that one is willing to study in depth an aspect of one's subject matter in isolation, for the sake of its own consistency, all the time knowing that one is occupying oneself only with one of the aspects."* — Edsger Dijkstra

Different concerns — persistence, business rules, presentation, validation, authentication, logging — live in different modules.

### Why it matters

Mixed concerns means changes to one concern force you to read and re-test code about every other concern. It also makes the system hard to reason about: nothing is "about" one thing.

### Example

```python
# Mixed concerns — HTTP, validation, business logic, persistence in one place
@app.post("/orders")
def create_order(request):
    body = request.json()
    if not body.get("items"):
        return {"error": "no items"}, 400
    total = sum(i["price"] * i["qty"] for i in body["items"])
    db.execute("INSERT INTO orders (total) VALUES (?)", (total,))
    return {"total": total}

# Separated
@app.post("/orders")
def create_order(request):
    dto = OrderRequest.validate(request.json())   # validation
    order = order_service.place(dto)               # business
    return order_view(order)                       # presentation

class OrderService:
    def __init__(self, repo): self.repo = repo
    def place(self, dto):
        order = Order.from_dto(dto)                # business rules
        self.repo.save(order)                      # persistence
        return order
```

---

## Information Hiding

> *"Every module is characterized by its knowledge of a design decision which it hides from all others."* — David Parnas

The internals of a module — data structures, algorithms, intermediate state — should not leak through its interface. Clients see a stable contract; the module is free to change everything behind it.

### Why it matters

Information hiding is the foundation of decoupled change. If clients can see your internals, they will come to depend on them — by accident or design — and you lose the ability to change them.

### Example

```python
# Leaks internals — clients can mutate the internal list
class Cart:
    def __init__(self):
        self.items = []          # public attribute

    def total(self):
        return sum(i.price for i in self.items)

cart.items.append(weird_thing)   # invariants now broken

# Hides internals
class Cart:
    def __init__(self):
        self._items = []         # convention: private

    def add(self, item: Item):
        # invariants enforced here
        if item.price < 0: raise ValueError(...)
        self._items.append(item)

    def total(self) -> Decimal:
        return sum(i.price for i in self._items)
```

### Related

Encapsulation is the *language mechanism* (private fields, modules). Information hiding is the *design principle* — true even when the language gives you no enforcement (as in Python).

---

## High Cohesion & Low Coupling

Two intertwined metrics for module quality.

- **Cohesion**: how closely related the responsibilities inside a module are. *High* cohesion is good.
- **Coupling**: how dependent a module is on the internals of other modules. *Low* coupling is good.

### Why it matters

- **Low cohesion** → modules that "do a bit of everything." Changes scatter; finding the right place to make a change is hard.
- **High coupling** → changes in one module force changes in many others. The system becomes brittle.

A well-designed module is **a lot about one thing** (cohesion) and **knows little about everything else** (coupling).

### Example

```python
# Low cohesion — UserUtils does many unrelated things
class UserUtils:
    def hash_password(self, pw): ...
    def send_welcome_email(self, user): ...
    def format_user_csv(self, user): ...
    def validate_zip_code(self, zip): ...

# High cohesion — each module is about one thing
class PasswordHasher:
    def hash(self, pw): ...

class WelcomeMailer:
    def send(self, user): ...

class UserCsvFormatter:
    def format(self, user): ...
```

### Coupling forms (worst → best)

1. **Content coupling** — one module reaches into another's internals
2. **Common coupling** — modules share global state
3. **Control coupling** — one passes a flag controlling another's behavior
4. **Data coupling** — modules share only data via parameters
5. **Message coupling** — modules communicate only through well-defined interfaces

---

## Favor Immutability

Default to data that cannot change after construction. Mutation should be a deliberate exception, not the default.

### Why it matters

- **Reasoning**: immutable values can't be modified by code you haven't read. Once you know what one holds, you know it forever.
- **Concurrency**: immutable data is automatically thread-safe and process-safe. No locks, no races.
- **Caching and memoization**: pure functions over immutable inputs are trivially cacheable.
- **Equality and hashing**: immutable objects have stable identity for use as dict keys and set members.

### Example

```python
from dataclasses import dataclass

# Mutable — anyone with a reference can mutate it
@dataclass
class Point:
    x: float
    y: float

p = Point(1, 2)
some_func(p)
# p.x might be anything now

# Immutable — guaranteed unchanged after construction
@dataclass(frozen=True)
class Point:
    x: float
    y: float

p = Point(1, 2)
some_func(p)
# p.x is still 1
```

For Pydantic models: `model_config = {"frozen": True}` makes the model immutable, though note this **does not deep-freeze** mutable containers like lists or dicts held as fields — you have to use immutable containers (`tuple`, `frozenset`) for those if you want a fully-immutable value.

### When mutation makes sense

- Large data structures where copying is genuinely expensive
- Performance-critical inner loops
- I/O buffers and similar inherently-stateful concepts

Default immutable; mutate when measurement justifies it.

---

## Principle of Least Privilege / Least Authority

A component should have only the permissions and access necessary to do its job — nothing more.

### Why it matters

- **Security**: a compromised component can only do what it's allowed. A read-only database user can't drop your tables.
- **Reasoning**: when something *can't* go wrong, you don't have to read its source to confirm it didn't.
- **Blast radius**: bugs in narrowly-privileged code can't damage things outside their scope.

### Examples

```python
# Database — separate credentials for separate concerns
read_only_conn  = connect(user="reports_ro")    # for the analytics endpoint
read_write_conn = connect(user="orders_rw")     # for order placement
admin_conn      = connect(user="migrator")      # for schema migrations only

# API — pass only the permissions a function needs
def render_dashboard(user_data: ReadOnlyUserView):   # not full User
    ...

# File system — open with the minimum mode
with open(config_path, "r") as f:    # not "r+"
    config = json.load(f)
```

### Other manifestations

- HTTP token scopes: a CI bot that only needs to read PRs gets a read-only scope
- OS users for services: dedicated unprivileged service accounts rather than running as root
- Kubernetes RBAC roles, IAM policies, OAuth scopes — all instances of the same idea

### Connection to information hiding

Information hiding limits what callers *know*. Least privilege limits what callers *can do*. They reinforce each other.

---

## How the principles relate

These principles aren't independent — they reinforce each other in characteristic ways:

- **DIP** is how you usually achieve **OCP** (depend on an abstraction so new implementations extend behavior without modifying the high-level module).
- **ISP** is how you keep **DIP** honest (don't depend on bloated abstractions).
- **SRP** drives **high cohesion**; **DIP** enables **low coupling**.
- **LSP** is what makes **programming to an interface** actually work — without LSP, polymorphism is a lie and clients need `isinstance` checks.
- **Information hiding** is how you preserve the freedom that **YAGNI** preserves — when internals are hidden, you can defer decisions safely.
- **Composition over inheritance** is often the cleanest way to satisfy **LSP**: don't model a relationship as inheritance unless behavioral substitution genuinely holds.
- **Immutability** simplifies almost every other principle by removing a whole class of failure modes (state that changes behind your back).

## When principles conflict

They will. Common tensions:

- **DRY vs. KISS**: an abstraction that removes duplication can be more complex than the duplication itself was.
- **YAGNI vs. OCP**: building extension points "in case" violates YAGNI; not building them risks an expensive retrofit.
- **SRP vs. KISS**: splitting one class into five satisfies SRP but adds navigational overhead.

There is no universal answer. The principles are heuristics that point toward designs that *tend* to age well — not theorems. Apply them in the direction of the change pressure you actually face, not the pressure you imagine.
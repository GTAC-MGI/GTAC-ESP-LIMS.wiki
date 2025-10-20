# Functional Programming in Python: A Comprehensive Guide

## Introduction to Functional Programming

Functional programming is a programming paradigm that treats computation as the evaluation of mathematical functions and avoids changing state and mutable data. Python, while not a purely functional language, provides excellent support for functional programming concepts.

### Core Principles
- **Immutability**: Data doesn't change after creation
- **Pure Functions**: Functions without side effects that always return the same output for the same input
- **Higher-Order Functions**: Functions that take or return other functions
- **Function Composition**: Building complex operations by combining simpler functions

## Pure Functions and Immutability

### Pure Functions
```python
# Pure function - no side effects, deterministic
def add(x, y):
    return x + y

# Impure function - has side effects
total = 0
def add_to_total(x):
    global total
    total += x
    return total
```

### Working with Immutable Data
```python
# Using tuples for immutable sequences
coordinates = (10, 20)
# coordinates[0] = 15  # This would raise an error

# Creating new data instead of modifying
def add_point(point, dx, dy):
    x, y = point
    return (x + dx, y + dy)

new_point = add_point(coordinates, 5, 3)  # (15, 23)
```

## Higher-Order Functions

### Functions as First-Class Citizens
```python
# Assigning functions to variables
def greet(name):
    return f"Hello, {name}!"

my_func = greet
print(my_func("Alice"))  # Hello, Alice!

# Functions in data structures
operations = {
    'add': lambda x, y: x + y,
    'multiply': lambda x, y: x * y,
    'subtract': lambda x, y: x - y
}

result = operations['add'](10, 5)  # 15
```

### Built-in Higher-Order Functions

#### map()
Applies a function to every item in an iterable:
```python
numbers = [1, 2, 3, 4, 5]

# Square each number
squared = list(map(lambda x: x**2, numbers))
# [1, 4, 9, 16, 25]

# Convert strings to integers
str_nums = ['1', '2', '3']
integers = list(map(int, str_nums))
# [1, 2, 3]

# Multiple iterables
def add(x, y):
    return x + y

list1 = [1, 2, 3]
list2 = [10, 20, 30]
sums = list(map(add, list1, list2))
# [11, 22, 33]
```

#### filter()
Filters elements based on a predicate function:
```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Keep only even numbers
evens = list(filter(lambda x: x % 2 == 0, numbers))
# [2, 4, 6, 8, 10]

# Filter with custom function
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

primes = list(filter(is_prime, range(20)))
# [2, 3, 5, 7, 11, 13, 17, 19]
```

#### reduce()
Reduces an iterable to a single value:
```python
from functools import reduce

numbers = [1, 2, 3, 4, 5]

# Sum all numbers
total = reduce(lambda x, y: x + y, numbers)
# 15

# Find maximum
maximum = reduce(lambda x, y: x if x > y else y, numbers)
# 5

# Factorial
factorial = reduce(lambda x, y: x * y, range(1, 6))
# 120
```

## Lambda Functions

Lambda functions are small, anonymous functions defined inline:

```python
# Basic lambda
square = lambda x: x**2
print(square(5))  # 25

# Multiple parameters
add = lambda x, y: x + y
print(add(3, 4))  # 7

# In sorting
students = [
    {'name': 'Alice', 'grade': 88},
    {'name': 'Bob', 'grade': 92},
    {'name': 'Charlie', 'grade': 85}
]

# Sort by grade
students.sort(key=lambda s: s['grade'])

# With conditional logic
max_value = lambda x, y: x if x > y else y
```

## Comprehensions

Comprehensions provide a concise way to create collections based on existing iterables.

### List Comprehensions

Basic syntax: `[expression for item in iterable if condition]`

```python
# Basic list comprehension
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With condition
evens = [x for x in range(20) if x % 2 == 0]
# [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# Multiple conditions
numbers = [x for x in range(30) if x % 2 == 0 if x % 3 == 0]
# [0, 6, 12, 18, 24]

# Nested loops
pairs = [(x, y) for x in range(3) for y in range(3)]
# [(0,0), (0,1), (0,2), (1,0), (1,1), (1,2), (2,0), (2,1), (2,2)]

# With function calls
words = ['hello', 'world', 'python']
upper_words = [word.upper() for word in words]
# ['HELLO', 'WORLD', 'PYTHON']

# Nested list comprehension
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [num for row in matrix for num in row]
# [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Transpose a matrix
transposed = [[row[i] for row in matrix] for i in range(len(matrix[0]))]
# [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
```

### Dictionary Comprehensions

Basic syntax: `{key: value for item in iterable if condition}`

```python
# Basic dictionary comprehension
squares_dict = {x: x**2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# From two lists
keys = ['a', 'b', 'c']
values = [1, 2, 3]
my_dict = {k: v for k, v in zip(keys, values)}
# {'a': 1, 'b': 2, 'c': 3}

# With condition
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}
# {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}

# Inverting a dictionary
original = {'a': 1, 'b': 2, 'c': 3}
inverted = {v: k for k, v in original.items()}
# {1: 'a', 2: 'b', 3: 'c'}

# Processing values
words = ['hello', 'world', 'python']
word_lengths = {word: len(word) for word in words}
# {'hello': 5, 'world': 5, 'python': 6}
```

### Set Comprehensions

Basic syntax: `{expression for item in iterable if condition}`

```python
# Basic set comprehension
unique_squares = {x**2 for x in range(-5, 6)}
# {0, 1, 4, 9, 16, 25}

# With condition
even_squares = {x**2 for x in range(10) if x % 2 == 0}
# {0, 4, 16, 36, 64}

# Extracting unique values
words = ['apple', 'banana', 'apple', 'cherry', 'banana']
unique_lengths = {len(word) for word in words}
# {5, 6}

# Set operations with comprehension
set1 = {1, 2, 3, 4, 5}
set2 = {4, 5, 6, 7, 8}
intersection = {x for x in set1 if x in set2}
# {4, 5}
```

### Generator Expressions

Generator expressions are similar to list comprehensions but create generators (lazy evaluation):

```python
# Generator expression (uses parentheses)
squares_gen = (x**2 for x in range(10))
print(squares_gen)  # <generator object>

# Memory efficient for large datasets
sum_of_squares = sum(x**2 for x in range(1000000))

# Converting to list when needed
squares_list = list(x**2 for x in range(5))
# [0, 1, 4, 9, 16]

# In function arguments
max_value = max(x**2 for x in range(-5, 6))
# 25

# Chaining generators
numbers = range(1, 11)
squared = (x**2 for x in numbers)
even_squares = (x for x in squared if x % 2 == 0)
result = list(even_squares)
# [4, 16, 36, 64, 100]
```

## Functional Tools from functools

### partial()
Creates partial functions by fixing some arguments:
```python
from functools import partial

def multiply(x, y):
    return x * y

# Create a function that always multiplies by 2
double = partial(multiply, 2)
print(double(5))  # 10

# Partial with multiple arguments
def greet(greeting, name, punctuation='!'):
    return f"{greeting}, {name}{punctuation}"

say_hello = partial(greet, "Hello")
print(say_hello("Alice"))  # Hello, Alice!
```

### lru_cache()
Memoization decorator for caching function results:
```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

# Much faster with caching
result = fibonacci(100)
```

## Function Composition

Creating complex operations by combining simpler functions:

```python
from functools import reduce

# Compose two functions
def compose(f, g):
    return lambda x: f(g(x))

# Example functions
def add_one(x):
    return x + 1

def multiply_by_two(x):
    return x * 2

# Compose them
add_then_multiply = compose(multiply_by_two, add_one)
print(add_then_multiply(5))  # 12 ((5 + 1) * 2)

# Compose multiple functions
def compose_many(*functions):
    return reduce(compose, functions, lambda x: x)

def square(x):
    return x ** 2

# Chain multiple operations
operation = compose_many(square, multiply_by_two, add_one)
print(operation(3))  # 64 (((3 + 1) * 2) ** 2)
```

## Practical Examples

### Data Processing Pipeline
```python
# Processing a list of transactions
transactions = [
    {'type': 'credit', 'amount': 100},
    {'type': 'debit', 'amount': 50},
    {'type': 'credit', 'amount': 200},
    {'type': 'debit', 'amount': 30},
]

# Functional approach
from functools import reduce

credits = filter(lambda t: t['type'] == 'credit', transactions)
amounts = map(lambda t: t['amount'], credits)
total_credits = reduce(lambda x, y: x + y, amounts, 0)
print(total_credits)  # 300

# Or with comprehension
total_credits = sum(t['amount'] for t in transactions if t['type'] == 'credit')
```

### Text Processing
```python
text = "Hello World Python Programming"

# Word frequency counter using functional approach
from collections import Counter
from functools import reduce

words = text.lower().split()
word_count = Counter(words)

# Find words longer than 5 characters
long_words = list(filter(lambda w: len(w) > 5, words))
# ['python', 'programming']

# Transform text
pipeline = [
    str.lower,
    lambda s: s.replace(' ', '_'),
    lambda s: s.upper()
]

result = reduce(lambda x, f: f(x), pipeline, text)
# 'HELLO_WORLD_PYTHON_PROGRAMMING'
```

### Working with Nested Data
```python
data = [
    {'name': 'Alice', 'scores': [85, 90, 88]},
    {'name': 'Bob', 'scores': [80, 85, 82]},
    {'name': 'Charlie', 'scores': [95, 92, 94]},
]

# Calculate average scores functionally
averages = [
    {
        'name': student['name'],
        'average': sum(student['scores']) / len(student['scores'])
    }
    for student in data
]

# Find top performer
top_student = max(averages, key=lambda s: s['average'])
print(f"Top student: {top_student['name']} with {top_student['average']:.1f}")
```

## Best Practices

1. **Use comprehensions for simple transformations** - They're more Pythonic and often more readable than map/filter for simple cases.

2. **Prefer generator expressions for large datasets** - They're memory efficient and lazy-evaluated.

3. **Keep lambda functions simple** - For complex logic, use named functions for better readability.

4. **Use functools for advanced functional patterns** - Tools like partial, lru_cache, and reduce are powerful.

5. **Don't force functional style** - Python is multi-paradigm; use the right tool for the job.

6. **Maintain readability** - Sometimes a simple for loop is clearer than a complex comprehension.

7. **Test pure functions thoroughly** - They're easy to test due to lack of side effects.

## Conclusion

Functional programming in Python provides powerful tools for writing clean, maintainable, and efficient code. Comprehensions offer a concise way to transform data, while higher-order functions enable elegant solutions to complex problems. By combining these techniques appropriately, you can write more expressive and robust Python code.
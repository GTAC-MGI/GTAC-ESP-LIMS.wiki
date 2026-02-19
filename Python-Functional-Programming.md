# Functional Programming in Python — A Practical Tutorial

Python isn't a purely functional language, but it borrows heavily from the FP tradition. Understanding these tools gives you a richer vocabulary for expressing data transformations — and knowing when *not* to use them is just as important.

---

## 1. Core Concepts

Functional programming revolves around a few key ideas:

- **Pure functions** — given the same inputs, always return the same output with no side effects.
- **Immutability** — data isn't modified in place; new data is produced.
- **First-class functions** — functions are values you can pass around, return, and compose.
- **Declarative style** — you describe *what* to compute, not *how* to loop through it.

Python supports all of these, but doesn't enforce them. You choose when the FP style fits.

---

## 2. First-Class Functions and Lambdas

Functions in Python are objects. You can assign them to variables, store them in collections, and pass them as arguments.

```python
def double(x):
    return x * 2

# assign to a variable
transform = double
print(transform(5))  # 10

# store in a collection
operations = [double, lambda x: x + 1, lambda x: x ** 2]
for op in operations:
    print(op(3))  # 6, 4, 9
```

**Lambdas** are anonymous, single-expression functions. They're useful as throwaway callbacks but shouldn't replace named functions when readability matters.

```python
# lambda syntax
square = lambda x: x ** 2

# useful as a sort key
samples = [("S003", 42), ("S001", 17), ("S002", 88)]
sorted_samples = sorted(samples, key=lambda s: s[1])
# [('S001', 17), ('S003', 42), ('S002', 88)]
```

---

## 3. The Big Three: `map`, `filter`, `reduce`

These are the foundational FP higher-order functions. Each takes a function and an iterable.

### `map(func, iterable)` — transform each element

```python
concentrations = [1.5, 3.2, 0.8, 4.1]

# FP style
normalized = list(map(lambda c: c / max(concentrations), concentrations))

# Comprehension equivalent
normalized = [c / max(concentrations) for c in concentrations]
```

### `filter(func, iterable)` — keep elements where func returns truthy

```python
readings = [0.02, 1.5, 0.001, 3.2, 0.0005]

# FP style
significant = list(filter(lambda r: r > 0.01, readings))

# Comprehension equivalent
significant = [r for r in readings if r > 0.01]
```

### `functools.reduce(func, iterable)` — accumulate to a single value

```python
from functools import reduce

values = [2, 3, 4, 5]

# FP style — product of all values
product = reduce(lambda acc, x: acc * x, values)  # 120

# No direct comprehension equivalent, but you can use math.prod()
import math
product = math.prod(values)  # 120
```

`reduce` is the odd one out. Python moved it to `functools` deliberately — Guido van Rossum has said he finds it hard to read. For most accumulation tasks, a simple loop or a built-in like `sum()`, `math.prod()`, `any()`, or `all()` is clearer.

---

## 4. Comprehensions vs FP — A Direct Comparison

This is where Python diverges from traditional FP languages. Comprehensions are Pythonic and often preferred.

### Simple transformation

```python
names = ["alice", "bob", "carol"]

# map + lambda
upper_names = list(map(str.upper, names))

# comprehension (preferred in Python)
upper_names = [name.upper() for name in names]
```

When the function already exists (like `str.upper`), `map` is arguably cleaner. When you'd need a lambda, the comprehension wins.

### Transformation + filtering

```python
data = [("SAMPLE_A", 95.2), ("SAMPLE_B", 42.1), ("SAMPLE_C", 88.7)]

# FP style — chained map and filter
passing = list(map(
    lambda pair: pair[0],
    filter(lambda pair: pair[1] >= 80, data)
))
# ['SAMPLE_A', 'SAMPLE_C']

# Comprehension — does both in one pass, reads top-to-bottom
passing = [name for name, score in data if score >= 80]
# ['SAMPLE_A', 'SAMPLE_C']
```

The comprehension is dramatically more readable here. It handles unpacking, filtering, and projection in a single expression that reads almost like English.

### Nested transformations

```python
plates = [
    [0.1, 0.5, 0.9],
    [0.2, 0.4, 0.8],
    [0.3, 0.6, 0.7],
]

# FP style — nested maps
scaled = list(map(lambda row: list(map(lambda x: x * 100, row)), plates))

# Comprehension — still flat and readable
scaled = [[x * 100 for x in row] for row in plates]
```

### Dictionary construction

Comprehensions support dict and set forms — `map`/`filter` don't naturally produce these.

```python
samples = ["SAM001", "SAM002", "SAM003"]
volumes = [10.5, 22.3, 15.8]

# Comprehension — natural dict construction
volume_map = {s: v for s, v in zip(samples, volumes)}

# FP equivalent is awkward
volume_map = dict(map(lambda pair: (pair[0], pair[1]), zip(samples, volumes)))
# or just dict(zip(samples, volumes)), which isn't really FP
```

### Generator expressions — lazy comprehensions

```python
# This is lazy (like map), consuming one item at a time
total = sum(x ** 2 for x in range(1_000_000))

# Equivalent to wrapping map in a generator, but more readable
total = sum(map(lambda x: x ** 2, range(1_000_000)))
```

Both are lazy and memory-efficient, but the generator expression is more idiomatic Python.

---

## 5. When FP Wins in Python

Comprehensions aren't always the better choice. Here are cases where FP patterns shine.

### Passing existing functions (no lambda needed)

```python
raw_inputs = ["  hello ", " world  ", "  python "]

# clean — map with an existing function is concise
cleaned = list(map(str.strip, raw_inputs))

# comprehension is fine but slightly more ceremony
cleaned = [s.strip() for s in raw_inputs]
```

### Function composition and pipelines

```python
from functools import reduce

def compose(*funcs):
    """Compose functions right-to-left: compose(f, g)(x) == f(g(x))"""
    return reduce(lambda f, g: lambda x: f(g(x)), funcs)

def strip_whitespace(s): return s.strip()
def to_upper(s): return s.upper()
def add_prefix(s): return f"PROC_{s}"

process = compose(add_prefix, to_upper, strip_whitespace)
print(process("  hello  "))  # "PROC_HELLO"
```

There's no comprehension equivalent for composition — this is pure FP territory.

### Partial application with `functools.partial`

```python
from functools import partial

def format_concentration(unit, decimal_places, value):
    return f"{value:.{decimal_places}f} {unit}"

format_nm = partial(format_concentration, "nM", 2)
format_ug = partial(format_concentration, "µg/mL", 1)

values = [1.234, 5.678, 9.012]
print(list(map(format_nm, values)))
# ['1.23 nM', '5.68 nM', '9.01 nM']
```

`partial` lets you pre-fill arguments to build specialized functions from general ones. This is a classic FP technique that has no comprehension analogue.

### `itertools` — the FP powerhouse

The `itertools` module provides lazy, composable building blocks that are pure FP in spirit.

```python
from itertools import chain, groupby, islice, starmap, accumulate

# chain — flatten multiple iterables
all_reads = list(chain([1, 2, 3], [4, 5], [6]))
# [1, 2, 3, 4, 5, 6]

# starmap — map that unpacks tuples as arguments
pairs = [(2, 5), (3, 2), (10, 3)]
powers = list(starmap(pow, pairs))
# [32, 9, 1000]

# accumulate — running totals (like a scan/prefix sum)
counts = [10, 20, 30, 40]
running = list(accumulate(counts))
# [10, 30, 60, 100]

# groupby — group consecutive items (requires sorted input)
data = [("A", 1), ("A", 2), ("B", 3), ("B", 4)]
grouped = {k: list(v) for k, v in groupby(data, key=lambda x: x[0])}
# {'A': [('A', 1), ('A', 2)], 'B': [('B', 3), ('B', 4)]}
```

### `operator` module — avoiding lambdas

```python
from operator import itemgetter, attrgetter, mul
from functools import reduce

# Instead of lambda x: x[1]
sorted_data = sorted(samples, key=itemgetter(1))

# Instead of lambda a, b: a * b
product = reduce(mul, [1, 2, 3, 4, 5])  # 120
```

The `operator` module provides function versions of Python's operators — cleaner than lambdas and slightly faster (implemented in C).

---

## 6. Advanced FP Patterns

### Decorators as higher-order functions

Decorators are the most common FP pattern in real Python code.

```python
import time
from functools import wraps

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timed
def process_sequences(sequences):
    return [seq.upper() for seq in sequences]
```

### Closures — functions that remember their environment

```python
def make_threshold_filter(min_val, max_val):
    def check(value):
        return min_val <= value <= max_val
    return check

in_range = make_threshold_filter(0.5, 10.0)
readings = [0.1, 0.5, 3.2, 10.0, 15.7]
valid = list(filter(in_range, readings))
# [0.5, 3.2, 10.0]
```

### Immutable data with `NamedTuple` and `frozen dataclass`

FP emphasizes immutability. Python has good tools for this:

```python
from typing import NamedTuple
from dataclasses import dataclass

class Sample(NamedTuple):
    sample_id: str
    concentration: float
    passing: bool

# immutable — can't reassign fields
s = Sample("SAM001", 15.2, True)

@dataclass(frozen=True)
class RunMetrics:
    run_id: str
    total_reads: int
    q30_pct: float
```

---

## 7. Decision Guide — FP vs Comprehensions

| Scenario | Prefer | Why |
|---|---|---|
| Simple transform | Comprehension | `[f(x) for x in items]` is clear |
| Transform + filter | Comprehension | Combines both in one readable expression |
| Existing named function | `map`/`filter` | `map(str.strip, items)` — no lambda needed |
| Dict/set construction | Comprehension | `{k: v for ...}` — native support |
| Accumulation | `reduce` or built-in | `sum()`, `math.prod()`, or `reduce` |
| Function composition | FP (`compose`, `partial`) | No comprehension equivalent |
| Lazy pipeline over huge data | `itertools` + generators | Memory-efficient, composable |
| Decorator patterns | FP (higher-order functions) | Core Python pattern |
| Complex multi-step pipeline | Mix both | Use whichever is clearest at each step |

---

## 8. A Realistic Pipeline — Combining Both Styles

```python
from functools import partial, reduce
from itertools import chain, groupby
from operator import itemgetter

# Raw sequencing QC data
runs = [
    {"run_id": "R001", "lane": 1, "reads": 1_500_000, "q30": 92.1},
    {"run_id": "R001", "lane": 2, "reads": 1_200_000, "q30": 88.4},
    {"run_id": "R002", "lane": 1, "reads": 2_100_000, "q30": 95.3},
    {"run_id": "R002", "lane": 2, "reads": 1_800_000, "q30": 91.0},
    {"run_id": "R002", "lane": 3, "reads": 900_000, "q30": 78.2},
]

# Step 1: Filter — comprehension is clearest for filter + transform
passing_lanes = [r for r in runs if r["q30"] >= 85.0]

# Step 2: Group by run — itertools.groupby is the right tool
sorted_by_run = sorted(passing_lanes, key=itemgetter("run_id"))
by_run = {
    run_id: list(lanes)
    for run_id, lanes in groupby(sorted_by_run, key=itemgetter("run_id"))
}

# Step 3: Aggregate — comprehension for the outer loop, sum for the inner
summary = {
    run_id: {
        "total_reads": sum(lane["reads"] for lane in lanes),
        "mean_q30": sum(lane["q30"] for lane in lanes) / len(lanes),
        "lane_count": len(lanes),
    }
    for run_id, lanes in by_run.items()
}

# Result:
# {'R001': {'total_reads': 2700000, 'mean_q30': 90.25, 'lane_count': 2},
#  'R002': {'total_reads': 3900000, 'mean_q30': 93.15, 'lane_count': 2}}
```

This is idiomatic Python — using FP tools (`groupby`, `itemgetter`, generator expressions inside `sum`) alongside comprehensions, choosing whichever reads best at each step.

---

## Summary

Python's FP support is practical rather than pure. The key takeaway: **comprehensions are Python's preferred syntax for simple transforms and filters**, while **FP patterns (`partial`, `compose`, decorators, `itertools`, closures) handle composition, pipelines, and higher-order abstractions** that comprehensions can't express. The best Python code uses both freely, picking whichever communicates intent most clearly.

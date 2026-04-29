# Dataframe Iteration, Vectorization, and Validation in ESP

A reference summary of when to iterate vs. vectorize Pandas/Polars dataframes in ESP scripts, and how Pydantic fits into row-level validation.

---

## 1. When row iteration is justified in ESP

ESP worksheet rows often represent discrete lab entities (samples, wells, libraries) where iteration genuinely makes sense:

- **Per-row API calls** — `File.create()`, `Sample.update()`, registering resources, posting to `/api/invoke/*`. Network/IO dominates, so vectorization wouldn't help.
- **Complex side effects per row** — creating workflow chain instances, writing to `l7fs`, emitting events. The "work" isn't arithmetic on columns.
- **Row-level error handling** — catch a failure on row 47, log it, continue. Vectorized ops are all-or-nothing.
- **Per-row payload construction with conditional structure** — different keys per row, nested dicts, etc.

## 2. When NOT to iterate

If you're doing any of these in a loop, stop and vectorize:

- Arithmetic, string formatting, conditional column derivation
- Lookups against another dataframe (use `join`)
- Filtering or grouping
- Anything expressible as "new column = function of existing columns"

## 3. Iteration patterns ranked

### Pandas

```python
# WORST — avoid
for i in range(len(df)):
    row = df.iloc[i]  # repeated positional lookup, slow

# BAD — still slow, returns Series with dtype coercion
for idx, row in df.iterrows():
    ...

# GOOD — namedtuples, much faster, no dtype coercion
for row in df.itertuples(index=False):
    sample_id = row.sample_id

# GOOD for "apply a function per row"
df.apply(my_fn, axis=1)

# BEST for "build list of dicts to send to an API"
records = df.to_dict(orient="records")
for record in records:
    api_call(record)
```

`itertuples` is typically 10–100x faster than `iterrows`. `to_dict(orient="records")` is often best when feeding API payloads.

### Polars

```python
# Lazy, memory-efficient
for row in df.iter_rows(named=True):
    api_call(row)

# Materialized — pick based on dataframe size
for row in df.to_dicts():
    api_call(row)
```

## 4. The hybrid pattern that usually wins

1. **Vectorize all the prep** — joins, validation, derived columns, filtering.
2. **Iterate only the IO step** — the part that genuinely needs it.

```python
# Vectorized prep
df = (
    df.join(index_lookup, on="sample_id")
      .with_columns(pl.col("name").str.to_uppercase())
      .filter(pl.col("status") == "ready")
)

# Iterate only the side-effectful part
for row in df.iter_rows(named=True):
    File.create(name=row["name"], path=row["path"], upload=True)
```

---

## 5. What "vectorize" actually means

Applying an operation to an entire array/column at once, instead of looping element-by-element in Python.

```python
# Loop (not vectorized)
result = []
for value in df["price"]:
    result.append(value + 10)

# Vectorized
result = df["price"] + 10
```

### Why it's faster

- Python loops have huge per-element interpreter overhead
- `df["price"] + 10` hands the whole column to compiled C/Rust (NumPy under Pandas, Arrow under Polars)
- That code uses contiguous memory, SIMD instructions, and skips Python overhead entirely
- Result: typically 50–500x faster

### Common vectorized operations

```python
df["total"] = df["price"] * df["quantity"]                       # arithmetic
df["expensive"] = df["price"] > 100                              # comparisons
df["upper_name"] = df["name"].str.upper()                        # strings
df["category"] = np.where(df["price"] > 100, "premium", "std")   # conditionals
total = df["price"].sum()                                        # aggregations
df = df.merge(lookup, on="sample_id")                            # joins
df.groupby("plate")["volume"].mean()                             # group ops
```

### ESP-flavored example — dilution calculation

```python
# Not vectorized
results = []
for _, row in df.iterrows():
    target_conc = 10
    target_vol = 50
    sample_vol = (target_conc * target_vol) / row["concentration"]
    diluent_vol = target_vol - sample_vol
    results.append({"sample_vol": sample_vol, "diluent_vol": diluent_vol})

# Vectorized
df["sample_vol"] = (10 * 50) / df["concentration"]
df["diluent_vol"] = 50 - df["sample_vol"]
```

### Polars expression API

```python
df = df.with_columns([
    (pl.col("concentration") * pl.col("volume")).alias("mass"),
    pl.when(pl.col("qc_pass")).then("ready").otherwise("hold").alias("status"),
])
```

Every expression here is vectorized. Polars also parallelizes across columns and applies query optimizations because you've described _what_, not _how_.

### Mental shift

From **imperative** ("do this step for each row") to **declarative** ("the new column equals this expression of the old columns").

---

## 6. Does ESP use Pydantic to validate dataframe rows?

### ESP itself: No

ESP's `esp.models.__base__.BaseModel` is its own abstract class, not Pydantic's. It wraps the REST API and handles `data`, `create()`, `drop()`, `exists()`, etc. — not field-level validation. ESP enforces structure at a different layer: entity types (`entity_types.yml`), workflow definitions, and the EAV schema (`resource_var` / `resource_val`).

### Your ESP code: Yes

`ilp_receive_samples.py` validates a sample sheet using Pydantic. `ILP_Sample` (in `ILP_IngestDataModels.py`) is a Pydantic `BaseModel` with `EmailStr`, `Literal["Yes", "No"]`, etc.

```python
for row in ingest_samples_df.iter_rows(named=True):
    try:
        ILP_Sample.model_validate(row)
    except ValidationError as e:
        for error in e.errors():
            field = " -> ".join(str(loc) for loc in error["loc"])
            errors.append(f'  {row["sample_name"]} {field}: {error["msg"]}')
if errors:
    raise ValueError(...)
```

This is a legitimate row-iteration use case — per-row error aggregation surfaces _all_ bad rows at once instead of bailing on the first.

---

## 7. Alternative: Pandera for true vectorized validation

[Pandera](https://pandera.readthedocs.io/) is purpose-built for dataframe validation, supports both Pandas and Polars, and validates vectorized:

```python
import pandera.polars as pa

class SampleSchema(pa.DataFrameModel):
    sample_name: str
    concentration: float = pa.Field(gt=0)
    volume: float = pa.Field(gt=0)
    ffpe: str = pa.Field(isin=["Yes", "No"])
    client_email: str = pa.Field(str_matches=r"^[^@]+@[^@]+\.[^@]+$")

SampleSchema.validate(df, lazy=True)  # collects all errors in one pass
```

You can also generate a Pandera schema from a Pydantic model:

```python
SampleSchema = pa.DataFrameSchema.from_pydantic(ILP_Sample)
```

> **Caveat:** Pandera's Pydantic interop has rough edges around custom types like `EmailStr` and `Literal`. Worth a small experiment before committing.

---

## 8. When to keep Pydantic-per-row vs. switch to Pandera

### Keep Pydantic-per-row when:

- Sample sheets are small (hundreds of rows) — vectorization speedup doesn't matter
- Pydantic types like `EmailStr` do real work that's harder to replicate in dataframe validators
- The Pydantic model is already used elsewhere as a typed object (one source of truth)
- The error-aggregation pattern is clean and gives helpful messages

### Reach for Pandera when:

- Dataframes are large (10k+ rows)
- Validation rules belong next to dataframe operations rather than in a separate models file
- You want validated dataframes back as the artifact, composing with downstream Polars ops

---

## Summary

|Situation|Approach|
|---|---|
|Per-row API calls, file IO, side effects|Iterate with `itertuples` (Pandas) or `iter_rows(named=True)` (Polars)|
|Arithmetic, string ops, joins, filters|Vectorize with column-level expressions|
|Mixed pipeline|Vectorize prep, iterate only the IO step|
|Sample sheet validation, small N|Pydantic + per-row loop with error aggregation|
|Large-N dataframe validation|Pandera (`lazy=True`)|

---

# Cheat Sheet

## 🎯 Overview
This guide covers various methods to iterate through Pandas DataFrames, access elements, and update or remove rows.

---

## 📊 Sample DataFrame for Examples

```python
import pandas as pd
import numpy as np

# Create sample DataFrame
df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'age': [25, 30, 35, 40],
    'city': ['NYC', 'LA', 'Chicago', 'Houston'],
    'salary': [70000, 80000, 75000, 90000]
})
```

---

## 🔄 Methods to Iterate Through Rows

### 1. **iterrows()** - Returns index and Series for each row
```python
for index, row in df.iterrows():
    print(f"Index: {index}")
    print(f"Name: {row['name']}, Age: {row['age']}")
    print(f"Full row:\n{row}\n")
```

**Pros:** Easy to use, gives both index and data  
**Cons:** Slow for large datasets, returns Series (not original dtypes)

### 2. **itertuples()** - Returns named tuples (FASTER)
```python
for row in df.itertuples():
    print(f"Index: {row.Index}")
    print(f"Name: {row.name}, Age: {row.age}")
    
# Access by position also works
for row in df.itertuples():
    print(f"First column: {row[1]}")  # name (0 is Index)
```

**Pros:** Much faster than iterrows(), preserves dtypes  
**Cons:** Column names must be valid Python identifiers

### 3. **apply()** - Apply function to each row
```python
# Apply function to each row
def process_row(row):
    return f"{row['name']} is {row['age']} years old"

df['description'] = df.apply(process_row, axis=1)

# Lambda function example
df['age_category'] = df.apply(
    lambda row: 'Young' if row['age'] < 30 else 'Adult', 
    axis=1
)
```

**Pros:** Vectorized when possible, cleaner code  
**Cons:** Not always faster than itertuples()

### 4. **Direct iteration** - Iterates over column names
```python
# This iterates over COLUMN NAMES, not rows!
for col in df:
    print(f"Column: {col}")
    print(df[col].values)
```

### 5. **values/to_numpy()** - Convert to NumPy array
```python
# Iterate over NumPy array representation
for row in df.values:  # or df.to_numpy()
    print(row)
    
# With enumerate for index
for i, row in enumerate(df.values):
    print(f"Row {i}: {row}")
```

**Pros:** Very fast  
**Cons:** Loses column names and index

---

## 🎯 Accessing Elements

### Single Elements
```python
# Using at[] - FASTEST for single elements
value = df.at[2, 'name']  # 'Charlie'

# Using iat[] - by integer position
value = df.iat[2, 1]  # 35 (row 2, column 1)

# Using loc[] - label-based
value = df.loc[2, 'name']  # 'Charlie'

# Using iloc[] - integer position
value = df.iloc[2, 1]  # 35
```

### Multiple Elements
```python
# Select specific rows and columns
subset = df.loc[[0, 2], ['name', 'age']]

# Select row slice and specific columns
subset = df.loc[1:3, ['name', 'salary']]

# Using iloc for positions
subset = df.iloc[1:3, [0, 2]]  # rows 1-2, columns 0 and 2

# Boolean indexing
mask = df['age'] > 30
filtered = df.loc[mask, ['name', 'city']]
```

### Accessing During Iteration
```python
# Access and use values during iteration
for index, row in df.iterrows():
    # Access by column name
    name = row['name']
    age = row['age']
    
    # Access by index in original DataFrame
    salary = df.at[index, 'salary']
    
    # Access related rows
    if index > 0:
        prev_age = df.at[index-1, 'age']
```

---

## ✏️ Updating Elements

### Update Single Elements
```python
# Using at[] - FASTEST
df.at[2, 'age'] = 36

# Using iat[]
df.iat[2, 1] = 36

# Using loc[]
df.loc[2, 'age'] = 36

# Using iloc[]
df.iloc[2, 1] = 36
```

### Update Multiple Elements
```python
# Update entire column
df['salary'] = df['salary'] * 1.1  # 10% raise for everyone

# Update with condition
df.loc[df['age'] > 30, 'category'] = 'Senior'
df.loc[df['age'] <= 30, 'category'] = 'Junior'

# Update multiple columns at once
df.loc[df['city'] == 'NYC', ['salary', 'bonus']] = [75000, 5000]

# Using mask
mask = df['age'] > 35
df.loc[mask, 'salary'] = df.loc[mask, 'salary'] * 1.15
```

### Update During Iteration (CAREFUL!)
```python
# Method 1: Using at[] (RECOMMENDED)
for index, row in df.iterrows():
    if row['age'] > 30:
        df.at[index, 'status'] = 'Senior'
    else:
        df.at[index, 'status'] = 'Junior'

# Method 2: Collect changes, apply after
updates = {}
for index, row in df.iterrows():
    if row['age'] > 30:
        updates[index] = row['salary'] * 1.2

for index, new_salary in updates.items():
    df.at[index, 'salary'] = new_salary

# Method 3: Using apply() (Often better than iterrows)
def update_salary(row):
    if row['age'] > 30:
        return row['salary'] * 1.2
    return row['salary']

df['salary'] = df.apply(update_salary, axis=1)
```

---

## 🗑️ Removing Rows

### Remove Specific Rows
```python
# Drop by index
df = df.drop(2)  # Removes row with index 2
df = df.drop([0, 2])  # Removes multiple rows

# Drop inplace
df.drop(2, inplace=True)

# Drop by condition
df = df[df['age'] <= 35]  # Keep only rows where age <= 35

# Using boolean mask
mask = df['salary'] < 80000
df = df[~mask]  # Remove rows where salary < 80000
```

### Remove During Iteration
```python
# Method 1: Collect indices to drop
indices_to_drop = []
for index, row in df.iterrows():
    if row['age'] > 35:
        indices_to_drop.append(index)

df = df.drop(indices_to_drop)

# Method 2: Create new DataFrame (Often cleaner)
keep_rows = []
for index, row in df.iterrows():
    if row['age'] <= 35:
        keep_rows.append(row)

df_filtered = pd.DataFrame(keep_rows)

# Method 3: Using boolean indexing (RECOMMENDED)
df = df[df['age'] <= 35]
```

---

## ⚡ Performance Tips

### Speed Comparison (fastest to slowest)
1. **Vectorized operations** - Use built-in Pandas/NumPy functions
2. **apply()** - When vectorization isn't possible
3. **itertuples()** - When you must iterate
4. **iterrows()** - Slowest, use sparingly

### Best Practices
```python
# ✅ GOOD: Vectorized operation
df['new_col'] = df['col1'] + df['col2']

# ✅ GOOD: Boolean indexing
df_filtered = df[df['age'] > 30]

# ⚠️ OKAY: apply() when vectorization not possible
df['result'] = df.apply(complex_function, axis=1)

# ❌ AVOID: iterrows() for large datasets
for index, row in df.iterrows():
    df.at[index, 'new'] = row['old'] * 2  # Slow!
```

### When to Use Each Method

| Method | Use When |
|--------|----------|
| Vectorized ops | Mathematical operations, simple transformations |
| Boolean indexing | Filtering, conditional updates |
| apply() | Complex row-wise operations, can't vectorize |
| itertuples() | Need to iterate and access multiple columns |
| iterrows() | Debugging, small datasets, need Series object |
| at[]/iat[] | Accessing/updating single elements |
| loc[]/iloc[] | Accessing/updating multiple elements |

---

## 💡 Common Patterns

### Pattern 1: Conditional Update
```python
# Update salary based on multiple conditions
conditions = [
    (df['age'] < 30),
    (df['age'] >= 30) & (df['age'] < 40),
    (df['age'] >= 40)
]
choices = [df['salary'] * 1.05, df['salary'] * 1.10, df['salary'] * 1.15]
df['new_salary'] = np.select(conditions, choices, default=df['salary'])
```

### Pattern 2: Row-wise Calculation
```python
# Calculate complex metric per row
def calculate_score(row):
    base_score = row['age'] * 2
    salary_factor = row['salary'] / 10000
    return base_score + salary_factor

df['score'] = df.apply(calculate_score, axis=1)
```

### Pattern 3: Iterating with Previous/Next Row
```python
# Compare with previous row
for i in range(1, len(df)):
    current = df.iloc[i]
    previous = df.iloc[i-1]
    
    if current['salary'] > previous['salary']:
        df.at[df.index[i], 'trend'] = 'up'
    else:
        df.at[df.index[i], 'trend'] = 'down'
```

### Pattern 4: Batch Updates
```python
# Update in batches for better performance
batch_size = 1000
for start in range(0, len(df), batch_size):
    end = min(start + batch_size, len(df))
    batch = df.iloc[start:end]
    
    # Process batch
    mask = batch['age'] > 30
    df.loc[batch[mask].index, 'category'] = 'Senior'
```

---

## 🎓 Quick Reference

```python
# Create DataFrame
df = pd.DataFrame(data)

# Iterate rows
for idx, row in df.iterrows(): ...      # Slow but convenient
for row in df.itertuples(): ...          # Fast iteration
df.apply(func, axis=1)                   # Apply function

# Access elements
df.at[idx, 'col']                        # Single element (fast)
df.loc[idx, 'col']                       # Single/multiple
df.iloc[row_pos, col_pos]                # By position

# Update
df.at[idx, 'col'] = value                # Single element
df.loc[mask, 'col'] = value              # Conditional update
df['col'] = df['col'].apply(func)        # Transform column

# Remove
df = df.drop(index)                      # Remove by index
df = df[mask]                             # Keep by condition
df.dropna()                               # Remove NaN rows
df.drop_duplicates()                      # Remove duplicates
```

---

## 📚 Remember
- **Avoid modifying DataFrame while iterating** - collect changes, apply after
- **Prefer vectorized operations** over iteration when possible
- **Use itertuples()** over iterrows() for better performance
- **Boolean indexing** is often the cleanest solution
- **at[] and iat[]** are fastest for single element access
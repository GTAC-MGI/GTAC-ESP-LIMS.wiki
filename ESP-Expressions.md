# A Practical Guide to Built-in ESP Expressions

This guide covers the **L7|ESP Expression Language**: what it is, where it runs, and — mostly — *how to actually use* the built-in expressions that ship with the platform. Every section below leads with the shape of the call and follows with worked examples drawn from real LIMS/Worksheet use.

---

## 1. What Expressions Are

Expressions are single-line Python snippets wrapped in `{{ ... }}` that ESP evaluates at runtime. They are the glue between a Worksheet cell and the rest of the system — sample metadata, Param Groups, Workflow Chains, the file registry, Illumina kit data, and the current user.

```python
{{ 1 + 1 }}                             # --> 2
{{ list(range(10)) }}                   # --> [0, 1, 2, ..., 9]
{{ ['%s%d' % (r, c) for r in 'ABCDEFGH' for c in range(1, 13)] }}
# --> ['A1', 'A2', ..., 'H12']   (useful as a dropdown for a 96-well plate)
```

Expressions can return either a **scalar** (string, number, bool) or a **list** (used to drive dropdowns and multi-selects).

### Where Expressions Run

| Context | Typical Use |
|---|---|
| Worksheet cell `value` | Compute default / derived values |
| Worksheet cell `dropdown` | Generate selection lists |
| Workflow Chain transition `if:` | Decide whether samples move to the next node |
| Protocol Default Values / Grouping | Seed column values, group rows |
| Pipeline Task `cmd`, `filename_template` | Parameterize tasks |
| Workflow data-link `links:` | Pipe values between Workflows in a Chain |

### Security Restrictions

The language is a **sandboxed subset of Python**. No `import`, no `def`, no `class`, no assignment (`=`), no multi-statement blocks, no `for`/`while`/`try`. Many introspection built-ins are banned: `getattr`, `setattr`, `hasattr`, `isinstance`, `type`, `eval`, `exec`, `open`, `globals`, `locals`, `__import__`, etc. If you cannot write it as a one-liner, it belongs in an Invokable, a Pipeline script, or a custom `@expression` — not in an Expression.

---

## 2. Global Variables (LIMS Context)

In a Worksheet, these names are auto-populated for the row currently being evaluated:

| Variable | Meaning |
|---|---|
| `sample` | Dict, at minimum `{'name': ..., 'uuid': ...}` |
| `protocol_name` | Active Protocol name |
| `sample_index` | Row index (0-based) |
| `sample_sheet_uuid` | Worksheet UUID |
| `sample_sheet_name` | Worksheet name |
| `sample_to_row` | Dict mapping Entity UUID → row number |
| `workflow_uuid` | Active Workflow UUID |
| `workflow_name` | Active Workflow name |
| `agent` | *Deprecated.* Use `current_user()` instead. |

Examples:

```python
{{ sample['name'] }}                    # --> 'ESP000001'
{{ sample['uuid'] }}                    # --> 'c35118bc-23cf-...'
{{ protocol_name }}                     # --> 'SEQ Lab: Receive Library'
{{ workflow_name }}                     # --> 'SEQ Lab: Library Pooling'
{{ 'Row %d of %s' % (sample_index + 1, sample_sheet_name) }}
```

---

## 3. The Core: `cell`, `column_values`, `tagged_value`

These three are probably 70% of the expressions you will ever write.

### 3.1 `cell(column, protocol=None, generation=0)`

Retrieve a single LIMS value for the **current Entity** (or an ancestor). Formerly `column_value` — still aliased for backward compatibility.

- `column` — the column whose value you want.
- `protocol` — where to look. Defaults to the active Protocol.
- `generation` — `0` = current Entity, `-1` = parent, `-2` = grandparent, etc. Only negative (or 0) values are supported.

```python
# From the active protocol on the current row
{{ cell('Concentration') }}                     # --> '35'

# From a sibling protocol in the same Workflow
{{ cell('Concentration', 'QC') }}               # --> '35'

# From the same-named column on the parent Entity
{{ cell('Concentration', 'QC', -1) }}           # --> '42'

# Type-casting for math
{{ int(cell('Concentration')) / 35 }}           # --> 1.0

# Conditional default
{{ cell('Override Volume') or '50' }}           # --> '50' if Override Volume is empty
```

Note that `cell` searches the current Workflow first regardless of `generation`. `generation` only matters for cross-Workflow lookups.

### 3.2 `column_values(column, protocol=None)`

Return **every row's** value for a column in the current Worksheet, as a list.

```python
{{ column_values('Concentration') }}
# --> ['35', '42', '18', '61']

{{ column_values('Concentration', 'QC') }}
# --> values from the 'QC' protocol in the same workflow

# Minimum concentration in the worksheet
{{ min([float(x) for x in column_values('Concentration', 'QC')]) }}

# Sum of volumes for total-volume reporting
{{ sum([float(v) for v in column_values('Volume (µl)') if v]) }}
```

Only values from the Worksheet being processed are returned — this is not a query against the whole database.

### 3.3 `tagged_value(tags, generation=0, sample_uuid=None)`

Look up a value by **column tags** rather than column name. Invaluable when the same logical datum (e.g. "Illumina kit") can live in different columns depending on which Workflow ran. A column must match **all** tags to be a hit.

```python
# Most-recently-set "illumina kit" anywhere on the current sample
{{ tagged_value(['esp:illumina', 'esp:kit']) }}     # --> 'iTru'

# Same concept, walking up one generation
{{ tagged_value(['esp:illumina', 'esp:kit'], -1) }}

# For a specific UUID
{{ tagged_value(['esp:barcode'], sample_uuid='c35118bc-...') }}
```

When strict Workflow-Chain provenance is required, prefer `chain_cell` (§8.2). When a single known Protocol + column is adequate, prefer `cell`.

### 3.4 `column_value_for_uuid(uuid, column, protocol, generation=0)`

Pull a LIMS value for an arbitrary Entity UUID (one you've looked up via a dropdown, say) rather than the row's own UUID. Takes a list too — returning a list of results in parallel.

```python
{{ column_value_for_uuid(sample['uuid'], 'Concentration', 'QC') }}
{{ column_value_for_uuid(['uuid1', 'uuid2'], 'Barcode', 'Library Prep') }}
# --> ['ACGT-1', 'TGCA-2']
```

### 3.5 `group_values(protocol, column)` and `value_grouped_by(protocol, column, group_by)`

Both return lists of values, but partitioned by grouping criteria. Useful when a Protocol is grouped (e.g. by plate, pool, or well group).

```python
{{ group_values('Plate Prep', 'Wells') }}
# --> ['A1', 'B12', 'C9']   (other samples in this row's group)

{{ value_grouped_by('Sample Setup', 'uuid', [('Sample Setup', 'Well Group')]) }}
# --> [['uuid1', 'uuid2'], ['uuid3', 'uuid4'], ...]
```

---

## 4. Entity (Sample) API

ESP now uses "Entity" as the umbrella term; many `entity_*` functions have `sample_*` aliases retained for backward compatibility.

### 4.1 `entity_value(varname, generation=0, index=-1, entity_uuids=None)`

Return the value of an Entity custom field (or one of its built-in attributes). `varname` accepts any custom field ID plus several built-ins:

`name`, `desc`, `url`, `meta`, `uuid`, `cls`, `deleted`, `created_at`, `updated_at`, `owner`, `entity_type_uuid`, `entity_type`, `entity_type_name`, `in_workflow_instance`, `barcode`.

```python
# Barcode of the current Entity
{{ entity_value('barcode') }}                       # --> 'BC-100234'

# Custom field
{{ entity_value('I7 Index') }}                      # --> 'ACGTACAT'

# Reach up the lineage for the nearest "Illumina Library" ancestor
{{ entity_value('I7 Index', generation='closestup:Illumina Library') }}

# For a specific list of UUIDs
{{ entity_value('I7 Index', entity_uuids=['u1', 'u2']) }}
```

#### `generation` Mini-Language

`generation` is a remarkably expressive parameter. It can be:

- An **integer**: `0`, `-1`, `-2`, `1`, `2` (parent / grandparent / child / grandchild).
- A **bare Entity Type**: `"Specimen"` → nearest ancestor of that type (alias of `closestup:Specimen`).
- A **prefixed Entity Type**: `closestup:`, `furthestup:`, `allup:` (ancestors) or `closestdown:`, `furthestdown:`, `alldown:` (descendants).
- A **comma-delimited list of types**: `"Library,Illumina Library"` → nearest ancestor of either type.

### 4.2 `entity_generation(generation, uuids_only=False, flatten=True, entity_uuids=None)`

Fetch full Entity dicts (or just UUIDs) at a specified generation.

```python
# Current Entity's parents as dicts
{{ entity_generation(-1) }}
# --> [{'generation': -1, 'name': 'SAM000001', 'uuid': ..., ...}, ...]

# Grandparents of a specific UUID
{{ entity_generation(-2, '<uuid>') }}

# Just the UUIDs of the children
{{ entity_generation(1, uuids_only=True) }}         # --> ['uuid-a', 'uuid-b']

# Nearest Illumina Library ancestors of a pool
{{ entity_generation('closestup:Illumina Library', '<pool uuid>') }}
```

### 4.3 `entity_type_name()` / `entity_type_id()`

Faster than `entity_value('entity_type_name')` for the current row.

```python
{{ entity_type_name() }}                            # --> 'Illumina Library'
{{ entity_type_id() }}                              # --> 'Illumina Library'  (the fixed ID)
```

### 4.4 `entity_types(tags=None, namesonly=True)`

```python
{{ entity_types() }}
# --> ['Generic sample', 'Illumina Library', 'Specimen', ...]

{{ entity_types(['orderable']) }}
# --> ['Sanger Sequencing Sample', ...]

{{ entity_types(namesonly=False) }}
# --> [{'name': 'Generic sample', 'uuid': ...}, ...]
```

### 4.5 `entity_exists(entity_name)` and `entity_parent_uuids(entity_uuid)`

```python
{{ entity_exists('ESP000999') }}                    # --> True or False
{{ entity_parent_uuids(sample['uuid']) }}           # --> ['parent-uuid-1', ...]
```

### 4.6 Driving a Dropdown from the Lineage

A common pattern — populate a dropdown with values drawn from a specific ancestor type.

```yaml
- Source Specimen:
    rule: dropdown
    dropdown: '{{ [e["name"] for e in entity_generation("closestup:Specimen")] }}'
```

---

## 5. Param Group API

Parameter Groups are ESP's key-value configuration stores — great for reference paths, kit versions, integration URLs.

```python
{{ param('References', 'Current Human') }}         # --> 'hg38.fa'
{{ params('References') }}
# --> {'Current Human': 'hg38.fa', 'Current Mouse': 'mm10.fa'}

# Drive a dropdown from a Param Group
# dropdown: '{{ list(params("References").keys()) }}'
```

A typical pattern is to keep reference genome paths in a Param Group and reference them from a Pipeline Task:

```yaml
- BWA Align:
    cmd: "bwa mem {{ param('References', Reference) }} {{ Sample }}.fq.gz > {{ Sample }}.bam"
```

---

## 6. User API

```python
{{ current_user() }}                    # --> 'system admin (admin@localhost)'
{{ current_user(False) }}               # --> 'system admin'

{{ user_names() }}                      # --> ['admin (admin@localhost)', ...]
{{ user_names(False) }}                 # --> ['admin', 'jane.doe', ...]

{{ workgroup_user_names() }}            # equivalent to user_names()
{{ workgroup_user_names('QA') }}        # --> only members of the 'QA' Workgroup
```

Use these to build "Reviewed By" dropdowns or signoff defaults:

```yaml
- Reviewed By:
    rule: dropdown
    dropdown: '{{ workgroup_user_names("Library Prep Reviewers") }}'
    value: '{{ current_user(False) }}'
```

---

## 7. Location / Container API

These unpack the JSON value of a `location` column into a human-readable form, or navigate the container hierarchy.

```python
# Given a Location column holding a sample at Plate X : A01
{{ formatted_location(cell('Location')) }}          # --> 'Plate X: A01'
{{ location_name(cell('Location')) }}               # --> 'Plate X'
{{ location_slot(cell('Location')) }}               # --> 'A01'

# Full container path (freezer -> shelf -> rack -> box -> slot)
{{ container_path(cell('Location')) }}
# --> 'freezer f:shelf 2 -> Rack 3:A1 -> Cryo Box 1:A-A'

{{ container_path(cell('Location'), [0, -1]) }}
# --> 'Rack 3:A1 -> Cryo Box 1:A-A'
```

### Plate Well Generators

Dropdown-ready lists for common plate formats:

```python
{{ plate96() }}             # --> ['A01', 'A02', ..., 'H12']
{{ plate384() }}
{{ plate1536() }}
{{ plate24() }}
{{ plate_wells(8, 12) }}    # same as plate96()
{{ plate_wells(16, 24) }}   # same as plate384()
```

---

## 8. Workflow Chain API

Workflow Chains let ESP route samples through sequences of Workflows. Expressions come in at two points: **transition rules** (should this sample move forward?) and **cross-Workflow data lookups** (what was the value set upstream?).

### 8.1 `is_node_selected(protocol=None, column=None, choices=None, include_failed=None)`

The standard transition rule. Pairs with a "Next Action" / "Next Workflow" / "Next Step" dropdown on the last Protocol.

```yaml
# In a Workflow Chain definition
My Chain:
  chain:
    X:
      to:
        Y:
          if: "{{ is_node_selected() }}"
        Z:
          if: "{{ is_node_selected() }}"
```

Given a single-select picklist value of `'Y'`, only the X → Y transition evaluates to `True`. Multi-select is supported too:

```python
{{ cell("Next Action", "Last Protocol") }}          # --> ['Y', 'Z']
{{ is_node_selected(choices=cell('Next Action', 'Last Protocol')) }}
# --> True for BOTH the X->Y and X->Z transitions
```

Pair `is_node_selected()` with `next_node_choices()` / `next_node_choices_ht()` to populate the dropdown itself:

```yaml
- Next Step:
    rule: dropdown
    dropdown: '{{ next_node_choices_ht() }}'
```

### 8.2 `chain_cell(protocol, column, nodes=None, hops=None, all_values=False)`

Fetch a value from **upstream in the Workflow Chain**, with strict provenance. Use this when you must guarantee the value came from a specific Chain Node, not just "any Workflow where this Entity appeared."

- `protocol` — upstream Protocol name (or list).
- `column` — the column.
- `nodes` — Chain Node name (or list), or `"anynode"`.
- `hops` — integer upstream hop count (`0` = current, `-1` = previous, ...), or `"anyhop"`.
- `all_values` — `True` returns all matching values as a list; `False` returns the most recent.

```python
# Node "My Node" visited three times upstream, loop values 'first', 'second', 'third'
{{ chain_cell("My Protocol", "My Column", "My Node", "anyhop", True) }}
# --> ['first', 'second', 'third']

{{ chain_cell("My Protocol", "My Column", "My Node", "anyhop", False) }}
# --> 'third'

{{ chain_cell("My Protocol", "My Column", "My Node", -1) }}    # --> 'third'
{{ chain_cell("My Protocol", "My Column", "My Node", -3) }}    # --> 'first'
```

**Constraint:** `chain_cell` only works when the source Entity in the upstream node is the same Entity, or has a direct parent-child ancestry to the target Entity.

A `chain_cell_ht` variant exists that takes Human-readable Text / fixed IDs — same signature otherwise.

### 8.3 `chain_info(hops='anyhop')`

Returns a dict of per-hop `ChainInfo` objects with properties: `hops`, `source_sample_uuid`, `source_sample_name`, `source_experiment_uuid`, `source_experiment_name`, `experiment_uuid`, `experiment_name`, `def_name`, `def_uuid`, `instance_name`, `instance_uuid`, `source_node_name`, `source_node_uuid`, `node_name`, `node_uuid`, `wf_name`, `wf_uuid`.

```python
{{ chain_info()[-1].wf_name }}                      # --> 'WF B'
{{ chain_info()[-1].node_name }}                    # --> 'Node B'
{{ chain_info()[-2].experiment_name }}              # --> 'My Experiment - A'
{{ chain_info()[-1].source_sample_name }}           # --> 'S2'
```

---

## 9. Protocol- and Worksheet-Level Helpers

### 9.1 `experiment_name()`, `experiment_uuid()`, `project_name()`, `row_count()`

```python
{{ experiment_name() }}             # --> 'Experiment 01'
{{ experiment_uuid() }}             # --> 'e6a1e079-dde1-...'
{{ project_name() }}                # --> 'Project 01'
{{ row_count() }}                   # --> 96
```

### 9.2 `sequence_value(sequence='lab7_sample_auto_id_seq', fmt='%d', format_style='old')`

Generate a formatted ID from a DB Sequence. Classic use: human-friendly sample IDs.

```python
{{ sequence_value('lab7_sample_auto_id_seq') }}             # --> '25'
{{ sequence_value('lab7_sample_auto_id_seq', 'ABC_%d') }}   # --> 'ABC_26'
{{ sequence_value('my_seq', 'ABC_{}', 'format') }}          # --> 'ABC_27'
{{ sequence_value('my_seq', 'ABC_{value}', 'format') }}     # --> 'ABC_28'
```

### 9.3 `tagged_mes_ref(tags)`

Generate a traceable cross-reference string to another column by tag list. Useful for ELN / MES-style references in reports.

```python
{{ tagged_mes_ref(['esp:illumina', 'esp:kit']) }}
# --> '1.1.1.1 Kit'
```


### 9.3 `cell()` and `chain_cell()`

- `cell()`- looks for values in the same protocol or workflow
- `chain_cell()` looks for values up the workflow chain

A quick decision tree:

1. Need a value from the **current Worksheet / current Workflow**? → `cell`.
2. Need the **most-recent-anywhere** value for this Entity, identified by **tags** rather than a specific column? → `tagged_value`.
3. Need a value with **guaranteed provenance from a specific upstream Workflow Chain Node**? → `chain_cell`.
4. Have an **arbitrary UUID** (not the row's own) and want a LIMS value for it? → `column_value_for_uuid`.
5. Need a **sample attribute** like `name`, `barcode`, `owner`, or a **custom field**? → `entity_value`.

---

## 10. Time / Quantity Helpers

```python
{{ hhmm_add('13:05', '01:05') }}        # --> '1410'
{{ hhmm_diff('13:05', '13:10') }}       # --> 300    (seconds)

# Pint-based Quantity
{{ Q_('35 ul') }}                       # --> 35 <Unit('microliter')>
{{ Q_(35, 'ul') }}                      # --> 35 <Unit('microliter')>
```

Note: `hhmm_add` is intentionally naïve about day wrap-around. Don't use it to add 2 hours to 23:00.

---


## 11. Language Restrictions — What You *Can't* Do

For security, the expression parser walks the syntax tree and rejects:

**Language features:**
`if`/`for`/`while`/`try`/`with` blocks, generator expressions (single-expression comprehensions are fine), `class` / `def`, decorators, `return`, assignment (`=`), explicit `assert` / `raise`, backticks, `from` / `import`, `global`.

**Banned built-ins:**
`__import__`, `reload`, `compile`, `eval`, `execfile`, `globals`, `locals`, `vars`, `callable`, `isinstance`, `issubclass`, `super`, `type`, `id`, `dir`, `delattr`, `setattr`, `getattr`, `hasattr`, `classmethod`, `property`, `staticmethod`, `KeyboardInterrupt`, `SystemExit`, `buffer`, `memoryview`, `file`, `open`, `input`, `raw_input`, `apply`, `intern`, `print`.

If you need one of those, write a custom `@expression` (see §14) or move the logic into an Invokable / Pipeline script.

---

## 12. Patterns and Idioms

Real expressions drawn from production code.

**Default an editable field to the most-recent upstream value.**
```yaml
- Sample Name:
    rule: text
    value: "{{ entity_value('Sample Name') }}"
```

**Grab a location element out of a JSON-encoded `location` column.**
```yaml
- Plate Barcode:
    rule: text
    value: "{{ seq_current_locations_with_barcode()[0].split(',')[-2] }}"
```

**Conditional data-link on a Workflow — pass a container name downstream.**
```yaml
KAPA Library Quant Ingest:
  Container: '{{ json_loads(column_value("Location", "SEQ Lab: KAPA ... Plate Setup"))[0][''name''] if column_value("Location", "SEQ Lab: KAPA ... Plate Setup") else ''All'' }}'
```

Note: inline `if` (conditional expressions) *is* allowed — only multi-statement `if` blocks are banned.

**Pipeline param pulled from the Sample.**
```yaml
- Sample:
    rule: string
    pipeline_param: true
    value: '{{ sample["name"] }}'
```

**Dropdown built from a workgroup, defaulting to the current user.**
```yaml
- Reviewer:
    rule: dropdown
    dropdown: '{{ workgroup_user_names("Library Review") }}'
    value: '{{ current_user(False) }}'
```

**Pick the minimum concentration from QC, for dilution math.**
```python
{{ min([float(x) for x in column_values('Concentration', 'QC')]) }}
```

**Auto-fill an ID using a sequence and format string.**
```python
{{ sequence_value('gtac_library_seq', 'LIB_{value:07d}', 'format') }}
```

---

## 13. Extending the Expression Language

When the built-ins aren't enough, users can contribute new expressions in `extensions/server/expressions.py` using the `@expression` decorator.

### Simple Callable

```python
from esp.extensions import expression

@expression
def quantile(array, quant):
    import numpy as np
    return np.percentile([float(x) for x in array], float(quant * 100))
```

After registration:
```python
{{ quantile(column_values('Concentration'), 0.5) }}
```

### Renamed / Scoped

```python
@expression(name='add2')
def myfunc(a, b):
    return int(a) + int(b)

# {{ add2(1, 2) }} --> 3
```

### Database-Backed (`APICall`)

For expressions that need the SQL session, the active user, or shared caching across rows of a Worksheet, subclass `APICall`:

```python
from lab7.expression import APICall
from lab7.extensions import expression

@expression(name="service_types")
class ServiceTypes(APICall):
    """Return a list of service type names, cached for this worksheet evaluation."""
    def api_func(self, names_only=True):
        key = '__service_type_list__{}'.format(names_only)
        if key not in self.cache:
            rows = query_service_types(params=['name'], agent=self.agent, session=self.session)
            self.cache[key] = [r['name'] for r in rows] if names_only else rows
        return self.cache[key]
```

On `APICall` subclasses:
- `self.ctx` — evaluation context (contains `sample`, `sample_sets`, `sample_set_index`, etc.).
- `self.session` — SQLAlchemy session.
- `self.agent` — active user.
- `self.cache` — dict shared across every Expression call in a single evaluation event. **Use it.** One production example dropped a 100-sample worksheet save from 30+ s to ~3 s just by adding caching to one expression.

---

## 14. Quick Reference — Alphabetical

| Expression | Returns | Purpose |
|---|---|---|
| `cell(col, proto=None, gen=0)` | str | Single LIMS cell value |
| `chain_cell(proto, col, nodes, hops, all_values)` | str / list | Upstream Chain value with provenance |
| `chain_info(hops='anyhop')` | dict | Workflow-Chain metadata |
| `column_values(col, proto=None)` | list[str] | All rows' values for a column |
| `column_value_for_uuid(uuid, col, proto, gen=0)` | str / list | LIMS value for an explicit UUID |
| `configured_ilmn_instruments(types=None)` | list | Known Illumina instruments |
| `container_path(loc, levels='*')` | str | Human-readable container path |
| `current_user(include_email=True)` | str | The current user |
| `entity_exists(name)` | bool | Does this Entity name exist? |
| `entity_generation(gen, ...)` | list[dict] / list[str] | Lineage fetch |
| `entity_parent_uuids(uuid)` | list[str] | Parent UUIDs |
| `entity_type_id()` / `entity_type_name()` | str | Entity-type identifiers |
| `entity_types(tags=None, namesonly=True)` | list | System's Entity Types |
| `entity_value(var, gen=0, ...)` | str / list | Entity field value |
| `experiment_name()` / `experiment_uuid()` | str | Current Experiment info |
| `formatted_location(loc)` | str | `'Plate X: A01'`-style label |
| `group_values(proto, col)` | list | Values within the current group |
| `hhmm_add(a, b)` / `hhmm_diff(a, b)` | str / int | HH:MM math |
| `ilmn_adapter_names(kit, inst=None, position='i7')` | list | Adapter names for a kit |
| `ilmn_adapter_seq(kit, name, ...)` | str | Adapter sequence |
| `ilmn_kits(types=..., include_custom=True)` | list | Kit catalog |
| `ilmn_kit_details(kit)` | dict | Kit metadata |
| `ilmn_instruments()` | list | Instrument type names |
| `is_node_selected(proto=None, col=None, choices=None, ...)` | bool | Chain transition rule |
| `location_name(loc)` / `location_slot(loc)` | str | Location fragments |
| `param(group, key)` / `params(group)` | str / dict | Param-Group access |
| `plate24() / plate96() / plate384() / plate1536()` | list[str] | Well labels |
| `plate_wells(rows, cols)` | list[str] | Custom-plate wells |
| `project_name()` | str | Current Project name |
| `Q_(value, units=None)` | Quantity | Construct a Pint quantity |
| `row_count()` | int | Rows in the active Protocol |
| `sequence_value(seq, fmt, style)` | str | DB sequence + format |
| `tagged_mes_ref(tags)` | str | MES-style column reference |
| `tagged_value(tags, gen=0, uuid=None)` | str / list | Column value by tags |
| `user_names(include_email=True)` | list[str] | All users |
| `value_grouped_by(proto, col, group_by)` | list[list] | Arbitrary grouping |
| `workgroup_user_names(workgroup=None)` | list[str] | Users in a Workgroup |

---

**Rule of thumb:** start from the simplest expression that works (`cell`, `entity_value`, `param`), reach for tag-based or chain-based versions only when you actually need the extra semantics, and push anything requiring imports, loops, or DB joins into a custom `@expression` or an Invokable.

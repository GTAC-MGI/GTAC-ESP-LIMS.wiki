# Custom Protocol Actions in L7|ESP — A Comprehensive Guide

Custom protocol actions let you run server-side Python whenever a worksheet
(protocol instance) reaches a defined state — a row completes, the whole sheet
completes, an approval lands, and so on. They are the primary mechanism for
"when X happens in the lab, do Y to the data model" without modifying ESP core.

This guide covers what they are, the decorator contract, the `rows`/`context`
objects, how to wire an action into a protocol, deployment, debugging, security,
and how to structure the code behind an action.

---

## 1. Where protocol actions fit among ESP extensions

ESP exposes several server-side extension points. In rough order of how often
they are used:

1. **Custom expressions** (`expressions.py`) — worksheet cell expressions.
2. **Invokables** (`invokables.py`) — custom REST endpoints under `/api/invoke/...`.
3. **Transition strategies** (`transition_strategies.py`) — decide which sample
   UUIDs move to the next workflow in a chain.
4. **Custom protocol actions** — the subject of this guide.
5. **Data source loaders** and **API callbacks** — least used; API callbacks
   are powerful but can introduce performance problems, so they are reserved for
   narrow cases.

A protocol action is a function decorated with `@protocol_action`. ESP calls it
when a protocol executes the action as a *consequence* of a *condition* you
configure on the protocol (covered in section 7).

In this GTAC codebase, protocol actions are defined alongside invokables in
`extensions/server/invokables.py`. The stock SDK layout also accepts a dedicated
file; either works because everything in `extensions/server` is auto-packaged.

---

## 2. The required imports

In `extensions/server/invokables.py` the relevant symbols come from
`lab7.extensions`:

```python
from lab7.extensions import (
    invokable,
    api_callback,
    protocol_action,
    preprocessor,
    ActionContext,
    ExtensionParameter,
)
import lab7.sample.api as sapi
```

`ActionContext` and `ExtensionParameter` are the two types you will reference
directly. `protocol_action` is the decorator.

---

## 3. The `@protocol_action` decorator

```python
@protocol_action(
    name="Sync Item Field",
    desc="Copies a LIMS value into an inventory item field.",
    parameters=[
        ExtensionParameter(
            name="prot_field",
            type_="string",
            label="Protocol Source Field",
            help="The ID of the protocol field to copy from",
        ),
        ExtensionParameter(
            name="item_field",
            type_="string",
            label="Item Target Field",
            help="The ID of the item field to copy into",
        ),
    ],
)
def sync_field_value_with_items(rows: list, context: ActionContext) -> list:
    ...
```

Decorator arguments:

| Argument     | Type                       | Notes                                                    |
|--------------|----------------------------|----------------------------------------------------------|
| `name`       | `str`                      | The action name. This is the string the protocol YAML references as a `consequence`. Make it unique and human-readable. |
| `desc`       | `str` (optional)           | Description shown in the UI.                             |
| `parameters` | `list[ExtensionParameter]` | Optional. The configurable inputs the action exposes.   |

`name` is the contract between the Python function and the protocol
configuration, so treat it as a stable public identifier. Renaming it will
break any protocol that references it as a consequence.

An action with no parameters is valid:

```python
@protocol_action(name="Copy Tags")
def copy_tags(rows: list, context: ActionContext) -> None:
    ...
```

---

## 4. `ExtensionParameter` reference

Each `ExtensionParameter` describes one input the lab admin fills in when they
attach the action to a protocol.

| Field      | Type   | Default  | Meaning                                                       |
|------------|--------|----------|---------------------------------------------------------------|
| `name`     | `str`  | required | Key used to read the value from `context.action["parameters"]`. |
| `type_`    | `str`  | `string` | One of `string`, `sample_type`, `sample_id`.                  |
| `label`    | `str`  | —        | UI label.                                                     |
| `default`  | any    | optional | Pre-filled value.                                             |
| `required` | `bool` | `True`   | Whether the admin must supply a value.                        |
| `help`     | `str`  | —        | Help/tooltip text.                                            |

> Not 100% certain: the SDK documents the `type_` set as exactly
> `string`, `sample_type`, and `sample_id`, and many real actions in this repo
> omit `type_` entirely (relying on the `string` default). If you need a type
> beyond those three, confirm against your installed SDK version before relying
> on it — the accepted set can vary between ESP releases.

---

## 5. The function signature: `rows` and `context`

Every protocol action has the same shape:

```python
def my_action(rows: list, context: ActionContext) -> list | None:
    ...
```

You do not get to change this signature — it is the fixed contract ESP invokes
against. All of your design freedom is in the helper code *behind* the action
(see section 9).

### 5.1 `rows`

`rows` is the list of worksheet rows the action applies to. The most useful row
methods seen in this codebase:

| Expression                | Returns                                                        |
|---------------------------|----------------------------------------------------------------|
| `row.sample`              | The sample associated with the row (object or name depending on context). |
| `row.get_value(field_id)` | The current value of a protocol column for that row.           |
| `row.get_field(field_id)` | The field object; `.value` is readable and assignable.         |

A defensive pattern this repo uses, because `row.sample` is not always an
object with a `.name`:

```python
sample_name = sample.name if hasattr(sample, "name") else str(sample)
```

### 5.2 `context` (an `ActionContext`)

`context` carries everything about the firing event. The full property set:

| Property                   | Description                                                      |
|----------------------------|------------------------------------------------------------------|
| `action`                   | The action object. `action["parameters"]` is the dict of values the admin configured, keyed by `ExtensionParameter.name`. |
| `action_name`              | Name of the action.                                              |
| `action_def`               | The action definition object.                                   |
| `agent`                    | The agent (user/resource) that triggered the event.             |
| `session`                  | The current SQLAlchemy database session.                        |
| `condition`                | The condition object that fired.                                |
| `protocol`                 | The protocol object.                                            |
| `sheet`                    | The worksheet object (`sheet.name`, `sheet.uuid`, ...).         |
| `sheet_env`                | The sheet environment object.                                   |
| `tab_idx`                  | The tab index.                                                  |
| `executed_actions`         | Actions already executed in this pass.                          |
| `initial_protocol_state` / `final_protocol_state` | Protocol state before/after.             |
| `initial_row_state` / `final_row_state`           | Row state before/after.                  |
| `protocol_started_active` / `protocol_ended_active` | Active-state flags before/after.       |
| `newly_completed_rows` / `newly_uncompleted_rows` | Rows that just (un)completed.            |
| `newly_approved_rows` / `newly_unapproved_rows`   | Rows that just (un)approved.             |
| `newly_failed_rows` / `newly_unfailed_rows`       | Rows that just (un)failed.               |

The `newly_*` collections are how you scope work to *what changed* rather than
re-processing the whole sheet on every event.

Read configured parameters like this:

```python
params = context.action["parameters"]
source_id = params["prot_field"]
target_id = params["item_field"]
```

Always pass `session=context.session` and `agent=context.agent` into every
`lab7.*.api` call. Using the action's own session keeps your writes inside the
same transaction ESP is managing, and using the action's agent keeps the audit
trail and permission checks correct.

---

## 6. Return value: audit-log entries

An action may return `None`, or a list of audit entries. The SDK form is a list
of `(message, action_type)` tuples, where the second element describes the
change for the provenance/audit trail:

```python
from lab7.resource.models import ResourceActionType

actions = []
for row in rows:
    old_value = getattr(row.sample, target_id)
    new_value = row.get_value(source_id)
    setattr(row.sample, target_id, new_value)
    actions.append((
        f"Updated `{target_id}` from `{old_value}` to `{new_value}`",
        ResourceActionType.property_change(target_id, old_value, new_value),
    ))
return actions
```

This repo aliases the return type as:

```python
ActionReturn = List[Tuple[str, Dict[str, Any]]]
```

> Not 100% certain on strictness: several actions in this codebase legitimately
> return `None` (their side effects are the point, e.g. tagging or container
> moves), and that is accepted. Returning the audit tuples is the documented way
> to contribute explicit entries to the provenance trail. If your action mutates
> entities, prefer returning the tuples so the change is visible in provenance;
> if it only calls other APIs that already record their own provenance, `None`
> is fine.

---

## 7. Wiring an action into a protocol (YAML)

Defining the Python function makes the action *available*. It does nothing until
a protocol is configured to fire it. In a protocol definition, this lives under
`meta.protocol_actions`. Each entry pairs **conditions** (when to fire) with
**consequences** (which action to run, and with what parameter values):

```yaml
'SEQ Lab: LabKey Check-In':
  meta:
    default_view: row
    protocol_actions:
      - conditions:
          - andOr: and
            condition: All rows completed
            parameters: {}
        consequences:
          - consequence: Synchronize Field Value to Entity
            parameters:
              source: 2D Barcode
              target: 2D Barcode
        description: ""
        id: 0
        name: Update Barcode to Entity
```

Key points:

- `consequence` is the **`name`** you gave to `@protocol_action` (or a built-in
  action name). That string match is the entire binding.
- `parameters` under the consequence are the values for your
  `ExtensionParameter`s, keyed by their `name`.
- `conditions` use `andOr` plus a `condition` (e.g. `All rows completed`) and
  combine into a boolean. When the combined condition is true, the consequences
  fire.
- `name`/`id`/`description` on the outer entry label this condition→consequence
  rule in the UI; they are not the action name.

> Not 100% certain: the `condition` strings (e.g. `All rows completed`) and many
> consequences are built-ins provided by ESP. The SDK documents authoring custom
> *consequences* via `@protocol_action`. I have not confirmed whether custom
> *conditions* can be authored the same way in your version — verify in the
> Builders UI / your SDK docs if you need a condition that is not in the stock
> list. The set of built-in conditions and consequences is also version-specific,
> so treat any list here as illustrative rather than exhaustive.

---

## 8. A complete worked example

This follows the project's header-comment-block convention and the batching
pattern used in the real CLE/SEQ actions.

```python
# ──────────────────────────────────────────────────────────────────────────
# Protocol Action: Sync Field Value to Entity  (TICKET-1234)
#
# Purpose:  When all rows in a worksheet complete, copy a worksheet column
#           value onto the underlying entity field (e.g. 2D Barcode).
# Inputs (ExtensionParameters):
#   - source : worksheet column ID to read from
#   - target : entity field ID to write to
# Returns:  list[(message, ResourceActionType)] audit entries (one per row).
# Wiring:   referenced as consequence "Sync Field Value to Entity" with a
#           condition of "All rows completed".
# ──────────────────────────────────────────────────────────────────────────
@protocol_action(
    name="Sync Field Value to Entity",
    desc="Copies a worksheet column value onto the row's entity field.",
    parameters=[
        ExtensionParameter("source", label="Source Column"),
        ExtensionParameter("target", label="Target Entity Field"),
    ],
)
def sync_field_value_to_entity(rows: list, context: ActionContext) -> list:
    from lab7.sample import api as sample_api
    from lab7.resource.models import ResourceActionType

    params = context.action["parameters"]
    source_id = params["source"]
    target_id = params["target"]

    # Batch-fetch once instead of querying per row (see section 9.2).
    row_info = [(row.sample, row.get_value(source_id)) for row in rows]
    sample_names = [
        (s.name if hasattr(s, "name") else str(s)) for s, _ in row_info
    ]
    samples = sample_api.query_samples(
        filters={"names": sample_names},
        session=context.session,
        agent=context.agent,
        return_dict=False,
    )
    by_name = {s.name: s for s in samples}

    audit: list = []
    for sample_ref, new_value in row_info:
        name = sample_ref.name if hasattr(sample_ref, "name") else str(sample_ref)
        sample = by_name.get(name)
        if sample is None:
            continue  # silently skip rows whose sample was not found

        field = sample.get_field(target_id)
        old_value = field.value
        field.value = new_value
        sample_api.update_sample(
            sample, session=context.session, agent=context.agent
        )
        audit.append((
            f"Set `{target_id}` from `{old_value}` to `{new_value}` "
            f"on `{name}` via `{context.action_name}`",
            ResourceActionType.property_change(target_id, old_value, new_value),
        ))
    return audit
```

---

## 9. Structuring the code behind an action

The action entry point has a fixed signature, so SOLID/GoF principles apply to
the helpers it delegates to, not to the entry point itself. A practical reading
for this codebase:

### 9.1 Single Responsibility / thin entry point

Keep the decorated function as a thin orchestrator: read parameters, gather row
data, delegate the real logic to small, independently testable helpers, collect
audit entries. The CLE positive-control action in this repo already does this —
it partitions rows into sets and then acts on each set, rather than branching
deeply inside one loop.

```python
@protocol_action(name="...")
def action(rows, context):
    work = _partition(rows, context)          # pure-ish, testable
    audit = _apply(work, context)             # does the writes
    return audit
```

### 9.2 Batch, don't loop the database

The dominant performance pitfall is querying inside the per-row loop. Collect
all names/UUIDs first, issue one `query_samples(filters={"names": [...]})`, and
build a lookup dict. This is the pattern the real actions use and it matters at
plate scale (96+ rows).

### 9.3 Open/Closed via small strategy helpers

If an action must handle several "control types" or modes, prefer a dispatch
map (`{mode: handler}`) over a growing `if/elif` chain. Adding a mode then means
adding a handler, not editing the dispatcher — a lightweight Strategy pattern
that stays consistent with how this codebase already organizes branching work.

### 9.4 Dependency direction

Import `lab7.*` APIs locally inside the function (as the repo does) rather than
at module top level when they are only needed for one action. This keeps module
import time low and avoids load-order surprises in the extension package.

### 9.5 Match existing conventions first

Where these principles conflict with the patterns already in
`invokables.py`, follow the existing patterns. Consistency across the GTAC
extensions is the higher priority; do not introduce new conventions or
architectural layers unless asked.

---

## 10. Deployment and registration

Files in `extensions/server` are auto-packaged into the `l7ext` Python package
at build time, and `invokables.py`, `expressions.py`, `transition_strategies.py`,
`api_callbacks.py`, and `dataloaders.py` are auto-loaded when that package
loads. So adding a `@protocol_action` to `invokables.py` is enough — no manual
entry-point wiring needed in the SDK layout.

Lifecycle commands:

- `make install` — copies source files into the runtime and hooks extensions.
  By default, only `make install` syncs your edited source into the runtime
  `content` tree.
- `make reload` — reloads the ESP service (web, logging, pipeline services)
  after the application is installed.
- After reload, open the **Extensions Applet** in ESP to confirm your extension
  loaded without import errors.

If you only edited the bound-and-loaded source and need the runtime to pick it
up, the install/reload cycle is what applies the change. The `data` volume
persists across container restarts; the bind-mounted `data/project` folder holds
your editable source.

---

## 11. Logging and debugging

Use the `l7 console` for interactive backend API testing. For an action, attach
a file logger and tail it:

```python
import logging, sys

file_handler = logging.FileHandler("/opt/l7esp/data/log/esp.log")
file_handler.setLevel(logging.DEBUG)
formatter = logging.Formatter(
    "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
file_handler.setFormatter(formatter)

logger = logging.getLogger("esp")
logger.setLevel(logging.DEBUG)
logger.addHandler(file_handler)

logger.debug("action fired")
```

Then, from inside the container:

```
tail -f -n 20 /opt/l7esp/data/log/esp.log
```

This repo also uses `structlog` (`logger = structlog.getLogger()`) and a
`setup_logger(name, path)` helper that writes per-action log files under
`/opt/l7esp/data/log/`. Match whichever the surrounding code uses.

---

## 12. Security considerations

Protocol actions run server-side, inside ESP's transaction, with the triggering
agent's identity and full `lab7.*` API access. Treat them as privileged code.

- **Authorization stays with the agent.** Always pass `agent=context.agent` (not
  a hard-coded admin/service agent) into API calls so ESP enforces the real
  user's permissions and the audit trail attributes the change correctly. Do not
  silently escalate privileges inside an action.
- **Trust the parameter contract, validate the values.** `context.action["parameters"]`
  values are configured by lab admins, but field IDs/values can still be wrong
  or stale. Validate that `source`/`target` fields exist before `getattr`/
  `setattr`, and never feed action parameters into `eval`, `exec`, f-string SQL,
  or shell commands.
- **No raw SQL string-building.** Use the parameterized `lab7.*` APIs and named
  queries (`run_named_query`) rather than interpolating row values into query
  strings — this is the injection boundary for an action.
- **Don't log secrets or PII.** Action logs land in plaintext under
  `/opt/l7esp/data/log/`. Log sample names/IDs and field names, not patient
  identifiers, credentials, or external API tokens. Pull secrets (e.g. LabKey,
  Firestore, BigQuery credentials) from the environment/secret store, never from
  worksheet values or source.
- **Fail closed and atomically.** An unhandled exception should abort the action
  rather than leaving the entity model half-updated. Because writes share
  `context.session`, partial work can be rolled back with the surrounding
  transaction — avoid committing mid-action unless you specifically intend a
  separate transaction (as the standalone invokables do).
- **External calls are a blast radius.** Actions that reach out to LabKey,
  Firestore, BigQuery, or Smartsheet can hang or fail. Add timeouts, handle
  errors, and consider whether a long external call belongs in a synchronous
  protocol action at all (it may block the worksheet) versus an invokable/queue.
- **Validate file/path inputs.** If an action reads a path derived from a field,
  constrain it to an expected directory; do not open arbitrary
  worksheet-supplied paths.
- **Idempotency limits damage.** Scope work to `context.newly_completed_rows`
  (etc.) and make re-runs safe, so a re-fired event or retry doesn't double-apply
  (e.g. double-decrement a quantity or add a duplicate tag).

---

## 13. Common pitfalls

- Querying the database inside the per-row loop instead of batching.
- Assuming `row.sample` is always an object with `.name` (it may be a string).
- Renaming the `@protocol_action` `name` and breaking the YAML `consequence`
  binding.
- Forgetting to pass `session`/`agent`, which detaches your writes from ESP's
  transaction and corrupts the audit trail.
- Committing mid-action when you meant to participate in ESP's transaction.
- Editing source but not running the install/reload cycle, then concluding the
  action "doesn't work."
- Expecting expressions that depend on a sample UUID to behave the same in
  Sample Protocols — they may not.

---

## 14. Quick reference

```python
from lab7.extensions import protocol_action, ActionContext, ExtensionParameter

@protocol_action(
    name="My Action",                          # <- referenced by YAML consequence
    desc="What it does.",
    parameters=[
        ExtensionParameter("field_id", label="Field", required=True,
                           help="...", type_="string"),
    ],
)
def my_action(rows: list, context: ActionContext) -> list | None:
    params  = context.action["parameters"]     # configured values
    agent   = context.agent                     # triggering user
    session = context.session                   # ESP's transaction
    # ... read rows via row.get_value(id) / row.sample / row.get_field(id).value
    # ... call lab7.*.api with session=session, agent=agent
    return None                                 # or [(msg, ResourceActionType...), ...]
```

YAML binding (`meta.protocol_actions[]`):

```yaml
- conditions:
    - andOr: and
      condition: All rows completed
      parameters: {}
  consequences:
    - consequence: My Action            # matches @protocol_action name
      parameters:
        field_id: Some Column
  name: Friendly rule label
  id: 0
```

Lifecycle: edit `extensions/server/invokables.py` → `make install` →
`make reload` → check the Extensions Applet → tail
`/opt/l7esp/data/log/esp.log`.


---

In `invokables.py`

```
@protocol_action(name='Append Field Value to Entity', parameters=[
    ExtensionParameter(
        name='source', type_='string', label='Source Field',
        help='The ID of the protocol field to copy from'
    ),
    ExtensionParameter(
        name='target', type_='string', label='Target Field',
        help='The ID of the custom entity field to append to'
    )
])
def append_field_values(rows, context):
    """
    Appends a LIMS value to a custom entity field. Value will be copied from the
    source row to the custom field of the row's entity for each row matching the
    configured conditions for the action.
    """
    from lab7.resource.models import ResourceActionType

    util.log_protocol_action(context)

    source_id = context.action['parameters']['source']
    target_id = context.action['parameters']['target']

    msg_template = (
        'Updated {} '.format(target_id) +
        'from {} to {} via protocol action ' +
        '{} of protocol {} in sheet {} ({})'.format(
            context.action_name,
            context.protocol.name,
            context.sheet.name,
            context.sheet.uuid
        )
    )
    actions = []
    for row in rows:
        field = row.sample.get_field(target_id)
        old_value = field.value
        new_value = row.get_value(source_id)
        temp = new_value
        if old_value is None:
            old_value = ''
        if new_value is None:
            new_value = ''
        updated_value = old_value + ' ' + new_value
        field.value = updated_value
        actions.append((
            msg_template.format(old_value, temp),
            ResourceActionType.property_change(target_id, old_value, temp)
        ))
    return actions
 ```

---

```
@protocol_action(name='Decrement Inventory Item', parameters=[
    ExtensionParameter(
        name='inventory_barcode', type_='string', label='Inventory Item Barcode Field',
        help='The field ID containing the barcode of the inventory item to be decremented'
    ),
    ExtensionParameter(
        name='decrement_amount', type_='string', label='Amount to Decrement Field',
        help='The field ID of containing the amount that the inventory item should be decremented by or numeric to decrement by'
    )
])
def decrement_inventory_item(rows, context: ActionContext):
    """
    Given the item barcode and qty to decrement, reduce the inventory item qty by the specified amount.
    """
    import lab7.inventory.api as iapi
    from lab7.resource.models import ResourceActionType
    from .expressions import is_number

    util.log_protocol_action(context)

    inventory_barcode_field = context.action.get('parameters', {}).get('inventory_barcode')
    decrement_amount_field = context.action.get('parameters', {}).get('decrement_amount')
    agent = context.agent
    session = context.session

    check = util.get_config(agent, session, 'genedx', 'inventory_barcode_check')
    if check is not False:

        totalQty = {}

        for row in rows:
            decrement_amount = int(decrement_amount_field) if is_number(
                decrement_amount_field) else row.get_value(decrement_amount_field)
            inventory_barcode = row.get_value(inventory_barcode_field)
            entity_group = 'All' if context.protocol.group == 'All' else row.get_value(
                context.protocol.group) if context.protocol.group else row.sample.name
            totalQty[entity_group] = {'barcode': inventory_barcode, 'amount': decrement_amount}
        msg_template = (
            f'Decremented {inventory_barcode_field}' +
            ' ({}) by quantity {} via protocol action ' +
            '{} of protocol {} in sheet {} ({})'.format(
                context.action_name,
                context.protocol.name,
                context.sheet.name,
                context.sheet.uuid
            )
        )
        actions = []

        for decrement in totalQty.values():
            items = iapi.query_items({'barcode': decrement.get('barcode')}, session=context.session,
                                     agent=context.agent, return_dict=False)
            if not items:
                raise Exception(f'Item with barcode {decrement.get("barcode")} not found')
            item = items[0]
            item = iapi.remove_qty_from_item(
                item.uuid,
                decrement.get('amount'),
                qty_note='Protocol Action Decrement from {} of protocol {} in sheet {} ({})'.format(
                    context.action_name,
                    context.protocol.name,
                    context.sheet.name,
                    context.sheet.uuid
                ),
                session=context.session,
                agent=context.agent
            )
            actions.append((
                msg_template.format(decrement.get('barcode'), decrement.get('amount')),
                ResourceActionType.property_change('qty', item.get('initial_qty'), item.get('result_qty'))
            ))

            util.notify_from_protocol_action(
                context, 'Decremented Inventory',
                f'Decremented {inventory_barcode_field} ({decrement.get("barcode")}) by {decrement.get("amount")}')

        return actions
```
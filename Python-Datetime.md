# Dates and Times in Python: A Practical Guide

A working reference for handling dates, times, and time zones in Python, plus best practices for storing them in databases. Examples target Python 3.11+ but **call out the Python 3.9 differences inline**, and the 3.9 box further down collects those gotchas in one place.

If the underlying ideas — instants vs. wall-clock time, UTC, time zones, DST, epoch time — are not already second nature, start with **Foundations** below. Almost every date/time bug is a concept error before it is a code error.

---

## Foundations: the concepts behind the code

Before any API, get these ideas straight. They are language-independent and they explain _why_ the code later looks the way it does.

### Two kinds of "time": instants vs. civil time

This is the single most important distinction, and everything else hangs off it.

- An **instant** (also: a moment, a point in time, a timestamp) is an unambiguous point on the universal timeline. The instant a rocket launched is the _same instant_ for an observer in Tokyo and one in Chicago — they would just describe it with different clock readings.
- **Civil time** (also: wall-clock time, local time, calendar time) is how humans label instants: a year, month, day, hour, and minute _in a particular place_. "3:00 PM on June 5th in Chicago" is civil time.

The bridge between them is a **time zone**. An instant plus a zone yields a civil time. But a civil time _by itself is ambiguous_ — "3:00 PM on June 5th" with no place could be any of dozens of different instants around the globe.

Hold onto this, because it is exactly the naive/aware split you will meet in code: an **aware** datetime is pinned to an instant; a **naive** datetime is just civil-time fields with no zone, so it does not identify a real moment at all.

### UTC: the world's reference time

**Coordinated Universal Time (UTC)** is the primary standard the world coordinates clocks against. It is best thought of not as "a time zone" but as _the reference point_ from which every time zone is defined as an offset.

- The acronym ordering ("UTC", not "CUT") is a deliberate compromise between English and French — worth knowing only so it does not look like a typo.
- For everyday purposes UTC and **GMT** name nearly the same thing, but they are not technically identical: UTC is the modern, precise standard maintained with atomic clocks (and leap seconds, below), while GMT is an older astronomical and zone term. Use "UTC" as the correct technical term.
- Crucially, **UTC never observes daylight saving and never changes its offset.** That stability is exactly why it is the right internal representation: store and compute in UTC and a whole class of bugs simply cannot occur.

### Time zones: offsets, and rules over time

A **time zone** is a region that agrees to use a common clock, expressed as an **offset** from UTC.

- Offsets are not all whole hours. India is UTC+05:30, Nepal UTC+05:45, and the full real-world range runs roughly UTC-12 to UTC+14.
- A bare offset like `-05:00` is a fact about _one_ instant. It does **not** tell you the zone, and it does not tell you what the offset will be next month.
- A **named time zone** is much more than an offset — it is a _set of rules over time_: which offset applies on which dates, including DST transitions and historical legal changes. `America/Chicago` is UTC-06:00 in winter and UTC-05:00 in summer; convert a timestamp from 1950 and it applies 1950's rules.

So **offset is not zone.** This is why, for a future appointment, storing only an offset (or only a UTC instant) can become wrong if a government later changes the rules — you need the named zone. (See section 9.)

Time zones are political and legal constructs. They are set by governments, change by legislation, and cannot be derived from longitude alone.

### The IANA time zone database

The canonical, machine-readable source of all those rules is the **IANA time zone database** — also called the _tz database_, _zoneinfo_, or historically the _Olson database_. Python's `zoneinfo` reads it.

- Names follow an `Area/Location` convention, usually `Continent/City`: `America/New_York`, `Europe/London`, `Asia/Tokyo`. The city is a representative label for the whole zone, not necessarily where you are.
- It encodes _historical_ rules too, so conversions for past dates are correct.
- Governments change rules several times a year, so the database is updated frequently. Systems must keep their copy current — this is why platforms without a system copy (notably Windows) need the `tzdata` package.

### Daylight Saving Time and its two hazards

Many regions shift clocks forward in spring and back in autumn. The consequence is that, in those zones, **local time is neither continuous nor unique:**

- **Spring forward** creates _non-existent_ wall-clock times. If clocks jump from 2:00 AM to 3:00 AM, the entire 2:00–2:59 AM range simply never happens that day.
- **Fall back** creates _ambiguous_ wall-clock times. If clocks fall from 2:00 AM to 1:00 AM, the 1:00–1:59 AM range happens _twice_ — once before the shift and once after. (This is what the `fold` attribute in section 5 disambiguates.)

The practical upshot: "add 24 hours of wall clock" is not the same as "add one day of real elapsed time" across a transition. UTC, having no DST, sidesteps all of this — another argument for the UTC core.

### Epoch (Unix) time

A very common machine representation of an **instant** is **epoch time** (a.k.a. Unix time, POSIX time): the count of seconds (or milliseconds/microseconds/ nanoseconds) elapsed since the **Unix epoch, `1970-01-01T00:00:00Z`**.

- It is a single number, inherently anchored to UTC and zone-independent — which makes it excellent for storage and interchange.
- By the common POSIX definition it ignores leap seconds, so it is not strictly a count of physical SI seconds across them, but it is the universal lingua franca of timestamps.
- **The "2038 problem":** a _signed 32-bit_ seconds counter overflows on 2038-01-19. Modern systems use 64-bit counters; this is also why MySQL's 32-bit `TIMESTAMP` type caps out in 2038 (section 10).

### Leap seconds

Earth's rotation is slightly irregular, so to keep UTC within about 0.9 seconds of astronomical time, timekeeping authorities occasionally insert a **leap second**.

- Most software — and POSIX time — pretends leap seconds do not exist, often "smearing" the adjustment across a day. Python's `datetime` does not model them.
- Practical guidance: do not rely on sub-second exactness across a leap second, and do not try to model them yourself.
- I'd flag this as a moving policy area: I recall an international decision (around 2022) to effectively retire the leap second by roughly 2035, but I'm not fully certain of the current status, so verify if it matters to you.

### Calendars and non-uniform units

Software almost universally uses the (proleptic) **Gregorian calendar**. The thing to internalize is that **time units are not uniform**: months are 28–31 days, years are 365 or 366, and with DST even "a day" is not always 24 hours of real time. That non-uniformity is exactly why a fixed **duration** (an exact span of seconds) and a **calendar offset** ("one month later") are different operations that need different tools (section 7).

### Two kinds of clock: wall vs. monotonic

- A **wall clock** reports the current civil time/instant, but it can jump — forward or backward — due to NTP corrections, manual changes, or DST. Use it to answer "what time is it?" and "when did this happen?"
- A **monotonic clock** only ever moves forward at a steady rate and has no connection to civil time. Use it to answer "how much time elapsed?" Measuring a duration with a wall clock is a classic bug (section 8).

### Precision and a standard text format

Time can be represented to second, millisecond, microsecond, or nanosecond precision. Choose deliberately and stay consistent across your application and database columns, or you will lose precision silently on a round trip.

When time must be written as **text** (logs, APIs, filenames), the international standard is **ISO 8601**, e.g. `2026-06-05T14:30:00+00:00` (or `...Z` for UTC). It is unambiguous and sorts chronologically as plain text. Details in section 6.

With those concepts in place, the rest of this guide is mostly about expressing them correctly in Python.

---

## Running on Python 3.9? Read this first

The good news: the most important modern tool, `zoneinfo`, **was added in 3.9**, so the core guidance in this guide holds. The differences that bite on 3.9:

- **No `datetime.UTC` alias.** That shortcut is 3.11+. Use `timezone.utc` everywhere (works back to 3.5). Every example here gives the `timezone.utc` form.
- **`fromisoformat()` is the limited parser.** In 3.7–3.10 it only accepts the exact format `isoformat()` emits and **rejects a trailing `Z`**. See section 6 for the portable workarounds (normalize `Z`, or use `dateutil`/a backport).
- **`utcnow()` is not deprecated yet** on 3.9 (deprecation landed in 3.12), so you will not see warnings — but it is still the wrong tool for the same reasons. Use `datetime.now(timezone.utc)`. See section 4.
- **`tzdata` on Windows.** `zoneinfo` still needs the `tzdata` package there.
- The Clock example in section 12 uses `typing.Protocol` (added in 3.8) and no `X | Y` union syntax, so it runs as-is on 3.9.

Security reality check, since you care about it: **Python 3.9 reached upstream end-of-life on October 31, 2025** (final release 3.9.25), so the Python Software Foundation issues no further security patches. The one common exception is **RHEL 9**, which ships 3.9 as its system interpreter and gets Red Hat-backported critical fixes for the platform lifecycle. If you are not on a distro that backports, an unpatched interpreter is itself an attack-surface concern, so treat the upgrade as a security task, not just a maintenance one. I'd verify your specific distro's support stance, since that determines whether you are actually receiving fixes.

---

## 1. The one rule that prevents most bugs

> **Store and compute in UTC. Convert to local time only at the edges (display and parsing of human input).**

Almost every date/time defect — off-by-one-hour bugs, sorting failures, double-counted events during daylight saving transitions — traces back to mixing time zones in the middle of a system. If you internalize nothing else, internalize the "UTC core, local edges" boundary.

There is one important exception, covered in section 9: **future civil events** (a meeting next March) must also store the intended IANA time zone, because the UTC offset for a future wall-clock time is not yet knowable if DST rules change.

---

## 2. The building blocks: the `datetime` module

The standard library `datetime` module gives you five core types:

|Type|Represents|Example|
|---|---|---|
|`date`|A calendar date, no time|`date(2026, 6, 5)`|
|`time`|A wall-clock time, no date|`time(14, 30)`|
|`datetime`|A date **and** time|`datetime(2026, 6, 5, 14, 30)`|
|`timedelta`|A duration / difference|`timedelta(days=3, hours=2)`|
|`tzinfo` / `timezone`|Time zone information|`timezone.utc`|

`timezone` is a concrete `tzinfo` subclass for fixed offsets. For real-world named zones with DST rules, use `zoneinfo.ZoneInfo` (section 5), not `timezone`.

A note on the confusing naming: `datetime.datetime` is a class inside the `datetime` module. The common import is `from datetime import datetime, timezone, timedelta`.

---

## 3. Naive vs. aware: the distinction everything hinges on

Every `datetime` (and `time`) object is one of two kinds:

- **Naive**: has no time zone (`tzinfo is None`). It is just six numbers (year, month, ... second). It does **not** identify a real moment in time — `2026-06-05 14:30` could be any of two dozen different instants depending on the zone you assume.
- **Aware**: carries `tzinfo`, so it pins down an exact instant.

```python
from datetime import datetime, timezone

naive = datetime(2026, 6, 5, 14, 30)
aware = datetime(2026, 6, 5, 14, 30, tzinfo=timezone.utc)

naive.tzinfo  # None
aware.tzinfo  # datetime.timezone.utc
```

**You cannot compare or subtract a naive and an aware datetime** — Python raises `TypeError`. This is a feature: it stops you from silently comparing apples to oranges. But it also means a stray naive datetime in an otherwise aware codebase becomes a latent crash (see section 11 on security: this commonly lands in token expiry checks).

Rule of thumb: **make every datetime aware as early as possible.** Treat naive datetimes as untrusted input that must be localized before use.

---

## 4. Getting the current time, correctly

Use `datetime.now(...)` with an explicit time zone. Never use `now()` with no argument for anything you will store or compare — that returns a _naive_ local datetime.

```python
from datetime import datetime, timezone

now_utc = datetime.now(timezone.utc)        # aware, UTC — do this
now_local = datetime.now()                  # naive local — avoid for storage
```

On Python 3.11+, `datetime.UTC` is a shorter alias for `timezone.utc`:

```python
from datetime import datetime, UTC          # 3.11+
now_utc = datetime.now(UTC)
```

### Deprecated: `utcnow()` and `utcfromtimestamp()`

`datetime.utcnow()` and `datetime.utcfromtimestamp()` were **deprecated in Python 3.12 and are scheduled for removal in 3.14.** The trap is that they return _naive_ datetimes that merely happen to hold UTC values — nothing on the object says so, so they get mistreated as local time downstream. Replace them:

```python
# Old (naive, deprecated)
datetime.utcnow()
datetime.utcfromtimestamp(ts)

# New (aware)
datetime.now(timezone.utc)
datetime.fromtimestamp(ts, tz=timezone.utc)
```

For maximum compatibility back to Python 3.9, prefer `timezone.utc` over `datetime.UTC` (the latter only exists in 3.11+).

**On Python 3.9 specifically:** `utcnow()` and `utcfromtimestamp()` are _not_ deprecated yet, so you will get no warning to nudge you off them. The naive-UTC trap is identical, though — adopt `datetime.now(timezone.utc)` and `datetime.fromtimestamp(ts, tz=timezone.utc)` now so the eventual jump to 3.12+ is a non-event.

### Epoch timestamps

```python
dt = datetime.now(timezone.utc)
epoch = dt.timestamp()                       # float POSIX seconds (UTC-anchored)
back = datetime.fromtimestamp(epoch, tz=timezone.utc)
```

**Gotcha:** calling `.timestamp()` on a _naive_ datetime assumes it is in the system local time zone. Another reason to keep datetimes aware.

---

## 5. Time zones with `zoneinfo`

Since **Python 3.9**, the standard library ships `zoneinfo`, which reads the IANA time zone database (the authoritative source of DST rules). This replaced the need for the third-party `pytz` library in most code.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

# Create an aware datetime in a named zone
dt = datetime(2026, 6, 5, 9, 30, tzinfo=ZoneInfo("America/Chicago"))

# Convert between zones with astimezone (returns a new object)
dt_utc = dt.astimezone(ZoneInfo("UTC"))
dt_tokyo = dt.astimezone(ZoneInfo("Asia/Tokyo"))
```

Two practical notes:

- **Windows has no system tz database.** Install the `tzdata` pip package (`pip install tzdata`) so `zoneinfo` has data to read. On Linux/macOS it usually uses the OS copy.
- **Pre-3.9**, use `dateutil.tz` (`from dateutil import tz; tz.gettz(...)`) or the legacy `pytz`. If you are on `pytz`, remember its non-standard `localize()`/`normalize()` API — do not attach a `pytz` zone via the `tzinfo=` constructor argument, which produces wrong offsets. `zoneinfo` does not have this footgun.

### DST and the `fold` attribute

When clocks fall back, a wall-clock time occurs twice (e.g., 1:30 AM happens before and after the rollback). PEP 495 (Python 3.6+) added the `fold` attribute to disambiguate: `fold=0` is the first occurrence, `fold=1` the second. `zoneinfo` honors it. You rarely set this by hand, but it explains why a single local time can map to two different UTC instants.

---

## 6. Parsing and formatting

### ISO 8601 — the format to prefer

ISO 8601 (`2026-06-05T14:30:00+00:00`) is unambiguous, sorts lexicographically in chronological order when zero-padded, and is the right choice for serialization, APIs, logs, and text storage.

```python
dt = datetime(2026, 6, 5, 14, 30, tzinfo=timezone.utc)
dt.isoformat()        # '2026-06-05T14:30:00+00:00'
```

`datetime.fromisoformat()` parses it back. **This is the part where the Python version matters most:**

- In 3.7–3.10, `fromisoformat()` only accepted the narrow format that `isoformat()` produces, and notably **rejected a trailing `Z`**.
- In **3.11+**, it was expanded to parse almost the entire ISO 8601 spec, including `Z` for UTC.

```python
# 3.11+: works directly
datetime.fromisoformat("2026-06-05T14:30:00Z")

# Portable across 3.7+: normalize Z to +00:00 first
s = "2026-06-05T14:30:00Z"
datetime.fromisoformat(s.replace("Z", "+00:00"))
```

If you need to parse the full spec on older Pythons, the `backports-datetime-fromisoformat` package patches in the 3.11 behavior. For very high-volume parsing, the C-based `ciso8601` is much faster, though on 3.11+ the stdlib closed most of the gap.

**On Python 3.9 specifically:** the `.replace("Z", "+00:00")` trick is mandatory — the bare `Z` will raise `ValueError`. Beyond `Z`, the 3.9 parser is genuinely picky: it wants exactly the shape `isoformat()` emits, so inputs with no separators (`20260605T143000`), odd fractional-second digit counts, or other valid-but-unusual ISO variants will also fail. If your inputs are anything other than your own `isoformat()` output, the robust options on 3.9 are:

```python
# Option A: dateutil's strict ISO parser (handles the full spec, returns aware
# datetimes when an offset is present). Good general choice on 3.9.
from dateutil.parser import isoparse
dt = isoparse("2026-06-05T14:30:00Z")        # aware, UTC

# Option B: monkeypatch in the 3.11 behavior, then use the stdlib as on 3.11+
from backports.datetime_fromisoformat import MonkeyPatch
MonkeyPatch.patch_fromisoformat()
datetime.fromisoformat("2026-06-05T14:30:00Z")
```

Prefer `dateutil.parser.isoparse` over the general `dateutil.parser.parse`: the former is strict-ISO and predictable, while the latter is lenient and will guess at ambiguous formats — exactly the behavior you do not want on untrusted input (see section 11).

### `strptime` / `strftime` for non-ISO formats

For arbitrary human formats, use `strptime` (parse) and `strftime` (format) with directive strings:

```python
dt = datetime.strptime("06/05/2026 2:30 PM", "%m/%d/%Y %I:%M %p")
dt.strftime("%Y-%m-%d %H:%M")     # '2026-06-05 14:30'
```

`strptime` produces a **naive** datetime unless the format includes an offset (`%z`). Localize it immediately. Be aware `strptime` is locale-sensitive for names like `%b` (month) and `%a` (weekday).

---

## 7. Arithmetic: durations vs. calendar offsets

`timedelta` represents an exact duration (days, seconds, microseconds — note it has **no** months or years, because those are not fixed-length).

```python
from datetime import timedelta
deadline = datetime.now(timezone.utc) + timedelta(days=7)
elapsed = later - earlier            # subtracting two datetimes -> timedelta
```

There are two genuinely different operations people conflate, and the distinction causes DST bugs:

1. **Physical/elapsed time** ("90 seconds from this instant"): always correct if you do the arithmetic in UTC, because UTC has no DST jumps.
2. **Calendar/civil offset** ("9 AM tomorrow, same wall-clock time"): you want the local wall time, even though that may be more or fewer than 24 physical hours across a DST boundary.

Here is the subtle part, and I want to be precise about my confidence: adding a `timedelta` to an **aware** datetime operates on the naive wall-clock fields while keeping the same `tzinfo` object, and the actual UTC offset is resolved lazily. The upshot is that `aware_dt + timedelta(days=1)` can land on a wall-clock time whose real offset differs from where you started, which is usually _not_ what you want if you meant "exactly 24 hours later." The reliably safe patterns:

```python
# Exactly N physical hours/seconds later: do it in UTC
start = local_dt.astimezone(timezone.utc)
result = (start + timedelta(hours=24)).astimezone(local_dt.tzinfo)

# "Same wall time tomorrow": calendar arithmetic in the local zone,
# then re-resolve the offset
from zoneinfo import ZoneInfo
tz = ZoneInfo("America/Chicago")
local = datetime(2026, 3, 7, 9, 0, tzinfo=tz)
naive_next = (local.replace(tzinfo=None) + timedelta(days=1))
tomorrow = naive_next.replace(tzinfo=tz)   # offset recomputed for the new date
```

For month/year arithmetic, `timedelta` cannot help. Use `dateutil.relativedelta`:

```python
from dateutil.relativedelta import relativedelta
next_month = some_dt + relativedelta(months=1)   # handles varying month lengths
```

I'd flag the DST-arithmetic mechanics as the single trickiest corner of Python datetimes; if a calculation crosses a transition and correctness matters, write a test that pins a date on a known DST boundary rather than trusting intuition.

---

## 8. Measuring durations: use a monotonic clock

For timing code, timeouts, or rate-limit windows _within a process_, do **not** use `datetime.now()` or `time.time()`. The wall clock can jump backward or forward (NTP corrections, manual changes, leap-second smearing), which can make an elapsed interval go negative or skip ahead. Use a monotonic clock, which only ever increases:

```python
import time

start = time.monotonic()          # seconds, only for measuring intervals
# ... work ...
elapsed = time.monotonic() - start

# Higher resolution for benchmarking:
t0 = time.perf_counter()
```

Wall-clock time (`datetime.now(timezone.utc)`) is the right choice for _absolute_ points you store or display (created-at, an expiry instant). Monotonic time is the right choice for _measuring how long something took_. They are not interchangeable.

---

## 9. Common pitfalls

- **Naive datetime sneaking in.** A library or `strptime` returns naive; it then fails a comparison against aware datetimes. Localize at every boundary.
- **Storing local time.** Loses information and breaks sorting across zones and DST. Store UTC.
- **Assuming offset == zone.** `-05:00` does not tell you whether DST applies next month. For future civil events, store the **IANA name** (`"America/Chicago"`), not just the offset.
- **`date.today()` / `datetime.now()` with no tz.** Both naive; both depend on the server's local zone, which differs between dev and prod.
- **Sorting non-zero-padded or mixed-format strings.** Lexicographic sort only equals chronological sort for fixed-width ISO 8601 in a single zone (ideally UTC with `Z` or `+00:00`).
- **Leap seconds and "60th second."** Python's `datetime` does not model leap seconds; POSIX time ignores them. Rarely an issue, but do not rely on sub-second exactness across them.

---

## 10. Storing dates and times in databases

The golden rule restated for storage: **persist UTC, in an unambiguous type or format, and convert at read/display time.**

### 10.1 PostgreSQL — use `timestamptz`

PostgreSQL has two types, and the names mislead people:

- `timestamptz` (`timestamp with time zone`): **does not store a time zone.** It converts the input to UTC on write (using the session `TimeZone`) and converts back to the session zone on read. Internally it is a UTC instant. **This is the type you almost always want.**
- `timestamp` (`timestamp without time zone`): stores the literal wall-clock fields with no conversion and no zone. Use only when you genuinely mean "a wall time with no instant," which is rare.

Practical setup: store `timestamptz`, and set the connection's session time zone to UTC so behavior is predictable regardless of server locale.

---

### 10.2 BigQuery

A short, correct-by-default guide. The whole problem reduces to two decisions: _which BigQuery type_ and _make the Python value timezone-aware at creation_.

#### TL;DR

- Store instants as **`TIMESTAMP`** (absolute, UTC). Generate them with `datetime.datetime.now(datetime.timezone.utc)` — never `datetime.utcnow()`.
- Choose the column type deliberately: `TIMESTAMP` (absolute instant, UTC) vs `DATETIME` (wall-clock, no zone).
- Define the schema **explicitly**. Do not autodetect timestamp columns.
- Convert to a local zone only at _display_ time, never at _storage_ time.

#### 1. Know the column type

|BigQuery type|Meaning|Correct Python representation|
|---|---|---|
|`TIMESTAMP`|An absolute instant, stored internally as UTC, microsecond precision|tz-aware `datetime` (UTC)|
|`DATETIME`|Civil / wall-clock date+time, **no** zone|naive `datetime`|
|`DATE`|Calendar date|`datetime.date`|
|`TIME`|Time of day|`datetime.time`|

Most event/audit columns want `TIMESTAMP`. Reach for `DATETIME` only when the value is genuinely a wall-clock reading with no zone meaning.

#### 2. Generate the value correctly (the footgun)

```python
import datetime

# CORRECT — timezone-aware, unambiguous
ts = datetime.datetime.now(datetime.timezone.utc)

# WRONG — naive, and deprecated since Python 3.12
ts = datetime.datetime.utcnow()

# WRONG — naive, silently uses the host's local zone
ts = datetime.datetime.now()
```

A naive datetime carries no zone. The BigQuery client treats a naive value bound to a `TIMESTAMP` column as if it were already UTC. On a Central-time host, every stored instant is then silently off by 5–6 hours. Make the value aware at creation and the ambiguity is gone.

#### 3. Writing methods

#### a) `load_table_from_json` (dict path)

JSON has no datetime type, so serialize to an RFC 3339 string with `.isoformat()`:

```python
import datetime
from google.cloud import bigquery

client = bigquery.Client()  # Application Default Credentials

schema = [
    bigquery.SchemaField("esp_id", "STRING", mode="REQUIRED"),
    bigquery.SchemaField("event_time", "TIMESTAMP", mode="REQUIRED"),
]
job_config = bigquery.LoadJobConfig(
    schema=schema,  # explicit — do not autodetect
    write_disposition=bigquery.WriteDisposition.WRITE_APPEND,
)

rows = [
    {
        "esp_id": "GTAC-0001",
        "event_time": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        # -> "2026-06-10T18:30:00.123456+00:00"
    }
]

job = client.load_table_from_json(rows, table_id, job_config=job_config)
job.result()
```

`isoformat()` emits `+00:00`; BigQuery also accepts a trailing `Z`. Both are valid.

#### b) `load_table_from_dataframe` (pandas / Polars path)

The column **dtype** decides the target type:

- `datetime64[ns, UTC]` (tz-aware) → `TIMESTAMP`
- `datetime64[us]` / `datetime64[ns]` (naive) → `DATETIME`

```python
import pandas as pd

df["event_time"] = pd.to_datetime(df["event_time"], utc=True)  # -> TIMESTAMP
```

Your existing pattern in `firestore_to_parquet.py` — `.dt.tz_localize(None).astype('datetime64[us]')` — deliberately produces _naive microsecond_ values, which map to `DATETIME`. The `[us]` cast also sidesteps the nanosecond-precision conversion warning, since BigQuery's resolution is microseconds. That is correct **only if those columns are meant to be wall-clock `DATETIME`**. If any of them are actually absolute instants, they should be tz-aware UTC → `TIMESTAMP` instead.

> Uncertainty flag: I can't see the declared types of those specific columns (`date`, `analysis_date`, `top_up_date`, `dt_date`) from here, so I can't confirm whether `DATETIME` is the intended target. Worth a one-time check against the table schema.

#### c) Streaming inserts and DML parameters

- `insert_rows_json`: pass an RFC 3339 string (Unix epoch seconds as a float is also accepted, but the string is clearer and less error-prone).
- Parameterized DML/queries: pass the aware datetime object directly via `bigquery.ScalarQueryParameter("ts", "TIMESTAMP", aware_dt)`. Never f-string a timestamp into SQL.

#### 4. A small, single-purpose normalizer

One pure function, one job: take whatever upstream hands you and return a canonical aware-UTC RFC 3339 string. This is a Single-Responsibility seam, not a class hierarchy — a Strategy/adapter only earns its place if a single writer later has to target multiple column types.

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo


def to_bq_timestamp(value: datetime | str, assume_tz: str = "UTC") -> str:
    """Normalize a datetime or ISO string to an aware-UTC RFC 3339 string.

    Naive inputs are interpreted as ``assume_tz`` — explicitly, never silently.
    Unparseable input raises rather than guessing.
    """
    dt = datetime.fromisoformat(value) if isinstance(value, str) else value
    if dt.tzinfo is None:
        dt = dt.replace(tzinfo=ZoneInfo(assume_tz))
    return dt.astimezone(timezone.utc).isoformat()
```

> Note: `datetime.fromisoformat` parses a trailing `Z` only on Python 3.11+. On your stack that is fine; on older runtimes, strip/replace `Z` first.

#### Security concerns

- **Schema injection / type confusion**: always pass an explicit `schema`. Autodetect can infer a timestamp string as `STRING`, or a malformed value can shift inferred types across loads, corrupting downstream queries. The explicit schema is the enforcement chokepoint — the same chokepoint principle you apply on the BigQuery write layer generally.
- **SQL injection**: never interpolate a timestamp into a query string; bind it with `ScalarQueryParameter`.
- **Input validation**: validate/parse untrusted timestamps before write (via the normalizer above or Pydantic). Reject ambiguous values instead of coercing them, so a bad upstream value can't silently land as the wrong instant.
- **Credentials**: prefer Application Default Credentials over JSON key files; scope the service account to `roles/bigquery.dataEditor` on the target dataset only.
- **Adjacent PHI**: in the clinical/genomic context, keep identifiers out of any free-form fields written alongside the timestamp.

---

### 10.3 SQLite — no native type

SQLite has dynamic typing and **no dedicated date/time type.** You choose a representation:

- **ISO 8601 TEXT** (`'2026-06-05T14:30:00+00:00'`): human-readable, and sorts chronologically as text _if_ you keep a single fixed-width format in UTC. Works with SQLite's built-in `date()`/`datetime()`/`strftime()` functions. Good default.
- **INTEGER Unix epoch** (seconds): compact, trivially sortable and comparable, zone-free by definition. Good for high volume or when you only need instants.
- **REAL Julian day**: supported by SQLite functions but rarely the most readable choice.

Store UTC regardless of representation.

### 10.4 SQLAlchemy and ORMs

Map to a timezone-aware column and let the dialect pick the backend type:

```python
from sqlalchemy import Column, DateTime

created_at = Column(DateTime(timezone=True), nullable=False)
```

On PostgreSQL, `DateTime(timezone=True)` maps to `timestamptz`. Whether you read back _aware_ Python datetimes depends on the **driver** (psycopg, asyncpg, etc.) and configuration — I'd confirm this in your stack rather than assume, because some drivers historically returned naive objects or applied the session zone. A robust pattern is to set the DB session to UTC and assert/normalize awareness in the application layer.

### 10.5 Indexing, sorting, and range queries

- Native types (`timestamptz`, `DATETIME`) and fixed-width ISO 8601 UTC text both support B-tree indexes and `BETWEEN`/`<`/`>` range scans efficiently.
- For "events in a user's local day," compute the UTC bounds of that local day in the application and query the stored UTC column by range, rather than converting every stored row at query time (which prevents index use).

### 10.6 When you must keep the local zone

For a **future scheduled civil time** (an appointment, a recurring 9 AM reminder), storing UTC alone is insufficient: if the region changes its DST rules before the event, your stored UTC instant will be wrong relative to the user's intended wall time. Store **both**: the intended local datetime (or the UTC computed under current rules) **and** the IANA zone name in a separate column, then recompute the instant as needed.

---

## 11. Security concerns

Dates and times intersect security in a few concrete ways:

- **SQL injection via interpolated date strings.** Never build SQL by formatting a datetime (or a user-supplied date string) into the query text. Use parameterized queries / bound parameters so the value is sent as data, not code.
    
    ```python
    # Unsafe: string interpolation
    cur.execute(f"SELECT * FROM events WHERE ts > '{user_date}'")
    # Safe: bound parameter
    cur.execute("SELECT * FROM events WHERE ts > %s", (parsed_dt,))
    ```
    
- **Untrusted input parsing.** Parse attacker-controlled strings with strict, fail-closed parsers. `datetime.fromisoformat()` and `strptime()` raise `ValueError` on bad input — catch it and reject, never fall back to "now" or a default silently. Avoid feeding untrusted strings to lenient natural-language parsers; I'd also flag that some regex-heavy third-party parsers have had pathological-input (ReDoS-style) slowdowns reported over the years, so validate length and shape before parsing if the source is hostile. Treat that as a reason to prefer strict ISO parsing for untrusted input.
    
- **Token/session expiry comparisons.** Compare only aware datetimes. A naive vs. aware comparison raises `TypeError`, which in an auth code path can become a crash or, worse, a mishandled exception that fails open. Establish expiry as `datetime.now(timezone.utc) >= token_expiry_utc` with both sides aware.
    
- **Wall-clock manipulation for interval checks.** If a security decision depends on "at least N seconds have passed" _within a process_ (throttling, lockout backoff), measure with `time.monotonic()` so an attacker or a clock adjustment cannot rewind the wall clock to bypass the window. Use wall-clock UTC only for absolute expiry instants.
    
- **Consistent UTC in logs.** Emit log timestamps in UTC ISO 8601. Mixed local zones across hosts make incident correlation and forensic timelines unreliable.
    

---

## 12. A modular, testable clock abstraction

Code that calls `datetime.now()` directly is hard to test (you end up monkeypatching the standard library) and violates the Dependency Inversion Principle by depending on a concrete source of "now." Inject the clock instead. This is the Strategy pattern applied to time, and it keeps each implementation single-responsibility.

```python
from __future__ import annotations
from datetime import datetime, timezone
from typing import Protocol


class Clock(Protocol):
    """Abstraction over 'the current instant'. Implementations must return
    timezone-aware UTC datetimes (the invariant the rest of the system relies on)."""
    def now(self) -> datetime: ...


class SystemClock:
    """Production clock backed by the OS wall clock, always UTC-aware."""
    def now(self) -> datetime:
        return datetime.now(timezone.utc)


class FixedClock:
    """Deterministic clock for tests; no monkeypatching required."""
    def __init__(self, fixed: datetime) -> None:
        if fixed.tzinfo is None:
            raise ValueError("FixedClock requires an aware datetime")
        self._fixed = fixed.astimezone(timezone.utc)

    def now(self) -> datetime:
        return self._fixed


def is_token_expired(expiry_utc: datetime, clock: Clock) -> bool:
    """Pure decision function: depends on the Clock abstraction, not a global.
    Both operands are aware, so the comparison can never raise TypeError."""
    if expiry_utc.tzinfo is None:
        raise ValueError("expiry must be timezone-aware")
    return clock.now() >= expiry_utc
```

Why this satisfies the principles you care about:

- **Dependency Inversion / Strategy:** business logic depends on the `Clock` protocol, not on `datetime.now`. Swap `SystemClock` for `FixedClock` in tests.
- **Single Responsibility:** each clock does exactly one thing; `is_token_expired` only decides, it does not source time.
- **Open/Closed:** add a `MonotonicClock` or a NTP-checked clock without touching callers.
- **Functional leanings:** `is_token_expired` is a pure function of its inputs — no hidden global state, trivially testable.

Security note on this code: the `tzinfo is None` guards enforce the "aware-only" invariant at construction and decision time, which is what prevents the fail-open / `TypeError` expiry bug described in section 11.

---

## 13. Library landscape

- **Standard library (`datetime` + `zoneinfo`)**: the right default on 3.9+. Covers the large majority of needs without dependencies.
- **`dateutil`**: `relativedelta` for month/year arithmetic, a flexible (lenient) parser, and `tz` helpers. Use the parser cautiously on untrusted input.
- **`arrow` / `pendulum`**: friendlier APIs over the stdlib (chaining, humanized output, easier zone handling). Convenience, not new capability.
- **`whenever`**: a newer library focused on type-safe, DST-safe datetimes by making the naive/aware distinction explicit in the type system. I'd flag that its API has been evolving, so check the current docs before adopting — I'm not fully certain the surface I'd describe from memory matches the latest release.

For most applications, stdlib + `zoneinfo` (plus `dateutil` for calendar math) is the pragmatic, dependency-light choice.

---

## 14. Quick reference

```python
from datetime import datetime, timezone, timedelta   # 3.9-safe imports
# from datetime import UTC                             # add on 3.11+ only
from zoneinfo import ZoneInfo                          # stdlib since 3.9

# Now, aware UTC
datetime.now(timezone.utc)                 # use this on 3.9
# datetime.now(UTC)                        # 3.11+ shorthand

# Convert zones
dt.astimezone(ZoneInfo("Asia/Tokyo"))

# Serialize / parse
dt.isoformat()                             # '...T...+00:00'
datetime.fromisoformat(s.replace("Z", "+00:00"))   # required on 3.9 (no bare Z)
# datetime.fromisoformat(s)                # 3.11+ handles 'Z' directly
# from dateutil.parser import isoparse; isoparse(s)  # robust full-ISO on 3.9

# Epoch
dt.timestamp()
datetime.fromtimestamp(ts, tz=timezone.utc)

# Durations vs measuring
deadline = datetime.now(timezone.utc) + timedelta(minutes=15)
import time; t0 = time.monotonic(); ...; elapsed = time.monotonic() - t0
```

|Backend|Recommended storage|Note|
|---|---|---|
|PostgreSQL|`timestamptz`|Stores UTC instant; converts on I/O|
|MySQL|UTC in `DATETIME` (or `TIMESTAMP` if in range)|`TIMESTAMP` capped at 2038|
|SQLite|ISO 8601 UTC `TEXT` or epoch `INTEGER`|No native type|
|Future civil events|UTC + IANA zone name|Offset alone is insufficient|
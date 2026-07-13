# datetime

Dates, times, timezones, and durations. Parsing, formatting, arithmetic. Standard library.

## Basic types

```python
from datetime import datetime, date, time, timedelta, timezone

# Now (timezone-aware preferred)
now = datetime.now(timezone.utc)
# datetime(2025, 7, 8, 14, 30, 0, 123456, tzinfo=timezone.utc)

# Naive (no timezone — avoid)
now_naive = datetime.now()
```

Always use timezone-aware datetimes. Naive datetimes are a bug waiting to happen when your code runs in a different timezone.

## Construction and parsing

```python
# From components
dt = datetime(2025, 7, 8, 14, 30, 0, tzinfo=timezone.utc)
d = date(2025, 7, 8)

# From ISO format
datetime.fromisoformat("2025-07-08T14:30:00+00:00")
datetime.fromisoformat("2025-07-08")  # date only → midnight

# From timestamp (seconds since epoch)
datetime.fromtimestamp(1751443200, tz=timezone.utc)

# From custom format
datetime.strptime("08/Jul/2025:14:30:00 +0000", "%d/%b/%Y:%H:%M:%S %z")
```

## Formatting

```python
# Built-in formats
dt.isoformat()       # "2025-07-08T14:30:00+00:00"
dt.strftime("%Y-%m-%d %H:%M:%S")  # "2025-07-08 14:30:00"

# Common format codes
# %Y = 4-digit year, %m = month, %d = day
# %H = hour (24), %M = minute, %S = second
# %f = microseconds, %z = UTC offset
# %a = weekday abbrev, %b = month abbrev

# Unix timestamp
dt.timestamp()  # 1751443200.0 (float)
int(dt.timestamp())  # 1751443200 (int, for APIs that expect integer seconds)
```

## Arithmetic with timedelta

```python
# Duration
delta = timedelta(days=1, hours=2, minutes=30)
dt + delta       # next day, 2.5 hours later
dt - delta       # previous day

# Time between
elapsed = dt2 - dt1   # timedelta
elapsed.total_seconds()  # 9000.0
elapsed.days           # 0 (days component only)

# Common durations
timedelta(days=7)     # one week
timedelta(hours=1)    # one hour
timedelta(seconds=30) # thirty seconds
```

## Timezone handling

```python
from datetime import timezone, timedelta

# UTC
utc = timezone.utc

# Fixed offset
nzst = timezone(timedelta(hours=12))  # NZ Standard

# Convert between timezones
utc_time = datetime.now(timezone.utc)
nz_time = utc_time.astimezone(nzst)

# ZoneInfo (Python 3.9+) — IANA timezone database
from zoneinfo import ZoneInfo
akl = ZoneInfo("Pacific/Auckland")
dt.astimezone(akl)  # handles DST automatically
```

Prefer `ZoneInfo` over fixed offsets. It handles daylight saving transitions correctly. `timezone(timedelta(hours=5))` is always UTC+5 — it doesn't know about DST.

## Common patterns

```python
# "30 days ago"
thirty_days = datetime.now(timezone.utc) - timedelta(days=30)

# Start of day
start = datetime.combine(date.today(), time.min, tzinfo=timezone.utc)

# File-safe timestamp
datetime.now().strftime("%Y%m%d_%H%M%S")  # "20250708_143000"
```

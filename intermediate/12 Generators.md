# Generators

Functions that `yield`. Compose small generators into pipelines — the Beazley pattern. Memory O(1), one record in flight at a time. Uses `re` for log parsing ([[stdlib/46 re]]).

## yield basics

`yield` pauses the function. `next()` resumes from where it stopped.

```python
def squares_gen(n: int):
    for i in range(n):
        yield i ** 2

g = squares_gen(1_000_000_000)  # instant — no work done
next(g)  # 0
next(g)  # 1
```

## Generator pipelines

Each stage is a tiny generator. None of them execute until a consumer pulls values through.

```python
import re

LOG_PATTERN = re.compile(r'(\S+) \S+ \S+ \[.*?\] "(\S+) (\S+) \S+" (\d+) (\d+)')

def read_logs(lines: list[str]):
    for line in lines:
        yield line

def parse_logs(lines):
    for line in lines:
        m = LOG_PATTERN.match(line)
        if m:
            yield m.group(1), m.group(2), m.group(3), int(m.group(4)), int(m.group(5))

def filter_status(entries, code: int):
    for ip, method, path, status, bytes_sent in entries:
        if status == code:
            yield ip, method, path, status, bytes_sent

def bytes_by_ip(entries):
    for ip, _, _, _, bytes_sent in entries:
        yield ip, bytes_sent
```

## Composition

Nothing executes until consumed. `sum()` pulls values through the entire chain one line at a time.

```python
lines = read_logs(LOG_DATA)          # generator — no work
entries = parse_logs(lines)           # generator — no work
ok_200s = filter_status(entries, 200) # generator — no work
per_ip = bytes_by_ip(ok_200s)         # generator — no work

total = sum(b for _, b in per_ip)    # NOW it runs
```

Change the filter, same pipeline:

```python
not_found = filter_status(parse_logs(read_logs(LOG_DATA)), 404)
```

## Why generator pipelines?

| Property | Benefit |
|---|---|
| Memory | O(1) — one record in flight |
| Composition | Swap stages like Lego bricks |
| Testability | Each stage is a pure function |
| Readability | Reads like a Unix pipe |
| Laziness | No work until you consume |

Dave Beazley quote: "Generators decouple iteration from computation."

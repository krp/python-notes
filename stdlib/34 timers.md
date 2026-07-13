# Timers, timeit, and Profiling

Measure execution time. Find bottlenecks. Standard library tools.

## time.perf_counter() — high-resolution timer

```python
import time

start = time.perf_counter()
result = expensive_function()
elapsed = time.perf_counter() - start
print(f"Took {elapsed:.3f}s")
```

`perf_counter()` is monotonic (never goes backward) and has the highest available resolution. Use it for benchmarking. `time.time()` is wall-clock time — affected by system clock adjustments. `time.monotonic()` is monotonic but lower resolution. `perf_counter()` is the right default.

## timeit — micro-benchmarks

```python
import timeit

# Time a single statement
timeit.timeit("sum(range(1000))", number=10000)
# 0.123... seconds for 10,000 iterations

# Setup code runs once, not timed
timeit.timeit(
    "search(data, target)",
    setup="from mymodule import search; data = list(range(10000)); target = 9999",
    number=1000
)
```

Command line:
```bash
python3 -m timeit -s "from mymodule import func" "func()"
python3 -m timeit "sum(range(1000))"
```

## timeit.repeat — multiple runs

```python
times = timeit.repeat(
    "sorted(data)",
    setup="import random; data = [random.random() for _ in range(1000)]",
    repeat=5, number=100
)
print(f"Best: {min(times):.3f}s")   # take the minimum — least noise
```

Always take the minimum of multiple runs. The minimum represents the best-case execution without system interference. The mean is skewed by GC pauses and OS scheduling.

## Context manager timer

```python
import time
from contextlib import contextmanager  # see [[10 Context Managers]]

@contextmanager
def timer(name: str = "block"):
    start = time.perf_counter()
    yield
    elapsed = time.perf_counter() - start
    print(f"{name}: {elapsed:.3f}s")

with timer("upload"):
    upload_files(file_list)
# upload: 2.341s
```

## cProfile — where time is spent

```bash
# Profile a script
python3 -m cProfile -s cumulative my_script.py

# Output to file, analyze later
python3 -m cProfile -o output.prof my_script.py
python3 -m pstats output.prof
# pstats> sort cumulative
# pstats> stats 10
```

| Column | Meaning |
|---|---|
| `ncalls` | Number of calls |
| `tottime` | Time in this function (excluding subcalls) |
| `cumtime` | Time in this function (including subcalls) |
| `percall` | `cumtime / ncalls` |

Sort by `cumtime` to find the slowest path. Sort by `tottime` to find functions that do heavy computation themselves.

## When to use what

| Tool | Use case |
|---|---|
| `time.perf_counter()` | Quick measurement of a block |
| `timeit` | Comparing small code snippets |
| `cProfile` | Finding bottlenecks in a full program |
| `@timer` decorator | Ongoing instrumentation |
| `tracemalloc` | Memory, not time (see Memory and GC note) |

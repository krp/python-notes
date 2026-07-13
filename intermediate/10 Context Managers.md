# Context Managers

The `with` statement. Guaranteed setup and cleanup — even on exceptions.

## Class-based (`__enter__` / `__exit__`)

`__exit__` runs even if the block raises. Return `True` to suppress the exception (rare).

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc_val, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"block took {self.elapsed:.4f}s")
        return False  # don't suppress exceptions

with Timer() as t:
    total = sum(range(10_000_000))

print(t.elapsed)  # stored for later use
```

## Generator-based (`@contextmanager`)

`yield` ([[12 Generators#yield]]) splits the function: before is setup, after is cleanup. From `contextlib`.

```python
from contextlib import contextmanager

@contextmanager
def tag(name: str):
    print(f"<{name}>")
    yield
    print(f"</{name}>")

with tag("section"):
    print("  content here")
# <section>
#   content here
# </section>
```

## Guaranteed cleanup

`__exit__` runs whether the block succeeds, fails, or raises. This is the point of context managers.

```python
class Resource:
    def __init__(self, name: str):
        self.name = name
    def __enter__(self):
        print(f"acquired {self.name}")
        return self
    def __exit__(self, *args):
        print(f"released {self.name}")
        return False

with Resource("db-connection") as conn:
    print(f"using {conn.name}")
    # release happens even if we raise here
```

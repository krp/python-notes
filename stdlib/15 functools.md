# functools

Higher-order functions. Pre-configure callables, add caching, preserve metadata. Standard library.

## @wraps — preserve function metadata

Decorators replace the wrapped function. `@wraps` copies `__name__`, `__doc__`, and `__module__` from the original. Always use it when writing decorators ([[09 Decorators]]).

```python
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        ...
        return func(*args, **kwargs)
    return wrapper

@timer
def process(items: list[str]) -> int:
    """Process items and return count."""
    return len(items)

process.__name__  # "process"  — preserved, not "wrapper"
process.__doc__   # "Process items and return count."
```

## @lru_cache — memoize function calls

Caches results based on arguments. `maxsize` limits cache entries. `None` = unbounded.

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fibonacci(n: int) -> int:
    if n < 2:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

fibonacci(100)  # instant — O(n) instead of O(2^n)

fibonacci.cache_info()     # CacheInfo(hits=98, misses=101, maxsize=128, currsize=101)
fibonacci.cache_clear()    # Invalidate all entries
```

## @cached_property — compute once on first access

Lazy evaluation. Value is computed on first access and cached for the instance lifetime. Requires Python 3.8+.

```python
from functools import cached_property

class VideoIndex:
    def __init__(self, path: str):
        self.path = path

    @cached_property
    def entries(self) -> dict[str, int]:
        """Expensive parse — only runs once."""
        print(f"Parsing {self.path}...")
        return {"cat.mp4": 1024, "dog.mp4": 2048}

idx = VideoIndex("index.json")
idx.entries  # Parsing index.json... → {'cat.mp4': 1024, ...}
idx.entries  # No parsing — cached
```

## partial — freeze arguments

Pre-configures a callable. Common in CDK for factory patterns.

```python
from functools import partial

def upload(bucket: str, key: str, acl: str = "private") -> str:
    return f"s3://{bucket}/{key} (acl={acl})"

upload_videos = partial(upload, "myapp-videos", acl="public-read")
upload_logs = partial(upload, "myapp-logs")

upload_videos("cat.mp4")   # "s3://myapp-videos/cat.mp4 (acl=public-read)"
upload_logs("access.log")  # "s3://myapp-logs/access.log (acl=private)"
```

## reduce — fold/accumulate

Apply a function cumulatively to reduce a sequence to a single value.

```python
from functools import reduce

reduce(lambda a, b: a * b, [1, 2, 3, 4])  # 24 — factorial
reduce(lambda a, b: a | b, [{1,2}, {2,3}])  # {1,2,3} — set union
```

## singledispatch — function overloading by type

Write one dispatcher. Register type-specific implementations. Cleaner than `isinstance` chains.

```python
from functools import singledispatch

@singledispatch
def format_value(val) -> str:
    return str(val)

@format_value.register
def _(val: int) -> str:
    return f"{val:,}"

@format_value.register
def _(val: list) -> str:
    return ", ".join(format_value(v) for v in val)

format_value(1234567)   # "1,234,567"
format_value([1, 2, 3])  # "1, 2, 3"
```

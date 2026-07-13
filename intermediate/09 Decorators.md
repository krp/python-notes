# Decorators

Functions that wrap other functions. Modify behavior without changing the original code.

## Basic decorator

`@decorator` is syntax sugar for `func = decorator(func)`. Decorators return closures — functions that capture `func` from the outer scope ([[17 Closures]]).

```python
def announce(func):
    def wrapper(*args, **kwargs):
        print(f"→ {func.__name__}({args}, {kwargs})")
        result = func(*args, **kwargs)
        print(f"← {result}")
        return result
    return wrapper

@announce
def add(a: int, b: int) -> int:
    return a + b

add(3, 4)
# → add((3, 4), {})
# ← 7
```

## Timer decorator

Measure execution time without touching the function body.

```python
import time

def timer(func):
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_sum(n: int) -> int:
    return sum(range(n))
```

## Parameterized decorator

Three levels: outer takes params, returns a decorator; decorator takes func, returns wrapper.

```python
def retry(max_attempts: int = 3):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"retry {attempt}: {e}")
        return wrapper
    return decorator

@retry(max_attempts=3)
def flaky_operation():
    ...
```

## `@functools.wraps` — preserve metadata

Without `wraps`, a decorated function loses its `__name__`, `__doc__`, and signature. Always use it inside your wrapper.

```python
from functools import wraps

def announce(func):
    @wraps(func)            # ← preserves func's identity
    def wrapper(*args, **kwargs):
        print(f"→ {func.__name__}()")
        return func(*args, **kwargs)
    return wrapper

@announce
def add(a: int, b: int) -> int:
    """Sum two integers."""
    return a + b

add.__name__  # 'add'      (without wraps: 'wrapper')
add.__doc__   # 'Sum two...' (without wraps: None)
```

## Stacking decorators — bold & italic

The classic: decorators stack bottom-up. Execution order matters.

```python
def makebold(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return f"<b>{func(*args, **kwargs)}</b>"
    return wrapper

def makeitalic(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return f"<i>{func(*args, **kwargs)}</i>"
    return wrapper

@makebold
@makeitalic
def greet(name: str) -> str:
    return f"Hello, {name}"

greet("Alice")  # <b><i>Hello, Alice</i></b>
#            italic runs first (closest to def)
#            bold wraps the result of italic
```

## FastAPI — decorators in the wild

Route decorators register functions with the web framework. You write a function, FastAPI calls it when a request arrives.

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int) -> dict[str, str]:
    return {"user_id": str(user_id), "name": "Alice"}

@app.post("/users")
def create_user(name: str, email: str) -> dict[str, str]:
    ...
```

Same pattern in Flask (`@app.route`), pytest (`@pytest.fixture`), and Click (`@cli.command`).

## `@lru_cache` — memoization

Cache return values so expensive functions only compute once per input.

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n: int) -> int:
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

fib(100)  # instant — without cache, this would take eons
```

`maxsize=None` for unlimited cache. Works on any pure function — same inputs always produce same output. Common in Advent of Code, LeetCode, and anything recursive.

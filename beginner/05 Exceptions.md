# Exceptions

Error handling with `try`/`except`/`else`/`finally`, custom exceptions, and exception chaining.

## Basic try/except

Catch SPECIFIC exceptions. Never bare `except:` — it hides bugs.

```python
def safe_divide(a: float, b: float) -> float | None:
    try:
        return a / b
    except ZeroDivisionError:
        print(f"cannot divide {a} by zero")
        return None
```

## try/except/else/finally

| Block | When it runs |
|---|---|
| `try` | The risky code |
| `except` | On matching exception |
| `else` | Only if try succeeded (no exception) |
| `finally` | Always — cleanup |

```python
def read_first_line(path: str) -> str | None:
    f = None
    try:
        f = open(path)
        line = f.readline()
    except FileNotFoundError:
        return None
    else:
        return line.strip()
    finally:
        if f:
            f.close()
```

## Custom exceptions

Subclass `Exception`. Uses `super().__init__()` ([[08 Inheritance#super]]) and classes ([[06 Classes]]).

```python
class ConfigError(Exception):
    def __init__(self, key: str, reason: str):
        self.key = key
        self.reason = reason
        super().__init__(f"config '{key}': {reason}")

def require_key(d: dict, key: str):
    if key not in d:
        raise ConfigError(key, "missing required key")
```

## Exception chaining (`raise ... from`)

Preserves the original exception as `__cause__`. Both appear in the traceback.

```python
try:
    int("not-a-number")
except ValueError as original:
    raise ConfigError("port", "must be integer") from original
```

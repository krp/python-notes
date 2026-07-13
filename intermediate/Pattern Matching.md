# Pattern Matching

`match`/`case` (Python 3.10+). Structural pattern matching replaces complex `if`/`elif` chains.

## Value matching

```python
def http_status(code: int) -> str:
    match code:
        case 200: return "OK"
        case 404: return "Not Found"
        case 500: return "Server Error"
        case _:   return f"Unknown ({code})"
```

## Structural matching on dicts

Match the SHAPE of data. Extract values into variables.

```python
def handle_event(event: dict) -> str:
    match event:
        case {"type": "upload", "bucket": b, "key": k}:
            return f"upload → s3://{b}/{k}"
        case {"type": "delete", "key": k}:
            return f"delete → {k}"
        case {"type": "error", "message": msg}:
            return f"error: {msg}"
        case _:
            return "unknown event"
```

## Guards (conditional patterns)

Add conditions to patterns with `if`.

```python
def classify(n: int) -> str:
    match n:
        case 0:             return "zero"
        case n if n < 0:    return "negative"
        case n if n % 2==0: return "even"
        case _:             return "odd"
```

## Destructuring tuples

```python
for pt in [(0, 0), (5, 0), (0, 3), (3, 4)]:
    match pt:
        case (0, 0): print("origin")
        case (x, 0): print(f"x-axis at {x}")
        case (0, y): print(f"y-axis at {y}")
        case (x, y): print(f"point ({x}, {y})")
```

## Type matching

```python
def describe(val) -> str:
    match val:
        case int(n):   return f"int: {n}"
        case str(s):   return f"str: '{s}'"
        case [*items]: return f"list of {len(items)} items"
        case _:        return "something else"
```

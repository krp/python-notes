# json

Serialization to/from JSON. Standard library. Used in every API, config file, and CDK output.

## Basic dump/load

```python
import json

# Python → JSON string
json.dumps({"name": "Alice", "age": 30})       # '{"name": "Alice", "age": 30}'
json.dumps({"name": "Alice", "age": 30}, indent=2)  # pretty-printed

# JSON string → Python
json.loads('{"name": "Alice", "age": 30}')     # {'name': 'Alice', 'age': 30}
```

## Files

```python
# Write to file
with open("config.json", "w") as f:
    json.dump({"region": "ap-southeast-2"}, f, indent=2)

# Read from file
with open("config.json") as f:
    config = json.load(f)
```

## Custom types via `default=`

JSON doesn't have `datetime`, `pathlib.Path`, `Decimal`, or `set`. Provide a `default` function:

```python
import json
from datetime import datetime, timezone
from pathlib import Path

def encoder(obj):
    match obj:
        case datetime(): return obj.isoformat()
        case Path():     return str(obj)
        case set():      return list(obj)
        case _:          raise TypeError(f"Unserializable: {type(obj)}")

json.dumps({
    "ts": datetime.now(timezone.utc),
    "path": Path("/data"),
    "tags": {"python", "aws"}
}, default=encoder, indent=2)
```

## Custom decoding via `object_hook`

```python
def as_datetime(dct):
    if "ts" in dct:
        dct["ts"] = datetime.fromisoformat(dct["ts"])
    return dct

data = json.loads('{"ts": "2025-07-08T14:30:00"}', object_hook=as_datetime)
data["ts"]  # datetime(2025, 7, 8, 14, 30)
```

## JSONEncoder / JSONDecoder subclass

For reusable custom serialization:

```python
class AppEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return {"__type__": "datetime", "value": obj.isoformat()}
        return super().default(obj)

json.dumps({"ts": datetime.now()}, cls=AppEncoder)
```

## Common patterns

```python
# Compact (no spaces — for network transfer)
json.dumps(data, separators=(",", ":"))

# Sorted keys (deterministic output — good for git diff)
json.dumps(data, sort_keys=True, indent=2)

# Allow NaN/Infinity (not valid JSON, but JavaScript handles it)
json.dumps({"val": float("nan")}, allow_nan=True)

# Parse bytes directly
json.loads(b'{"key": "value"}')  # works — json.loads accepts bytes
```

## json vs dict literal

```python
# Python dict — has trailing commas, single quotes, None/True/False
config = {"stage": "prod", "log_retention_days": 30}

# JSON — double quotes only, null/true/false, no trailing comma
config_str = '{"stage": "prod", "log_retention_days": 30}'
```

JSON is a subset of JavaScript object literal syntax. Python's `dict` is Python syntax. `json.loads` bridges them.

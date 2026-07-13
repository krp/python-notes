# Type Hints

Annotate intent. Not enforced at runtime. Powers IDE autocomplete and serves as documentation.

## Basic types

Python 3.10+ pipe syntax — no `Optional` imports needed.

```python
name: str = "Alice"
count: int = 42
active: bool = True
config: dict[str, str] | None = None
results: list[int] = []
```

## Function signatures

```python
def find_user(uid: int) -> dict[str, str] | None:
    users = {1: {"name": "Alice"}, 2: {"name": "Bob"}}
    return users.get(uid)
```

## Type aliases

Give semantic names to types. `type X = Y` is native in Python 3.12+.

```python
type BucketName = str

def format_bucket(name: BucketName) -> str:
    return f"s3://{name}"
```

## TypedDict

A dictionary with known, typed keys. Catches missing keys at type-check time.

```python
from typing import TypedDict

class StackConfig(TypedDict):
    stage: str
    region: str
    log_retention_days: int

def deploy(config: StackConfig) -> str:
    return f"deploying {config['stage']} to {config['region']}"

cfg: StackConfig = {"stage": "prod", "region": "ap-southeast-2", "log_retention_days": 30}
```

## Protocol (structural subtyping)

"Anything with these methods" — no inheritance needed. Uses `...` as a placeholder ([[32 ellipsis]]).

```python
from typing import Protocol

class Storable(Protocol):
    def to_dict(self) -> dict[str, object]: ...

class Video:  # uses classes — see [[06 Classes]]
    def __init__(self, id: str, title: str):
        self.id, self.title = id, title
    def to_dict(self) -> dict[str, object]:
        return {"id": self.id, "title": self.title}

def save(item: Storable) -> str:
    return f"saved: {item.to_dict()}"

save(Video("v001", "Funny Cat"))  # Video satisfies Storable without inheriting
```

## Checking types

```bash
mypy file.py          # CLI check
```

VS Code: Pylance runs Pyright automatically — errors appear as red squiggles. No config needed.

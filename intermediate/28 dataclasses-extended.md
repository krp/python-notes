# Dataclasses — Extended

Beyond the basics. `field()`, `__post_init__`, `KW_ONLY`, `InitVar`. Builds on [[07 Dataclasses]].

## `field()` options

```python
from dataclasses import dataclass, field

@dataclass
class Video:
    id: str
    title: str
    tags: list[str] = field(default_factory=list)   # mutable default
    views: int = field(default=0, repr=False)        # excluded from __repr__
    metadata: dict = field(default_factory=dict, compare=False)  # excluded from __eq__
    sort_index: int = field(init=False, repr=False)  # computed field

    def __post_init__(self):
        """Runs after __init__. Use for derived fields and validation."""
        self.sort_index = self.views + len(self.tags) * 100
        if not self.title.strip():
            raise ValueError("title must not be empty")
```

## `__post_init__`

Called after `__init__` completes. The place for validation, derived fields, and cross-field consistency checks. Prefer this over overriding `__init__` — dataclass-generated `__init__` handles all the boilerplate.

## `KW_ONLY` — keyword-only fields (Python 3.10+)

```python
from dataclasses import dataclass, KW_ONLY

@dataclass
class StackConfig:
    stage: str
    region: str
    _: KW_ONLY
    log_retention_days: int = 30
    enable_waf: bool = False

cfg = StackConfig("prod", "ap-southeast-2", log_retention_days=90)
# cfg = StackConfig("prod", "ap-southeast-2", 90)  # TypeError!
```

Everything after `KW_ONLY` must be passed by keyword. Self-documenting at call sites. The `_` field is a convention — it signals "everything after this is keyword-only."

## `InitVar` — init-only fields

Passed to `__init__` and `__post_init__`, but NOT stored as an instance attribute.

```python
from dataclasses import dataclass, InitVar

@dataclass
class Database:
    path: str
    debug: InitVar[bool] = False

    def __post_init__(self, debug: bool):
        if debug:
            print(f"Opening {self.path} in debug mode")
```

`debug` is available in `__post_init__` but `db.debug` would raise `AttributeError`. Use for options that configure initialization but aren't part of the object's state.

## slots + dataclass (Python 3.10+)

```python
@dataclass(slots=True)
class Point:
    x: float
    y: float
```

Auto-generates `__slots__` from the field names. ~50% memory reduction. No dynamic attributes. Requires Python 3.10+.

## Inheritance with dataclasses

```python
@dataclass
class Media:
    id: str
    title: str

@dataclass
class Video(Media):
    duration: int = 0       # fields with defaults must come after fields without
    resolution: str = "1080p"

# Generated __init__: Video(id, title, duration=0, resolution="1080p")
```

Fields without defaults CANNOT follow fields with defaults. This is a Python rule for all function signatures, not just dataclasses. Put parent fields first, child fields with defaults last.

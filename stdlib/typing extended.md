# typing — Extended

Type-level features beyond basic hints. `Literal`, `Final`, `ClassVar`, `overload`, `TypeGuard`, `Never`. Standard library (some require 3.10+).

## Literal — exact values

```python
from typing import Literal

Stage = Literal["dev", "staging", "prod"]

def deploy(stage: Stage) -> None: ...

deploy("dev")        # OK
deploy("production") # type checker error
```

Narrows the type to specific string (or int, bool, enum) values. Used in CDK for enumerated properties.

## Final — immutable attribute

```python
from typing import Final

MAX_RETRIES: Final = 3
MAX_RETRIES = 5     # type checker error

class Config:
    region: Final[str] = "ap-southeast-2"
```

`Final` on a class attribute prevents reassignment (checked statically, not at runtime). `Final` on a class prevents subclassing.

## ClassVar — class attribute, not instance

```python
from typing import ClassVar

class Video:
    platform: ClassVar[str] = "streamer"  # class attribute
    title: str                           # instance attribute

Video.platform = "streamer-v2"  # OK — it's a class attribute
v = Video(title="Cat")
v.title = "Dog"  # OK — instance attribute
```

Dataclasses treat `ClassVar` fields specially — they're excluded from `__init__`, `__repr__`, and `__eq__`.

## overload — multiple signatures

```python
from typing import overload

@overload
def get(key: str) -> str | None: ...
@overload
def get(key: str, default: str) -> str: ...

def get(key: str, default: str | None = None) -> str | None:
    return data.get(key, default)

x = get("name")          # type: str | None
y = get("name", "anon")  # type: str
```

`@overload` decorators are never executed. They're documentation for the type checker. The actual implementation comes last with the broadest signature.

## TypeGuard — user-defined type narrowing

```python
from typing import TypeGuard

def is_video(obj: object) -> TypeGuard[Video]:
    return isinstance(obj, Video) and obj.duration > 0

def process(item: object):
    if is_video(item):
        item.duration  # type narrowed to Video
```

Like `isinstance` but for custom logic. The type checker trusts your return value.

## Never — this code is unreachable

```python
from typing import Never

def assert_never(value: Never) -> Never:
    raise AssertionError(f"Unhandled: {value}")

# Exhaustiveness checking with match
def handle(event: UploadEvent | DeleteEvent) -> None:
    match event:
        case UploadEvent(): ...
        case DeleteEvent(): ...
        case _ as unreachable:   # type: Never if all cases handled
            assert_never(unreachable)
```

If a new event type is added, the type checker catches the non-exhaustive match.

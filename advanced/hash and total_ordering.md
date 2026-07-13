# \_\_hash\_\_ and total\_ordering

The complete comparison and hashing contract. Making objects sortable and usable as dict keys.

## `__hash__` — the contract

If you define `__eq__`, Python sets `__hash__` to `None` (making the object unhashable). You must explicitly define `__hash__` if you want the object to be usable in sets or as dict keys.

```python
class Video:
    def __init__(self, id: str, title: str):
        self.id = id
        self.title = title

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Video):
            return NotImplemented
        return self.id == other.id

    def __hash__(self) -> int:
        return hash(self.id)

# Now usable as dict keys
cache: dict[Video, str] = {}
cache[Video("v001", "Cat")] = "cached"
```

**The rule:** if `a == b`, then `hash(a) == hash(b)`. Equal objects must have equal hashes. The reverse is NOT required — hash collisions are allowed (but degrade performance).

**Immutable fields only.** The fields used in `__hash__` must not change after construction. If `self.id` can be reassigned, the object's hash changes and it becomes unfindable in any dict/set it was already placed in. Dataclasses with `frozen=True` handle this automatically.

## `@functools.total_ordering` — one comparison, get them all

Define `__eq__` and ONE of `__lt__`, `__le__`, `__gt__`, `__ge__`. The decorator fills in the rest.

```python
from functools import total_ordering

@total_ordering
class Video:
    def __init__(self, title: str, views: int):
        self.title = title
        self.views = views

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Video):
            return NotImplemented
        return self.views == other.views

    def __lt__(self, other: "Video") -> bool:
        return self.views < other.views

v1 = Video("Cat", 100)
v2 = Video("Dog", 200)
v1 < v2   # True  (__lt__)
v1 <= v2  # True  (auto-generated from __lt__ + __eq__)
v1 > v2   # False (auto-generated)
sorted([v2, v1])  # [Cat(100), Dog(200)]
```

Define `__lt__` (less than) — it's the most intuitive. `total_ordering` generates the other five comparison operators.

## Comparison with `@dataclass`

Dataclasses auto-generate `__eq__` (comparing ALL fields). Set `order=True` for full comparison:

```python
@dataclass(order=True)
class Video:
    sort_index: int = field(init=False, repr=False)
    title: str = field(compare=False)
    views: int

    def __post_init__(self):
        self.sort_index = self.views
```

With `order=True`, dataclasses generate `__lt__`, `__le__`, `__gt__`, `__ge__` based on field order. Use `compare=False` to exclude fields.

## When to define `__hash__`

- Your object represents a VALUE (Video, User, Config) — define `__hash__` based on identity fields
- Your object is MUTABLE — do NOT define `__hash__` (Python sets it to None by default)
- Use `functools.cached_property` for expensive computed hashes

## The full comparison protocol

| Method | Enables |
|---|---|
| `__eq__` | `==` |
| `__ne__` | `!=` (auto from `__eq__`) |
| `__lt__` | `<` |
| `__le__` | `<=` |
| `__gt__` | `>` |
| `__ge__` | `>=` |
| `__hash__` | `hash(obj)`, dict keys, set elements |

Return `NotImplemented` (not `raise`) when you can't compare — Python will try the reflected operation on the other object.

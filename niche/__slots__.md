# \_\_slots\_\_

Replace per-instance `__dict__` with a fixed array of attributes. ~50% memory reduction. Disables dynamic attribute creation.

## Before and after

```python
import sys

class WithDict:
    def __init__(self, x, y):
        self.x = x
        self.y = y

class WithSlots:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x = x
        self.y = y

wd = WithDict(1, 2)
ws = WithSlots(1, 2)

sys.getsizeof(wd)       # ~56 bytes (has __dict__ overhead)
sys.getsizeof(wd.__dict__)  # ~104 bytes (the dict itself)
# Total per instance: ~160 bytes

sys.getsizeof(ws)       # ~48 bytes (no __dict__)
# At 1M instances: 160MB vs 48MB
```

The savings compound. For data-heavy applications with millions of small objects, `__slots__` is the difference between fitting in RAM and swapping.

## What you lose

- **No `__dict__`** — can't add attributes dynamically. `obj.new_attr = 5` raises `AttributeError`.
- **No `__weakref__`** — instances can't be weakly referenced unless you add `"__weakref__"` to `__slots__`.
- **Inheritance rules** — subclasses get `__dict__` back unless they also define `__slots__`. The subclass has its own slots PLUS the parent's slots (separate arrays).
- **No default values** — slots can't have defaults in the class body. Use `__init__` defaults or descriptors.

```python
class Base:
    __slots__ = ("x",)

class Child(Base):
    __slots__ = ("y",)
    # Child instances have: x, y
    # If Child didn't define __slots__, instances would have __dict__
```

## With `__weakref__`

```python
class Cacheable:
    __slots__ = ("key", "value", "__weakref__")
    def __init__(self, key, value):
        self.key = key
        self.value = value

import weakref
obj = Cacheable("k", "v")
ref = weakref.ref(obj)  # works
```

## When to use

- Millions of small data objects (ORM records, event objects, parsed log entries)
- Fixed schema — you know every attribute at class definition time
- Memory-constrained environments (Lambda with 128MB)

## When NOT to use

- Framework mixins that expect `__dict__` (most ORMs, serializers)
- Objects that need dynamic attributes
- During early development — it's an optimization. Profile first.

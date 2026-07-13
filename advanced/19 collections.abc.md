# collections.abc

Abstract base classes for containers. Implement these to make custom collections work with `len()`, `in`, `for`, `[]`, and the entire Python ecosystem.

## Why ABCs?

Implementing `Sequence` gives you `__contains__`, `__iter__`, `__reversed__`, `index`, and `count` for free — you only need to implement `__len__` and `__getitem__`.

## Sequence — ordered, indexable

```python
from collections.abc import Sequence

class VideoList(Sequence):
    def __init__(self, videos=None):
        self._items = list(videos or [])

    def __len__(self):
        return len(self._items)

    def __getitem__(self, index):
        return self._items[index]

    # Free: __contains__, __iter__, __reversed__, index(), count()

vl = VideoList(["a.mp4", "b.mp4", "c.mp4"])
len(vl)          # 3  (__len__)
vl[0]            # "a.mp4"  (__getitem__)
vl[-1]           # "c.mp4"  (negative index — inherited)
"b.mp4" in vl    # True  (__contains__ — inherited)
list(vl)         # ["a.mp4", "b.mp4", "c.mp4"]  (__iter__ — inherited)
```

## Mapping — key-value store

```python
from collections.abc import Mapping

class FrozenConfig(Mapping):
    """Read-only config that wraps a dict."""
    def __init__(self, **kwargs):
        self._data = dict(kwargs)

    def __getitem__(self, key):
        return self._data[key]

    def __len__(self):
        return len(self._data)

    def __iter__(self):
        return iter(self._data)

    # Free: __contains__, keys(), items(), values(), get(), __eq__()

cfg = FrozenConfig(region="ap-southeast-2", stage="prod")
cfg["region"]     # "ap-southeast-2"  (__getitem__)
"stage" in cfg    # True  (__contains__)
list(cfg)         # ["region", "stage"]  (__iter__)
len(cfg)          # 2  (__len__)
```

## MutableMapping — writable key-value store

```python
from collections.abc import MutableMapping

class AuditDict(MutableMapping):
    """Dict that logs all writes."""
    def __init__(self):
        self._data: dict[str, object] = {}
        self._log: list[str] = []

    def __getitem__(self, key):
        return self._data[key]

    def __setitem__(self, key, value):
        self._log.append(f"SET {key}={value}")
        self._data[key] = value

    def __delitem__(self, key):
        self._log.append(f"DEL {key}")
        del self._data[key]

    def __len__(self):
        return len(self._data)

    def __iter__(self):
        return iter(self._data)
```

## When to use which

| ABC | Requires | Gives you for free |
|---|---|---|
| `Container` | `__contains__` | — |
| `Iterable` | `__iter__` | — |
| `Iterator` | `__next__` | `__iter__` (returns self) |
| `Sized` | `__len__` | — |
| `Sequence` | `__len__`, `__getitem__` | `__contains__`, `__iter__`, `__reversed__`, `index`, `count` |
| `Mapping` | `__getitem__`, `__len__`, `__iter__` | `__contains__`, `keys`, `items`, `values`, `get`, `__eq__` |
| `MutableMapping` | `__setitem__`, `__delitem__` (plus Mapping) | `pop`, `popitem`, `clear`, `update`, `setdefault` |
| `Set` | `__contains__`, `__len__`, `__iter__` | Set comparisons, `isdisjoint` |
| `Hashable` | `__hash__` | — (marker ABC) |

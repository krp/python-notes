# Classes

`__init__`, `self`, methods, `@property`, dunder methods, class vs instance attributes.

## Anatomy of a class

`__init__` sets state. Methods define behavior. `@property` computes derived values. `@override` (Python 3.12+, [[29 typing-3.14#@override]]) marks methods that override a parent. Dunder methods integrate with Python built-ins ([[14 Magic Methods]]).

```python
from typing import override

class Video:
    platform = "streamer"  # class attribute — shared by all instances

    def __init__(self, id: str, title: str, duration: int):
        self.id = id
        self.title = title
        self.duration = duration

    @property
    def minutes(self) -> float:
        """Computed value — access without parentheses."""
        return self.duration / 60

    @override
    def __str__(self) -> str:
        """Human-readable: print(video)"""
        m, s = divmod(self.duration, 60)
        return f"{self.title} ({m}:{s:02d})"

    @override
    def __repr__(self) -> str:
        """Developer-readable: repr(video), debugger"""
        return f"Video(id='{self.id}', title='{self.title}', duration={self.duration})"

    @override
    def __eq__(self, other: object) -> bool:
        """video1 == video2 — equality by id, not memory address"""
        if not isinstance(other, Video):
            return NotImplemented
        return self.id == other.id
```

Usage:

```python
v1 = Video("v001", "Funny Cat", 125)
str(v1)      # "Funny Cat (2:05)"
repr(v1)     # Video(id='v001', title='Funny Cat', duration=125)
v1.minutes   # 2.0833 — @property, no parentheses
v1 == v2     # custom __eq__ by id
```

## Class vs instance attributes

Class attributes are shared. Instance attributes are per-object. Setting via an instance creates a shadowing instance attribute — the class attribute is unchanged.

```python
Video.platform = "streamer-v2"   # changes for all instances
v1.platform = "custom"          # creates instance attr, shadows class
v1.platform   # "custom"        (instance)
v2.platform   # "streamer-v2"     (class — unchanged)
```

# Dataclasses

Auto-generate `__init__`, `__repr__`, `__eq__`. Less boilerplate than hand-written classes.

## Without dataclass (12 lines)

```python
class VideoManual:
    def __init__(self, id: str, title: str, tags: list[str] | None = None):
        self.id = id
        self.title = title
        self.tags = tags or []
    def __repr__(self):
        return f"VideoManual(id='{self.id}', title='{self.title}')"
    def __eq__(self, other):
        return isinstance(other, VideoManual) and self.id == other.id
```

## With dataclass (5 lines)

```python
from dataclasses import dataclass, field

@dataclass
class Video:
    id: str
    title: str
    tags: list[str] = field(default_factory=list)
    duration: int = 0
```

`field(default_factory=list)` avoids the mutable-default gotcha — Python enforces this for dataclasses.

## Frozen (immutable)

```python
@dataclass(frozen=True)
class Config:
    region: str
    stage: str

c = Config(region="ap-southeast-2", stage="prod")
# c.stage = "dev"  # FrozenInstanceError — prevents accidental mutation
```

## Methods

Dataclasses are regular classes. `@dataclass` only generates dunder methods — you can add any method you want.

```python
@dataclass
class Point:
    x: float
    y: float

    def distance_from_origin(self) -> float:
        return (self.x**2 + self.y**2) ** 0.5

    def translate(self, dx: float, dy: float) -> "Point":
        return Point(self.x + dx, self.y + dy)

p = Point(3.0, 4.0)
p.distance_from_origin()  # 5.0
p.translate(1.0, 2.0)     # Point(x=4.0, y=6.0)
```

Dataclass-generated `__eq__` compares ALL fields, not just `id`. For custom equality semantics, define `__eq__` yourself.

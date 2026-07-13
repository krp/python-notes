# Magic Methods

Make custom types feel like built-ins. Operator overloading, subscripting, callability, truthiness.

## `__call__` — callable objects

```python
class Multiplier:
    def __init__(self, factor: int):
        self.factor = factor
    def __call__(self, x: int) -> int:
        return x * self.factor

double = Multiplier(2)
double(5)  # 10
```

## `__getitem__` / `__setitem__` — subscripting

Enable `obj[key]` and `obj[key] = value`. Pair with `__contains__` for `key in obj` and `__len__` for `len(obj)`.

```python
class Storage:
    def __init__(self):
        self._data: dict[str, int] = {}
    def __getitem__(self, key: str) -> int:
        return self._data.get(key, 0)
    def __setitem__(self, key: str, value: int):
        self._data[key] = value
    def __contains__(self, key: str) -> bool:
        return key in self._data
    def __len__(self) -> int:
        return len(self._data)

s = Storage()
s["views"] = 15000
s["views"]      # 15000
"views" in s    # True
len(s)          # 1
```

## `__add__` / `__mul__` — operator overloading

```python
class Vector:
    def __init__(self, x: float, y: float):
        self.x, self.y = x, y
    def __add__(self, other: "Vector") -> "Vector":
        return Vector(self.x + other.x, self.y + other.y)
    def __mul__(self, scalar: float) -> "Vector":
        return Vector(self.x * scalar, self.y * scalar)
    def __repr__(self) -> str:
        return f"Vector({self.x}, {self.y})"

Vector(1, 2) + Vector(3, 4)  # Vector(4, 6)
Vector(1, 2) * 3             # Vector(3, 6)
```

## `__bool__` — truthiness

Controls `bool(obj)` and `if obj:`.

```python
class Bucket:
    def __init__(self, name: str, objects: int = 0):
        self.name, self.objects = name, objects
    def __bool__(self) -> bool:
        return self.objects > 0

bool(Bucket("empty"))           # False
bool(Bucket("videos", objects=42))  # True
```

## Quick reference

| Dunder | Enables |
|---|---|
| `__init__` | Constructor |
| `__str__` | `print(obj)`, `str(obj)` |
| `__repr__` | `repr(obj)`, debugger |
| `__eq__` | `obj == other` |
| `__call__` | `obj(args)` |
| `__getitem__` | `obj[key]` |
| `__setitem__` | `obj[key] = value` |
| `__contains__` | `key in obj` |
| `__len__` | `len(obj)` |
| `__add__` | `obj + other` |
| `__mul__` | `obj * scalar` |
| `__bool__` | `bool(obj)`, `if obj:` |
| `__iter__` | `iter(obj)`, `for x in obj` |
| `__next__` | `next(iterator)` |
| `__enter__` | `with obj:` setup |
| `__exit__` | `with obj:` cleanup |

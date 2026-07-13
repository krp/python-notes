# Class Decorators

Decorators on classes instead of functions. Modify or replace a class at definition time. Simpler than metaclasses for most class-level transformations.

## Basic class decorator

```python
def add_repr(cls):
    """Add __repr__ to any class."""
    def __repr__(self):
        fields = ", ".join(f"{k}={v!r}" for k, v in self.__dict__.items())
        return f"{cls.__name__}({fields})"
    cls.__repr__ = __repr__
    return cls

@add_repr
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(1, 2)
print(p)  # Point(x=1, y=2)
```

The decorator receives the class object AFTER it's created. It can add, remove, or modify attributes, then return the class (or a different class entirely).

## Registration decorator

```python
_handlers: dict[str, type] = {}

def register(name: str):
    def decorator(cls):
        _handlers[name] = cls
        return cls
    return decorator

@register("s3")
class S3Handler:
    def handle(self, event): ...

@register("dynamodb")
class DynamoHandler:
    def handle(self, event): ...

# Dispatch by name
handler = _handlers[event["source"]]()
handler.handle(event)
```

## When to use class decorators vs metaclasses

| | Class decorator | Metaclass |
|---|---|---|
| When it runs | After class created | During class creation |
| Can modify the class? | Yes | Yes |
| Can reject the class? | Yes (return different class or raise) | Yes |
| Can intercept subclass creation? | No | Yes |
| Complexity | Low | High |
| Affects subclasses? | No (unless decorator recurses) | Yes (metaclass propagates to subclasses) |

**Rule of thumb:** Try `__init_subclass__` first. Then class decorators. Metaclasses last. Class decorators compose (`@decorator1 @decorator2`), metaclasses don't (only one metaclass per class).

## Parameterized class decorator

```python
def singleton(cls):
    """Turn any class into a singleton."""
    instances = {}
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class Config:
    def __init__(self):
        self.values = load_config()

c1 = Config()
c2 = Config()
c1 is c2  # True
```

The decorator replaces the class with a factory function. This is more readable than the metaclass equivalent.

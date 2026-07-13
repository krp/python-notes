# Metaclasses

Classes that create classes. Rare in application code. The mechanism behind `type()`, `ABC`, and ORM declarative bases.

## What a metaclass is

`type` is the default metaclass. `class Foo: ...` calls `type(name, bases, namespace)` under the hood.

```python
# These are equivalent:
class Foo:
    x = 1

Foo = type("Foo", (), {"x": 1})
```

A metaclass is any callable that returns a class — usually a subclass of `type`.

## The hook: `__new__` on the metaclass

```python
class LoggedMeta(type):
    def __new__(mcs, name, bases, namespace):
        print(f"Creating class: {name}")
        return super().__new__(mcs, name, bases, namespace)

class MyClass(metaclass=LoggedMeta):
    x = 1
# prints: Creating class: MyClass
```

`__new__` receives the class name, base classes, and the class namespace dict (all methods, attributes). You can inspect, modify, or reject the class before it's created.

## `__init_subclass__` covers 90% of metaclass use cases

```python
# Metaclass (old way):
class RegistryMeta(type):
    _registry = {}
    def __new__(mcs, name, bases, namespace):
        cls = super().__new__(mcs, name, bases, namespace)
        mcs._registry[name] = cls
        return cls

class Plugin(metaclass=RegistryMeta): ...

# __init_subclass__ (new way, Python 3.6+):
class Plugin:
    _registry = {}
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        Plugin._registry[cls.__name__] = cls
```

Prefer `__init_subclass__`. Metaclasses are for when you need to intercept class creation BEFORE the class exists — ORM declarative bases, abstract class enforcement at definition time, and framework-level class instrumentation.

## When you genuinely need a metaclass

- **Django ORM**: `ModelBase` transforms field declarations into database mappings
- **SQLAlchemy**: `DeclarativeMeta` instruments classes for ORM tracking
- **abc.ABCMeta**: prevents instantiation of classes with unimplemented abstract methods
- **EnumMeta**: creates `Enum` classes with singleton instances

These are framework internals. Application code should never define its own metaclass unless you're writing a framework.

## `__call__` on the metaclass

Controls what happens when you CALL the class (i.e., create an instance). This is how singletons work:

```python
class SingletonMeta(type):
    _instances = {}
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Database(metaclass=SingletonMeta):
    def __init__(self, url: str):
        self.url = url

db1 = Database("postgres://...")
db2 = Database("postgres://...")
db1 is db2  # True
```

The metaclass's `__call__` replaces the default instance creation. This is a valid use of metaclasses but still rare.

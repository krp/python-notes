# Descriptors

Control attribute access. The mechanism behind `@property`, `@classmethod`, `@staticmethod`, SQLAlchemy columns, and Django fields.

## The protocol

A descriptor is any object that defines `__get__`, `__set__`, or `__delete__`. Python's attribute access (`obj.attr`) checks the class dict and, if the value is a descriptor, calls its `__get__` instead of returning it directly.

```python
class Descriptor:
    def __get__(self, instance, owner):
        # instance = the object being accessed (or None for class access)
        # owner = the class
        pass

    def __set__(self, instance, value):
        pass

    def __delete__(self, instance):
        pass
```

## A validated attribute

The classic descriptor example: type-checked and range-checked fields.

```python
class Validated:
    def __init__(self, name, validator):
        self.name = name
        self.validator = validator

    def __set_name__(self, owner, name):
        # Python 3.6+: called at class creation time.
        # Lets the descriptor know its attribute name.
        self.name = name

    def __get__(self, instance, owner):
        if instance is None:
            return self            # class access returns the descriptor
        return instance.__dict__.get(self.name)

    def __set__(self, instance, value):
        if not self.validator(value):
            raise ValueError(f"Invalid {self.name}: {value}")
        instance.__dict__[self.name] = value

class Person:
    name = Validated("name", lambda v: isinstance(v, str) and len(v) > 0)
    age = Validated("age", lambda v: isinstance(v, int) and 0 <= v <= 150)

p = Person()
p.name = "Alice"    # OK
p.age = 30          # OK
# p.name = ""       # ValueError
# p.age = 200       # ValueError
p.age   # 30
```

## Data vs non-data descriptors

| Type | Has `__set__`? | Priority over `__dict__`? |
|---|---|---|
| Data descriptor | Yes (`__set__` or `__delete__`) | Yes — always wins |
| Non-data descriptor | No — only `__get__` | No — `__dict__` wins if key exists |

`@property` is a data descriptor. This is why `obj.prop = value` calls the setter even if `obj.__dict__["prop"]` exists.

## How `@property` actually works

It's a descriptor class. Here's the idea:

```python
class Property:
    def __init__(self, fget=None, fset=None):
        self.fget = fget
        self.fset = fset

    def __get__(self, instance, owner):
        if instance is None:
            return self
        return self.fget(instance)

    def __set__(self, instance, value):
        if self.fset is None:
            raise AttributeError("can't set attribute")
        self.fset(instance, value)

    def setter(self, fset):
        self.fset = fset
        return self
```

The built-in `property` is more complex but this is the core idea. Three functions (get, set, delete) wrapped in a descriptor.

## `__set_name__` — know your name

Called at class creation. Eliminates the need to pass the attribute name manually.

```python
class Logged:
    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, instance, owner):
        if instance is None:
            return self
        value = instance.__dict__.get(self.name)
        print(f"GET {self.name} = {value}")
        return value

    def __set__(self, instance, value):
        print(f"SET {self.name} = {value}")
        instance.__dict__[self.name] = value

class Point:
    x = Logged()   # x.__set_name__(Point, "x") called automatically
    y = Logged()   # y.__set_name__(Point, "y")

p = Point()
p.x = 10   # SET x = 10
p.x        # GET x = 10
```

This replaces the verbose `x = Logged("x")` pattern. Descriptors with `__set_name__` are self-aware.

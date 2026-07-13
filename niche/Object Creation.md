# Object Creation

`__new__` allocates. `__init__` initializes. Understanding the difference unlocks singletons, immutable subclassing, and class factories.

## The full sequence

`MyClass(x, y)` does two things: `MyClass.__new__(MyClass, x, y)` creates the instance, then `instance.__init__(x, y)` initializes it. `__new__` is a static method (no `self`) that returns the new object.

```python
class Logged:
    def __new__(cls, *args, **kwargs):
        print(f"__new__({cls.__name__}, {args})")
        instance = super().__new__(cls)    # actual allocation
        return instance

    def __init__(self, *args, **kwargs):
        print(f"__init__({args})")

obj = Logged(1, 2, key="val")
# __new__(Logged, (1, 2))
# __init__(((1, 2),))
```

## Singleton via __new__

Return the same instance every time.

```python
class Singleton:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

a = Singleton()
b = Singleton()
a is b  # True
```

## Subclassing immutable types

`str`, `int`, `tuple` are immutable. Their `__init__` runs AFTER the object is already created — too late to change the value. Override `__new__` instead.

```python
class Shout(str):
    def __new__(cls, value: str):
        return super().__new__(cls, value.upper())

Shout("hello")  # "HELLO"

class Positive(int):
    def __new__(cls, value: int):
        if value < 0:
            value = abs(value)
        return super().__new__(cls, value)

Positive(-5)  # 5
```

## __del__ — the trap

Called when reference count hits zero. NOT a destructor — it may never run if there's a reference cycle. No guaranteed execution order. CPython calls it immediately on refcount zero, but PyPy/Jython may not. Don't rely on it for resource cleanup — use `with` statements instead.

```python
class Resource:
    def __init__(self, name: str):
        self.name = name

    def __del__(self):
        print(f"__del__ {self.name}")   # unreliable!

# Better:
class Resource:
    def __enter__(self):
        return self
    def __exit__(self, *args):
        print(f"cleanup {self.name}")    # guaranteed
```

## __new__ for class factories

Return a different class entirely based on arguments.

```python
class Storage:
    def __new__(cls, backend: str):
        if backend == "s3":
            return super().__new__(S3Storage)
        elif backend == "local":
            return super().__new__(LocalStorage)
        raise ValueError(f"Unknown backend: {backend}")

class S3Storage(Storage): ...
class LocalStorage(Storage): ...

type(Storage("s3"))     # <class 'S3Storage'>
type(Storage("local"))  # <class 'LocalStorage'>
```

This is how `pathlib.Path("foo.txt")` sometimes returns a `WindowsPath` and sometimes a `PosixPath`.

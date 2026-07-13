# Typing — Python 3.14

Modern type system features. `TypeVar`, `ParamSpec`, `Concatenate`, generics syntax, `@override`, `Self`. Builds on note 03.

## Generic functions (PEP 695, Python 3.12+)

```python
def first[T](items: list[T]) -> T:
    return items[0]

first([1, 2, 3])       # T = int
first(["a", "b", "c"])  # T = str
```

No `TypeVar` import needed. The `[T]` syntax declares the type variable inline. Cleaner than the old `T = TypeVar("T")` pattern.

## Generic classes (PEP 695)

```python
class Stack[T]:
    def __init__(self):
        self._items: list[T] = []
    def push(self, item: T) -> None:
        self._items.append(item)
    def pop(self) -> T:
        return self._items.pop()

int_stack = Stack[int]()
int_stack.push(42)
str_stack = Stack[str]()
str_stack.push("hello")
```

## TypeVar with bounds

```python
from typing import TypeVar

T = TypeVar("T", bound="Comparable")

def maximum[T: Comparable](a: T, b: T) -> T:
    return a if a > b else b
```

`T` must support `>` comparison. The type checker enforces this.

## ParamSpec — capture callable signatures

```python
from typing import Callable, ParamSpec
from collections.abc import Callable

P = ParamSpec("P")

def with_logging[**P](func: Callable[P, str]) -> Callable[P, str]:
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> str:
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@with_logging
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"

greet("Alice", greeting="Hi")  # type checker knows params exactly
```

`ParamSpec` preserves the original function's parameter types through the decorator. Without it, a decorated function becomes `Callable[..., str]` — losing all parameter information.

## `Self` — methods returning their own type (3.11+)

```python
from typing import Self

class Builder:
    def set_x(self, x: int) -> Self:
        self.x = x
        return self

    def set_y(self, y: int) -> Self:
        self.y = y
        return self

Builder().set_x(1).set_y(2)  # method chaining with correct return type
```

## `@override` — document overrides (3.12+)

```python
from typing import override

class Parent:
    def method(self) -> str: ...

class Child(Parent):
    @override
    def method(self) -> str:   # type checker verifies this overrides Parent.method
        return "child"

# @override  # type checker ERROR: no parent method named "typo"
# def metod(self) -> str: ...
```

## Type narrowing with `isinstance`

```python
def process(val: int | str) -> str:
    if isinstance(val, int):
        return str(val)    # val is narrowed to int here
    return val.upper()     # val is narrowed to str here
```

No cast needed. The type checker follows the `isinstance` check. Also works with `match`/`case`, `if val is not None`, and `assert isinstance(...)`.

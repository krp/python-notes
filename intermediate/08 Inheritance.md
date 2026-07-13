# Inheritance

Code reuse through parent-child class relationships. `super()`, Abstract Base Classes (ABCs), static and class methods.

## Basic inheritance

A child inherits all methods from its parent. Override to specialize. `@override` (Python 3.12+, [[29 typing-3.14#@override]]) documents intent — the type checker warns if there's no parent method to override. A Dog IS an Animal — `isinstance(dog, Animal)` is `True`.

```python
from typing import override

class Animal:
    def __init__(self, name: str):
        self.name = name
    def speak(self) -> str:
        return "..."
    def describe(self) -> str:
        return f"{self.name} says {self.speak()}"

class Dog(Animal):
    @override
    def speak(self) -> str:
        return "Woof!"

class Cat(Animal):
    @override
    def speak(self) -> str:
        return "Meow!"

Dog("Rex").describe()      # "Rex says Woof!"
```

## `super()` — calling the parent

Always call `super().__init__()` first in your `__init__`. In CDK, forgetting this is the #1 bug.

```python
class Bird(Animal):
    def __init__(self, name: str, can_fly: bool = True):
        super().__init__(name)   # call parent FIRST
        self.can_fly = can_fly
    def speak(self) -> str:
        return "Tweet!"
```

## Abstract Base Classes

Define interfaces. Subclasses MUST implement `@abstractmethod`s. ABCs cannot be instantiated directly.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...
    def describe(self) -> str:
        return f"area={self.area():.1f}"

class Circle(Shape):
    def __init__(self, r: float): self.r = r
    def area(self) -> float: return 3.14159 * self.r ** 2

Circle(5).describe()  # "area=78.5"
```

## `@staticmethod`

A function in the class namespace. No `self`, no `cls`. For utilities / grouping a bunch of related functions together. More common is to just create a Python module (a file) and group the functions that way.

```python
class DateUtils:
    @staticmethod
    def is_leap(year: int) -> bool:
        return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)

DateUtils.is_leap(2024)  # True
```

## `@classmethod`

Receives `cls` (the class). Used for factory methods that construct instances with preset values.

```python
class Car:
    def __init__(self, make: str, model: str, year: int):
        self.make, self.model, self.year = make, model, year

    @classmethod
    def vintage(cls, make: str, model: str) -> "Car":
        return cls(make, model, 1965)

Car.vintage("Ford", "Mustang").year  # 1965
```

# Iterators

The iterator protocol: `__iter__` returns an iterator, `__next__` produces values until `StopIteration`. This is how `for` loops work.

## Class as its own iterator

`__iter__` returns `self`. `-> Self` (Python 3.11+, [[29 typing-3.14#Self]]) is the correct return type. Single-pass — each instance can only be iterated once.

```python
from typing import Self

class Countdown:
    def __init__(self, start: int):
        self._current = start

    def __iter__(self) -> Self:
        return self

    def __next__(self):
        if self._current < 0:
            raise StopIteration
        val = self._current
        self._current -= 1
        return val

list(Countdown(3))  # [3, 2, 1, 0]

for n in Countdown(3):
    print(n)  # 3 2 1 0

it = iter(Countdown(2))  # calls __iter__
next(it)  # 2  — calls __next__
next(it)  # 1
next(it)  # 0
next(it)  # StopIteration
```

## Separate iterator class

`__iter__` returns a NEW iterator object each time. Multiple independent passes over the same data.

```python
class Range:
    def __init__(self, stop: int):
        self._stop = stop
    def __iter__(self):
        return RangeIterator(self._stop)

class RangeIterator:
    def __init__(self, stop: int):
        self._stop, self._i = stop, 0
    def __iter__(self):
        return self
    def __next__(self):
        if self._i >= self._stop:
            raise StopIteration
        val = self._i
        self._i += 1
        return val

r = Range(3)
list(r)  # [0, 1, 2]
list(r)  # [0, 1, 2]  ← fresh iterator each time
```

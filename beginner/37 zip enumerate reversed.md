# zip, enumerate, reversed

Loop helpers. The Pythonic way to iterate with index, combine iterables, and reverse.

## enumerate — index + value

```python
for i, video in enumerate(videos):
    print(f"{i}: {video.title}")

# Custom start index
for i, line in enumerate(file, start=1):
    print(f"Line {i}: {line}")
```

Replaces `for i in range(len(seq))` — more readable, no `IndexError` risk.

## zip — pair iterables

```python
names = ["Alice", "Bob", "Carol"]
scores = [85, 92, 78]

for name, score in zip(names, scores):
    print(f"{name}: {score}")

# Create dict from two lists
dict(zip(names, scores))  # {'Alice': 85, 'Bob': 92, 'Carol': 78}
```

Silently stops at the shortest iterable. Use `zip_longest` for padding:

```python
from itertools import zip_longest

list(zip_longest("AB", "123", fillvalue=None))
# [('A', '1'), ('B', '2'), (None, '3')]
```

## zip strict mode (Python 3.10+)

```python
# Raises ValueError if unequal lengths — catches data bugs
for name, score in zip(names, scores, strict=True):
    ...

# names has 3 items, scores has 4 → ValueError
```

Use `strict=True` by default. Unequal lengths usually indicate a bug. The silent truncation of regular `zip` hides data loss.

## reversed

```python
# Reverse any sequence without copying
for item in reversed(items):
    print(item)

# Custom reversible objects implement __reversed__
class Countdown:
    def __init__(self, n): self.n = n
    def __iter__(self):
        for i in range(self.n, -1, -1):
            yield i
    def __reversed__(self):
        for i in range(self.n):
            yield i
```

`reversed()` calls `__reversed__` if defined, otherwise uses `__len__` and `__getitem__` to iterate backward. `list.reverse()` reverses in place; `reversed(list)` creates an iterator.

## Transpose a matrix

```python
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
transposed = list(zip(*matrix))
# [(1, 4, 7), (2, 5, 8), (3, 6, 9)]
```

`*matrix` unpacks rows as separate arguments. `zip` pairs elements from each row. This is the standard matrix transpose idiom.

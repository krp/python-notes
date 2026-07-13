# Sequences

Lists, comprehensions, slicing, tuples, and sets.

## Lists

Ordered, mutable, zero-indexed collections.

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("date")
fruits.insert(1, "blueberry")
# ['apple', 'blueberry', 'banana', 'cherry', 'date']

fruits[0]    # "apple"  — first element
fruits[-1]   # "date"   — last element
fruits[1:3]  # ['blueberry', 'banana']  — slice [start:end)
len(fruits)  # 5
```

## Comprehensions

Transform lists with `[expression for item in iterable if condition]`.

```python
nums = [1, 2, 3, 4, 5, 6]
squares = [n**2 for n in nums]            # [1, 4, 9, 16, 25, 36]
evens = [n for n in nums if n % 2 == 0]   # [2, 4, 6]
paired = [(n, n**2) for n in nums]        # [(1,1), (2,4), ...]
```

## Sorting with key

```python
people = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]
people.sort(key=lambda p: p["age"])
# Bob (25), Alice (30)
```

Depends on [[04 Functions#Lambdas]]
## Tuples

Immutable, ordered, hashable. Use for fixed pairs and unpacking.

```python
point = (10, 20)
x, y = point       # unpacking
rgb = (255, 128, 0)
```

## Sets

Unordered, unique elements. Fast membership and set algebra.

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

a | b   # {1,2,3,4,5,6}  union
a & b   # {3,4}            intersection
a - b   # {1,2}            difference
a ^ b   # {1,2,5,6}        symmetric difference

set([1, 2, 2, 3, 3, 3])  # {1,2,3} — deduplication
```

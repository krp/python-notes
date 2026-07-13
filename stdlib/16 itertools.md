# itertools

Composable iterator tools. The building blocks for generator pipelines ([[12 Generators]]). Pure functions, lazy evaluation, memory O(1). Standard library.

## Infinite iterators

```python
from itertools import count, cycle, repeat

count(10)        # 10, 11, 12, ... forever
count(10, 2)     # 10, 12, 14, ... step by 2
cycle("ABC")     # A, B, C, A, B, C, ... forever
repeat("x", 3)   # x, x, x
```

## chain — flatten iterables

```python
from itertools import chain

chain("ab", "cd")            # a, b, c, d
chain.from_iterable([[1,2], [3,4]])  # 1, 2, 3, 4
```

## islice — slicing on any iterator

```python
from itertools import islice

islice(range(100), 10)       # first 10: 0..9
islice(range(100), 10, 20)   # 10..19
islice(range(100), 10, 50, 5)  # 10, 15, 20, 25, 30, 35, 40, 45
```

## groupby — group consecutive elements

Keys must be contiguous. Sort first if data isn't grouped.

```python
from itertools import groupby

data = [("cat", 1), ("cat", 2), ("dog", 1), ("dog", 2), ("cat", 3)]
for key, group in groupby(data, key=lambda x: x[0]):
    items = list(group)
    print(f"{key}: {items}")
# cat: [('cat', 1), ('cat', 2)]
# dog: [('dog', 1), ('dog', 2)]
# cat: [('cat', 3)]  ← separate group — not contiguous with first "cat"
```

## accumulate — running totals

```python
from itertools import accumulate
import operator

list(accumulate([1,2,3,4]))              # [1, 3, 6, 10]  (sum)
list(accumulate([1,2,3,4], operator.mul))  # [1, 2, 6, 24]  (product)
```

## takewhile / dropwhile — split on predicate

```python
from itertools import takewhile, dropwhile

nums = [1, 3, 5, 2, 4, 6]
list(takewhile(lambda x: x < 5, nums))   # [1, 3]  — take UNTIL condition fails
list(dropwhile(lambda x: x < 5, nums))   # [5, 2, 4, 6]  — drop UNTIL, keep rest
```

## product — cartesian product

```python
from itertools import product

list(product("AB", "xy"))  # [('A','x'), ('A','y'), ('B','x'), ('B','y')]
list(product(range(2), repeat=3))  # all 8 binary triples
```

## combinations / permutations

```python
from itertools import combinations, permutations

list(combinations("ABC", 2))   # [('A','B'), ('A','C'), ('B','C')] — order irrelevant
list(permutations("AB", 2))    # [('A','B'), ('B','A')] — order matters
```

## tee — duplicate an iterator

Consumes the original. Use when you need multiple passes over a generator.

```python
from itertools import tee

it1, it2 = tee(range(5), 2)
list(it1)  # [0, 1, 2, 3, 4]
list(it2)  # [0, 1, 2, 3, 4]  — second copy
```

## pairwise — sliding window (Python 3.10+)

Yields successive overlapping pairs. Great for computing deltas between adjacent elements.

```python
from itertools import pairwise

list(pairwise("ABCDE"))  # [('A','B'), ('B','C'), ('C','D'), ('D','E')]

# Compute adjacent differences
deltas = [b - a for a, b in pairwise([10, 15, 13, 20])]
# [5, -2, 7]

# Detect increases
increases = sum(1 for a, b in pairwise(measurements) if b > a)
```

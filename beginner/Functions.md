# Functions

Parameters, variadic args, keyword-only, mutable default gotcha, lambdas.

```python
def add(a, b):
    return a + b

add(2, 3)  # 5
```

## Typed signatures with defaults

```python
def greet(name: str, greeting: str = "Hello") -> str:
    return f"{greeting}, {name}!"

greet("Alice")              # "Hello, Alice!"
greet("Bob", greeting="Hi") # "Hi, Bob!"
```

## `*args` — variable positional

Collects extra positional arguments into a tuple.

```python
def sum_all(*nums: int) -> int:
    return sum(nums)

sum_all(1, 2)       # 3
sum_all(1, 2, 3, 4) # 10
```

## `**kwargs` — variable keyword

Collects extra keyword arguments into a dict.

```python
def build_tags(**tags: str) -> dict[str, str]:
    return dict(tags)

build_tags(env="prod", app="myapp")  # {'env': 'prod', 'app': 'myapp'}
```

## Keyword-only arguments (`*`)

Everything after `*` must be passed by keyword. Self-documenting.

```python
def create_bucket(name: str, *, versioned: bool = True, encrypted: bool = True) -> str:
    return f"{name} (versioned={versioned}, encrypted={encrypted})"

create_bucket("videos", encrypted=False)
```

## Mutable default gotcha

Default values are evaluated ONCE at definition time. Never use `[]` or `{}`.

```python
# BAD — shared list across all calls
def bad_append(item: str, items: list[str] = []) -> list[str]:
    items.append(item)
    return items

bad_append("a")  # ['a']
bad_append("b")  # ['a', 'b']  ← surprise!

# GOOD — fresh list each call
def good_append(item: str, items: list[str] | None = None) -> list[str]:
    if items is None:
        items = []
    items.append(item)
    return items

good_append("a")  # ['a']
good_append("b")  # ['b']  ← correct
```

## Lambdas

One-expression anonymous functions. Useful for sort keys and filter predicates.

```python
nums = [3, 1, 4, 1, 5]
nums.sort(key=lambda n: -n)               # [5, 4, 3, 1, 1]
list(filter(lambda n: n > 2, nums))       # [5, 4, 3]
```

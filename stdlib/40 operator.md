# operator

Functional access to Python operators. Replaces lambdas for simple attribute/item access. Standard library.

## itemgetter — extract items by key/index

```python
from operator import itemgetter

videos = [
    {"title": "Cat", "views": 15000},
    {"title": "Dog", "views": 8200},
    {"title": "Bird", "views": 34000},
]

# Sort by views (replaces lambda x: x["views"])
videos.sort(key=itemgetter("views"), reverse=True)

# Extract multiple fields
get_title_views = itemgetter("title", "views")
for v in videos:
    title, views = get_title_views(v)

# Index-based (list/tuple/string)
first_and_last = itemgetter(0, -1)
first_and_last("hello")  # ('h', 'o')
```

## attrgetter — extract attributes

```python
from operator import attrgetter

class Video:
    def __init__(self, title, views):
        self.title = title
        self.views = views

videos = [Video("Cat", 15000), Video("Dog", 8200)]

# Sort by attribute (replaces lambda x: x.views)
videos.sort(key=attrgetter("views"))

# Multiple attributes
get_name_and_size = attrgetter("name", "st_size")
for f in Path(".").iterdir():
    name, size = get_name_and_size(f.stat())
```

## methodcaller — call methods with args

```python
from operator import methodcaller

# Replace lambda s: s.upper()
upper = methodcaller("upper")
upper("hello")  # "HELLO"

# With arguments
replace_dash = methodcaller("replace", "-", "_")
replace_dash("my-bucket-name")  # "my_bucket_name"

# Multiple calls
words = ["cat", "   Dog  ", "BIRD"]
clean_words = list(map(methodcaller("strip", " "), words))
```

## Why operator over lambda

```python
# Lambda — works, but verbose
videos.sort(key=lambda v: v["views"])

# itemgetter — more concise, slightly faster (C implementation)
videos.sort(key=itemgetter("views"))
```

`itemgetter` and `attrgetter` are implemented in C. They're faster than equivalent lambdas and more readable for simple access patterns. For complex logic, use a lambda or named function.

## Common patterns

```python
# Sort by nested key
data.sort(key=itemgetter("user", "score"))

# Group by attribute
from itertools import groupby
data.sort(key=attrgetter("category"))
for cat, items in groupby(data, attrgetter("category")):
    print(cat, list(items))
```

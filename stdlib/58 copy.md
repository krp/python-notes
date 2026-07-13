# copy

Shallow and deep copy. Standard library.

## Shallow copy

```python
import copy

a = [1, 2, [3, 4]]
b = list(a)           # shallow copy (equivalent to a.copy(), a[:])
c = copy.copy(a)      # same thing

a is b                # False — different list objects
a[2] is b[2]          # True — nested list is SHARED
b[2].append(5)        # modifies a's nested list too!
a                     # [1, 2, [3, 4, 5]]
```

A shallow copy creates a new container but shares the contained objects. `list.copy()`, `dict.copy()`, `set.copy()`, and slicing (`a[:]`) all do shallow copies.

## Deep copy

```python
d = copy.deepcopy(a)
a[2] is d[2]          # False — nested list is COPIED too
d[2].append(6)        # only affects d
a                     # [1, 2, [3, 4, 5]]  — unchanged
```

Recursively copies everything. Slow for large object graphs. Handles circular references correctly.

## The default-argument gotcha

```python
def process(items: list | None = None):
    if items is None:
        items = []
    # ...
```

This is the idiomatic Python fix for mutable defaults. You could also do:

```python
def process(items=None):
    items = copy.copy(items) if items is not None else []
```

But `None` default + conditional is preferred — it's clearer and doesn't require `import copy`.

## When deep copy is the wrong tool

- **Dataclasses with `replace()`**: use `dataclasses.replace(obj, field=new_value)` for immutable updates
- **Pydantic models**: use `model.model_copy(deep=True)` or `model.model_dump()` + reconstruct
- **Configuration objects**: compose via `|` merging (dicts) or `defaults | overrides`
- **Performance-critical paths**: deep copy is recursive and expensive. Restructure to avoid it.

## When deep copy IS the right tool

- Undo/redo systems (snapshot state before mutation)
- Isolating test fixtures (don't mutate shared state across tests)
- Recursive algorithms (copy a maze/cell state before exploring each branch)

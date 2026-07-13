# Ellipsis, pass, and Stubs

Three ways to say "nothing here yet." They serve different purposes.

## `...` (ellipsis)

A singleton object. Used as a placeholder in stubs, abstract methods, and type hints. Evaluates to `Ellipsis`. Preferred over `pass` for "to be implemented" — it signals intent, not just syntactic necessity.

```python
# Abstract methods
class Shape:
    def area(self) -> float: ...    # "implement me"

# Protocol stubs
class Storable:
    def to_dict(self) -> dict: ...

# Type hints for variadic tuples
type VideoTags = tuple[str, ...]    # tuple of strings, any length

# NumPy-style multidimensional slicing
arr = np.zeros((10, 10, 10))
arr[..., 0]   # all rows, all columns, first depth slice
```

## `pass`

A no-op statement. Required by Python's syntax when a block must exist but does nothing. Use when the emptiness is permanent, not temporary.

```python
class EmptyBase:
    pass       # intentionally has no methods

try:
    risky()
except ValueError:
    pass       # intentionally ignore this error

for _ in range(10):
    pass       # placeholder during development
```

## When to use which

| | `...` | `pass` |
|---|---|---|
| Abstract method body | ✓ Preferred | Works but less idiomatic |
| Empty class | Overkill | ✓ |
| Exception suppression | No | ✓ |
| Type hint placeholder | ✓ (tuple[str, ...]) | No |
| "Not implemented yet" | ✓ | ✓ |

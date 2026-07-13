# Assertions

Runtime sanity checks. Fail fast when invariants are violated. NOT for input validation — assertions can be disabled.

## assert statement

```python
def upload(bucket: str, key: str) -> None:
    assert bucket, "bucket name must not be empty"
    assert not key.startswith("/"), f"key must be relative: {key}"
    # ... proceed ...
```

If the condition is `False`, `AssertionError` is raised with the optional message. If `True`, nothing happens — zero runtime cost when the condition holds.

## When to use

Use for INVARIANTS — things that MUST be true if the code is correct:

```python
def binary_search(arr: list[int], target: int) -> int:
    assert all(arr[i] <= arr[i+1] for i in range(len(arr)-1)), "array must be sorted"
    ...

def pop_min(heap: list[int]) -> int:
    result = heap[0]
    heap[0] = heap.pop()
    _sift_down(heap, 0)
    assert is_valid_heap(heap), "heap invariant violated"
    return result
```

## When NOT to use

NOT for user input validation, file existence checks, or network availability. These are expected failure modes, not programmer errors:

```python
# WRONG — user input
assert len(username) >= 3, "Username too short"   # disabled with -O!

# RIGHT
if len(username) < 3:
    raise ValueError("Username too short")
```

## Disabling assertions

```bash
python3 -O script.py     # all assert statements are stripped
python3 -OO script.py    # also strips docstrings
```

Production code often runs with `-O`. Never rely on assertions for logic that must always execute.

## Debug-level assertions

```python
DEBUG = True

if DEBUG:
    assert expensive_check(data), "Data integrity failed"
```

Conditional assertion avoids the cost of the check expression in production. The `assert` itself is free (Python optimizes it to a no-op with `-O`), but the check expression is still evaluated.

## assert vs raise

```python
# assert: "this can't happen if the code is correct"
assert len(stack) > 0, "pop from empty stack"

# raise: "this is a valid error path the caller should handle"
if not stack:
    raise IndexError("pop from empty stack")
```

Rule of thumb: if the condition being false means there's a bug in YOUR code, use `assert`. If it's a valid runtime condition the CALLER might trigger, use `raise`.

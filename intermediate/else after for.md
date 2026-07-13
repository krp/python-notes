# else after for/while

Python's most surprising feature. `else` after a loop runs when the loop completes WITHOUT a `break`.

## The pattern

```python
# Search with else — "not found" handling
for item in items:
    if matches(item, target):
        print(f"Found: {item}")
        break
else:
    print("Not found")
```

The `else` runs only if the loop was never broken. This replaces the `found = False; if not found:` pattern.

## Why "else"?

The name is unfortunate. Think of it as "nobreak" — `else` runs when the loop finishes without interruption. It does NOT mean "if the loop was empty."

```python
# else DOES run here (loop completed, no break)
for x in []:
    print(x)
else:
    print("done")  # this prints!
```

## while + else

```python
# Retry with else
attempt = 0
while attempt < 3:
    try:
        result = flaky_operation()
        break
    except ConnectionError:
        attempt += 1
else:
    raise RuntimeError("All retries exhausted")
```

## When to use

Use when the loop serves a search/validation purpose:

```python
# Check all items pass validation
def all_valid(items):
    for item in items:
        if not validate(item):
            return False
    return True

# With else — slightly clearer
def all_valid(items):
    for item in items:
        if not validate(item):
            break
    else:
        return True
    return False
```

## When NOT to use

Don't use `else` when the loop is purely for side effects. It adds confusion without value:

```python
# BAD — else has no logical connection to the loop
for item in items:
    process(item)
else:
    cleanup()  # why is this tied to the loop?

# GOOD — cleanup always happens, just use a function
def process_all(items):
    for item in items:
        process(item)
    cleanup()
```

## The mental model

```python
for item in items:       # try:
    if condition:         #     if condition:
        break             #         raise Found()
else:                    # except Found:
    handle_not_found()   #     pass
                         # else:
                         #     handle_not_found()
```

Loop-else is try/except/else for break. Slatkin (Effective Python #12) recommends it for search patterns specifically.

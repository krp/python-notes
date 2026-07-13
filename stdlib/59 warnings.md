# warnings

Non-fatal alerts. Deprecation notices, suspicious usage, configuration issues. Standard library.

## Basic warning

```python
import warnings

def old_function():
    warnings.warn("old_function is deprecated, use new_function", DeprecationWarning)
    # ... continue normally ...

old_function()  # prints warning, keeps running
```

Unlike exceptions, warnings don't stop execution. The caller sees the message, the program continues.

## Warning categories

```python
warnings.warn("...", UserWarning)           # default category
warnings.warn("...", DeprecationWarning)    # deprecated API
warnings.warn("...", PendingDeprecationWarning)  # will be deprecated
warnings.warn("...", SyntaxWarning)         # dubious syntax
warnings.warn("...", RuntimeWarning)        # dubious runtime behavior
warnings.warn("...", FutureWarning)         # behavior will change
warnings.warn("...", ImportWarning)         # import issues
warnings.warn("...", ResourceWarning)       # resource cleanup (e.g., unclosed file)
```

Use `DeprecationWarning` for public API changes. Use `FutureWarning` for behavior changes (not API removal). Use `UserWarning` for everything else.

## Controlling warnings

```python
# Turn all warnings into errors (find them)
warnings.filterwarnings("error")

# Ignore a specific category
warnings.filterwarnings("ignore", category=DeprecationWarning)

# Show warnings only once per location
warnings.filterwarnings("once")

# Default behavior: show first occurrence per location
warnings.filterwarnings("default")
```

```bash
# Command line
python3 -W error my_script.py      # all warnings → errors
python3 -W ignore::DeprecationWarning  # ignore deprecation warnings
python3 -W once                     # show each warning only once
```

## Stack level

Warnings point to the calling code, not the warning site:

```python
# lib.py
def old_api():
    warnings.warn("deprecated", DeprecationWarning, stacklevel=2)
    # stacklevel=2 → points to caller of old_api, not this line
    # stacklevel=1 → points here (wrong)
    # stacklevel=3 → points to caller of caller

# app.py
old_api()  # warning points here with stacklevel=2
```

`stacklevel=2` is the standard for library code. It makes the warning point to the user's code that called your deprecated function, not your library internals.

## Library author pattern

```python
import warnings

def new_function(x, *, y=None):
    ...

def old_function(x, y):
    warnings.warn(
        "old_function is deprecated. Use new_function(x, y=...) instead.",
        DeprecationWarning,
        stacklevel=2,
    )
    return new_function(x, y=y)
```

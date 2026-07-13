# glob and fnmatch

File pattern matching. Unix-style wildcards. Standard library.

## glob — find files matching a pattern

```python
import glob

# All Python files in current directory
glob.glob("*.py")
# ['main.py', 'utils.py', 'test_main.py']

# Recursive (Python 3.5+)
glob.glob("**/*.py", recursive=True)
# ['main.py', 'src/utils.py', 'tests/test_main.py']

# Generator (Python 3.13+) — memory efficient for huge directories
for path in glob.iglob("**/*.csv", recursive=True):
    process(path)
```

## fnmatch — match a filename against a pattern

```python
import fnmatch

fnmatch.fnmatch("main.py", "*.py")       # True
fnmatch.fnmatch("main.pyc", "*.py")      # False
fnmatch.fnmatch("test_main.py", "test_*") # True

# Case-insensitive
fnmatch.fnmatchcase("Main.PY", "*.py")   # False (case-sensitive)
fnmatch.filter(["main.py", "Main.PY"], "*.py")  # ['main.py']
```

## Patterns

| Pattern | Matches |
|---|---|
| `*` | Everything except `/` |
| `?` | Any single character except `/` |
| `[abc]` | One character in the set |
| `[!abc]` | One character NOT in the set |
| `**` | Everything including `/` (recursive) |

## pathlib alternative (preferred)

```python
from pathlib import Path

# glob equivalent
list(Path(".").glob("*.py"))
list(Path(".").rglob("*.py"))    # recursive **/*.py

# fnmatch equivalent
p = Path("main.py")
p.match("*.py")                   # True
```

Prefer `pathlib.Path.glob()` and `Path.match()` over `glob` and `fnmatch`. They return `Path` objects, chain with other pathlib operations, and handle cross-platform path separators. The `glob` module exists for legacy code and cases where you need pattern strings without filesystem objects.

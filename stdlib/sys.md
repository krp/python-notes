# sys

Interpreter state. Command-line args, standard streams, exit codes, import path. Standard library.

## Command-line arguments

```python
import sys

script_name = sys.argv[0]      # "myscript.py"
first_arg = sys.argv[1]        # first CLI argument (IndexError if none)
all_args = sys.argv[1:]        # list of all arguments

# For real CLI parsing, use argparse (note 22)
```

## Standard streams

```python
sys.stdin           # file object for input
sys.stdout          # file object for output
sys.stderr          # file object for errors

# Read all input
data = sys.stdin.read()

# Line by line
for line in sys.stdin:
    print(line.strip())

# Write to stderr
print("Error!", file=sys.stderr)

# Binary output (bypass text encoding)
sys.stdout.buffer.write(b"binary data\n")
```

## Exit codes

```python
sys.exit(0)          # success
sys.exit(1)          # generic error
sys.exit("message")  # prints message to stderr, exit code 1
```

Non-zero exit codes signal failure to the shell. Use 0 for success, 1 for error, 2 for usage/misuse (argparse convention). `sys.exit()` raises `SystemExit` — catch it if you need cleanup, but normally let it propagate.

## Import path

```python
sys.path            # list of directories searched for imports
sys.path.insert(0, "/my/packages")  # add custom location

# PYTHONPATH equivalent
# export PYTHONPATH=/my/packages:$PYTHONPATH
```

## Interpreter info

```python
sys.version         # "3.14.0 (main, Oct  7 2025, ...)"
sys.version_info    # sys.version_info(major=3, minor=14, micro=0)
sys.platform        # "darwin" (macOS), "linux", "win32"
sys.maxsize         # max integer for this platform
sys.getrecursionlimit()
sys.setrecursionlimit(2000)
```

```python
# Feature detection
if sys.version_info >= (3, 12):
    from typing import override
else:
    from typing_extensions import override
```

## sys.modules

The import cache. See Import Machinery (coredev/).

```python
import sys, json
sys.modules["json"]  # the json module object
len(sys.modules)     # everything that's been imported so far
```

## Other useful attributes

```python
sys.executable       # path to Python interpreter
sys.prefix           # installation prefix
sys.byteorder        # "little" or "big"
sys.getsizeof(obj)   # memory size of object (shallow)
sys.getrefcount(obj) # reference count (debugging only)
```

`sys.getsizeof` is shallow — it returns the object's own memory, not objects it references. A list of 1000 items reports 8000 bytes for the list itself, but each item has its own allocation.

# pdb + breakpoint()

Python's built-in debugger. Post-mortem inspection, breakpoints, step-through. No IDE required.

## breakpoint() — Python 3.7+

Drop `breakpoint()` anywhere. Stops execution and drops into pdb. Configure via `PYTHONBREAKPOINT` env var.

```python
def process(items: list[int]) -> int:
    total = 0
    for item in items:
        breakpoint()          # stops here — inspect item, total, etc.
        total += item
    return total
```

At the prompt: `h` for help, `n` for next line, `s` to step into, `c` to continue, `p item` to print, `pp locals()` for all locals, `q` to quit.

## pdb.set_trace()

The pre-3.7 equivalent. Same behavior.

```python
import pdb; pdb.set_trace()
```

## Post-mortem debugging

When a script crashes, inspect the state at the point of failure:

```python
import pdb, traceback, sys

def main():
    try:
        broken_function()
    except Exception:
        traceback.print_exc()
        pdb.post_mortem(sys.exc_info()[2])   # inspect the dead frame
```

Or run a script under pdb from the command line:

```bash
python3 -m pdb my_script.py
```

The debugger starts before the first line. Use `c` to run until the first exception or breakpoint.

## Key commands

| Command | Action |
|---|---|
| `n` | Next line (step over) |
| `s` | Step into function call |
| `c` | Continue until next breakpoint |
| `r` | Continue until current function returns |
| `l` | List source around current line |
| `ll` | List entire current function |
| `p expr` | Print expression |
| `pp expr` | Pretty-print expression |
| `w` | Show call stack (where am I?) |
| `u` / `d` | Move up/down the call stack |
| `b lineno` | Set breakpoint at line |
| `b file:lineno` | Set breakpoint in another file |
| `q` | Quit |

## .pdbrc

Commands in `~/.pdbrc` run on every pdb start:

```
aliaspl pp locals()
```

# atexit

Register cleanup functions to run at interpreter shutdown. Standard library.

## Basic usage

```python
import atexit

def cleanup():
    print("Cleaning up...")
    db.close()
    temp_dir.cleanup()

atexit.register(cleanup)

# Normal exit → cleanup runs
# sys.exit() → cleanup runs
# Unhandled exception → cleanup runs
# os._exit() → cleanup does NOT run (hard exit)
# SIGKILL → cleanup does NOT run
```

Functions run in LIFO order (last registered, first called). Good for: closing database connections, removing temp files, flushing logs, saving state.

## With parameters

```python
def remove_file(path: str):
    os.remove(path)

atexit.register(remove_file, "/tmp/work.dat")

# Or with partial
from functools import partial
atexit.register(partial(os.remove, "/tmp/work.dat"))
```

## Multiple registrations

```python
atexit.register(lambda: print("third"))
atexit.register(lambda: print("second"))
atexit.register(lambda: print("first"))
# On exit: first, second, third (LIFO)
```

## When atexit beats context managers

```python
# Context manager — good when scope is clear
with TemporaryDirectory() as tmp:
    work(tmp)

# atexit — good when scope is the entire process lifetime
atexit.register(lambda: os.remove(lock_file))
main_loop()  # runs until signal or crash
```

Use `atexit` for process-level cleanup that doesn't fit in a `with` block: lock files, PID files, global connections. Use context managers for everything else — they're more predictable and testable.

## atexit and threads

`atexit` functions run in the main thread AFTER all non-daemon threads have stopped. If your cleanup needs something from a thread, the thread must be `.join()`ed first. Daemon threads are killed without cleanup.

## Unregister

```python
def no_longer_needed():
    ...

atexit.register(no_longer_needed)
atexit.unregister(no_longer_needed)  # cancel
```

Rarely used — usually you just let it run. Useful when cleanup is conditional and you determine mid-flight that it's not needed.

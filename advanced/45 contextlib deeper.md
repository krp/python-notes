# contextlib — Beyond `__enter__`/`__exit__`

Small utilities that make context managers more useful. Standard library.

## suppress — ignore specific exceptions

```python
from contextlib import suppress

# Instead of try/except/pass
with suppress(FileNotFoundError):
    os.remove("temp_file.txt")

# Multiple exceptions
with suppress(KeyError, IndexError):
    value = data[key][index]
```

Cleaner than empty `except` blocks. Explicit about WHICH exceptions are ignored. The exception is caught and discarded silently.

## redirect_stdout / redirect_stderr

```python
import io
from contextlib import redirect_stdout

# Capture print output
buf = io.StringIO()
with redirect_stdout(buf):
    print("Hello, world!")
    print("Goodbye!")

output = buf.getvalue()  # "Hello, world!\nGoodbye!\n"

# Combine: capture + assert in tests
def test_output():
    buf = io.StringIO()
    with redirect_stdout(buf):
        my_function()
    assert "expected output" in buf.getvalue()
```

No need to mock `sys.stdout`. Thread-safe — uses context-local storage.

## closing — ensure .close() is called

```python
from contextlib import closing
from urllib.request import urlopen

# Objects with .close() but no __enter__/__exit__
with closing(urlopen("https://example.com")) as page:
    data = page.read()
# page.close() called automatically
```

For objects that have `.close()` but predate the context manager protocol. Modern libraries implement `__enter__`/`__exit__` directly.

## nullcontext — optional context managers

```python
from contextlib import nullcontext

def process(lock=None):
    ctx = lock if lock is not None else nullcontext()
    with ctx:
        # Always runs as a context block
        do_work()
```

When you need a context manager that may or may not be provided. `nullcontext()` satisfies the `with` protocol but does nothing.

## ExitStack — dynamic context managers

```python
from contextlib import ExitStack

def process_files(paths: list[str]):
    with ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        # All files are open. On exit, ALL are closed in reverse order.
        # If any open() fails, already-opened files are cleaned up.
        for f in files:
            process(f.readline())
```

Use when the number of context managers isn't known until runtime. `ExitStack` guarantees all entered contexts are exited in LIFO order. If an `enter_context` fails, already-entered contexts are cleaned up — no resource leaks.

## asynccontextmanager (Python 3.7+)

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def database_connection(url: str):
    conn = await create_connection(url)
    try:
        yield conn
    finally:
        await conn.close()

async with database_connection("postgres://...") as db:
    await db.execute("SELECT ...")
```

Async version of `@contextmanager`. `yield` splits setup from teardown. `try/finally` ensures cleanup even on exceptions.

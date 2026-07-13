# iter(func, sentinel)

The two-argument form of `iter`. Calls `func()` repeatedly until it returns `sentinel`. Reads until a marker value.

## The pattern

```python
# Read fixed-size blocks from a file
with open("data.bin", "rb") as f:
    for block in iter(lambda: f.read(4096), b""):
        process(block)
```

`f.read(4096)` is called until it returns `b""` (EOF). No `while True` loop, no `break` on sentinel. The logic is self-contained in the `iter()` call.

## Without iter(func, sentinel)

```python
# Manual — noisier
while True:
    block = f.read(4096)
    if not block:
        break
    process(block)
```

## Socket reading

```python
import socket

def recv_all(sock, buffer_size=4096):
    parts = []
    for data in iter(lambda: sock.recv(buffer_size), b""):
        parts.append(data)
    return b"".join(parts)
```

## Interactive input

```python
# Read lines until empty line (or EOF)
for line in iter(input, ""):
    print(f">> {line}")
```

Stops when the user presses Enter on an empty line (or EOF).

## Why this matters

This pattern appears in Beazley's Cookbook as "Reading Lines with a Sentinel." It's a small syntax feature that eliminates a class of while-true-break loops. Use it when you have a callable that returns a marker value to signal completion.

The sentinel value is NOT yielded — it stops the iteration. `iter(f.read, b"")` yields all non-empty blocks but never yields the empty block.

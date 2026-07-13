# mmap

Memory-mapped file I/O. Treat a file as if it's in memory. The OS handles loading/caching. Standard library.

## Basic usage

```python
import mmap

with open("large_file.dat", "r+b") as f:
    with mmap.mmap(f.fileno(), 0) as mm:
        # Read — like bytes
        header = mm[0:16]

        # Search — like bytes
        idx = mm.find(b"NEEDLE")

        # Write — modifies the file
        mm[0:4] = b"MAGI"

        # Slice — creates a new mmap view (not a copy)
        chunk = mm[1000:2000]
```

Changes to the mmap are written back to the file. The OS handles page-in/page-out — you don't load the whole file into memory.

## When mmap wins

```python
# Without mmap — loads 4GB into RAM
with open("huge.bin", "rb") as f:
    data = f.read()            # 4GB allocation
    idx = data.find(b"needle")

# With mmap — near-zero RAM
with open("huge.bin", "r+b") as f:
    with mmap.mmap(f.fileno(), 0) as mm:
        idx = mm.find(b"needle")  # OS pages in only what's needed
```

Use when: files are larger than RAM, multiple processes need shared memory, or you need random access to a file without loading it entirely.

## Access modes

| Mode | File mode | Can read | Can write |
|---|---|---|---|
| `ACCESS_READ` | `rb` | Yes | No |
| `ACCESS_WRITE` | `r+b` | Yes | Yes (flush to disk) |
| `ACCESS_COPY` | `rb` | Yes | Yes (in memory only, no disk flush) |

## Anonymous mmap (shared memory)

```python
import mmap

# Parent
mm = mmap.mmap(-1, 4096, tagname="shared")
mm.write(b"Hello from parent")

# Child (different process)
mm = mmap.mmap(-1, 4096, tagname="shared")
print(mm.read(18))  # b"Hello from parent"
```

Shared memory between processes without `multiprocessing.Queue` overhead. Both processes see the same physical pages. Needs synchronization (use `multiprocessing.Lock` around reads/writes).

## Not for everything

mmap is slow for sequential access (page fault per new page, ~4KB granularity). Regular `read()` with buffering is faster for linear scans. Use mmap for random access to large files, shared memory, and read-heavy workloads where you can't fit the file in RAM.

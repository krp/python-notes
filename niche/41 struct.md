# struct — Binary Data

Pack and unpack C structs to/from bytes. Fixed-size, deterministic layout. Standard library.

## Packing (values → bytes)

```python
import struct

# Pack integers into bytes
struct.pack(">I", 42)          # b'\x00\x00\x00*'  (big-endian 32-bit)
struct.pack("<I", 42)          # b'*\x00\x00\x00'  (little-endian 32-bit)
struct.pack(">H", 256)         # b'\x01\x00'       (big-endian 16-bit)
struct.pack(">Q", 2**63 - 1)   # b'\x7f\xff\xff\xff\xff\xff\xff\xff'  (64-bit)

# Multiple values
struct.pack(">II", 1, 2)       # b'\x00\x00\x00\x01\x00\x00\x00\x02'

# Strings
struct.pack(">4s", b"cat")     # b'cat\x00'  (4-byte fixed string, null-padded)
```

## Unpacking (bytes → values)

```python
data = b'\x00\x00\x00*\x01\x00'

struct.unpack(">IH", data)     # (42, 256)  — 32-bit int + 16-bit short

# Use calcsize for buffer sizing
struct.calcsize(">IH")         # 6 bytes

# Iterating over repeated structs
header_fmt = ">II"
header_size = struct.calcsize(header_fmt)
for i in range(0, len(data), header_size):
    a, b = struct.unpack_from(header_fmt, data, offset=i)
```

## Format characters

| Char | C type | Python type | Size |
|---|---|---|---|
| `b` | `signed char` | int | 1 |
| `B` | `unsigned char` | int | 1 |
| `h` | `short` | int | 2 |
| `H` | `unsigned short` | int | 2 |
| `i` | `int` | int | 4 |
| `I` | `unsigned int` | int | 4 |
| `q` | `long long` | int | 8 |
| `Q` | `unsigned long long` | int | 8 |
| `f` | `float` | float | 4 |
| `d` | `double` | float | 8 |
| `s` | `char[]` | bytes | variable |
| `?` | `_Bool` | bool | 1 |

## Endianness

| Prefix | Meaning | Use case |
|---|---|---|
| `>` | Big-endian | Network protocols, most file formats |
| `<` | Little-endian | x86/ARM native, performance |
| `@` | Native (default) | Same-machine communication |
| `!` | Network (always big-endian) | Portable protocols |

## Common patterns

```python
# MNIST IDX file header (magic + dimensions)
magic, num_items, rows, cols = struct.unpack(">IIII", f.read(16))

# Git packfile object header (type + size in variable-length encoding)
# PNG chunk (length + type + data + CRC)
length, = struct.unpack(">I", f.read(4))
chunk_type = f.read(4)

# IPv4 header parsing
version_ihl, dscp, total_len = struct.unpack("!BBH", data[:4])
```

## When to use

Binary file formats (images, archives, serialized data), network protocols, interop with C libraries. For general serialization, use `json` or `pickle`. For performance-critical binary I/O, `struct` + `memoryview` is the fastest pure-Python path.

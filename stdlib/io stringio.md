# io.StringIO / BytesIO

In-memory file objects. Treat strings or bytes like file handles. Essential for testing. Standard library.

## StringIO — string as file

```python
from io import StringIO

# Write to string
buf = StringIO()
buf.write("Hello, ")
buf.write("world!")
print(buf.getvalue())  # "Hello, world!"

# Read from string
buf = StringIO("line1\nline2\nline3\n")
for line in buf:
    print(line.strip())

# Replace a real file in tests
def process_csv(file_handle):
    return [line.strip().split(",") for line in file_handle]

# Test without a real file:
buf = StringIO("a,1\nb,2\nc,3\n")
result = process_csv(buf)
assert result == [["a", "1"], ["b", "2"], ["c", "3"]]
```

## BytesIO — bytes as file

```python
from io import BytesIO

# Capture binary output
buf = BytesIO()
buf.write(b"\x00\x01\x02\x03")
print(buf.getvalue())  # b'\x00\x01\x02\x03'

# Read binary data from memory
import struct
buf = BytesIO(struct.pack(">II", 100, 200))
header = buf.read(8)
a, b = struct.unpack(">II", header)
```

## Redirect stdout for testing

```python
import io, sys

def test_output():
    captured = io.StringIO()
    sys.stdout = captured
    print("Hello, world!")
    sys.stdout = sys.__stdout__  # restore

    assert captured.getvalue() == "Hello, world!\n"
```

Better approach: `contextlib.redirect_stdout` (see contextlib note).

## Why this matters

Every function that takes a file handle should work with `StringIO`/`BytesIO`. This makes functions testable without temp files, mock filesystems, or real network I/O.

```python
def upload_to_s3(bucket, key, fileobj):
    s3.upload_fileobj(fileobj, bucket, key)

# Test with in-memory data:
buf = BytesIO(b"test data")
upload_to_s3("bucket", "key", buf)

# Or in production:
with open("large_file.dat", "rb") as f:
    upload_to_s3("bucket", "key", f)
```

Same function, same interface. `StringIO`/`BytesIO` and real files are interchangeable — they share the `IOBase` ABC.

# Bytes, Str, and Unicode

Text vs bytes. The Unicode sandwich. Why `UnicodeDecodeError` happens and how to avoid it. Standard library.

## str vs bytes

```python
# str — Unicode text (human-readable)
text: str = "café"
len(text)        # 4  (code points, not bytes)
text.encode()    # b'caf\xc3\xa9'  (5 bytes in UTF-8)

# bytes — raw 8-bit values (machine-readable)
data: bytes = b"hello"
data[0]          # 104  (integer, not a character!)
len(data)        # 5
data.decode()    # "hello"
```

`str` is for text. `bytes` is for binary data, network protocols, and file formats. They're not interchangeable — `"hello" + b"world"` is a TypeError.

## The Unicode sandwich

Decode bytes to str at the boundary. Work with str throughout. Encode back to bytes at the output boundary.

```python
# READ: bytes → str
with open("data.csv", "rb") as f:
    raw = f.read()
text = raw.decode("utf-8")

# PROCESS: str only
lines = text.split("\n")
parsed = [line.split(",") for line in lines]

# WRITE: str → bytes
output = "\n".join(",".join(row) for row in parsed)
with open("output.csv", "wb") as f:
    f.write(output.encode("utf-8"))
```

Bytes on the outside, text on the inside. This is Fluent Python's Chapter 4 in one pattern.

## Encoding detection

```python
# Always specify encoding explicitly
data.decode("utf-8")
data.decode("latin-1")   # all 256 byte values map to a character

# Unknown encoding — try common ones
import chardet  # third-party
result = chardet.detect(raw_bytes)
text = raw_bytes.decode(result["encoding"])
```

`utf-8` is the default and the right choice for 99% of cases. `latin-1`/`iso-8859-1` is lossless (every byte maps to a character) — useful for recovery when you don't know the encoding.

## bytearray — mutable bytes

```python
buf = bytearray(16)            # zero-filled
buf = bytearray(b"hello")      # from bytes
buf[0] = 72                     # mutate
buf.extend(b" world")           # append
buf += b"!"                     # concatenate
bytes(buf)                      # convert to immutable bytes
```

Use `bytearray` when building binary data incrementally — protocols, file formats, network packets. `bytes` is immutable like `str`.

## Common errors

```python
# UnicodeDecodeError — invalid byte sequence for encoding
b"\xff".decode("utf-8")  # Error!

# Fix: specify error handling
b"\xff".decode("utf-8", errors="replace")  # '�'
b"\xff".decode("utf-8", errors="ignore")   # '' (silent — dangerous)

# UnicodeEncodeError — character can't be encoded
"café".encode("ascii")  # Error! 'é' not in ASCII

# Fix: transliterate or replace
"café".encode("ascii", errors="xmlcharrefreplace")  # b'caf&#233;'
```

## When str/bytes confusion bites

```python
# File modes matter
open("file.txt")      # text mode → returns str
open("file.txt", "rb")  # binary mode → returns bytes

# Writing bytes to text stream
import sys
sys.stdout.buffer.write(b"binary output\n")  # bypass text encoding

# HTTP bodies are bytes
response = requests.get(url)
response.text   # str (decoded from Content-Type charset)
response.content  # bytes (raw)
```

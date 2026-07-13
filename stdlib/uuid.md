# uuid

Universally unique identifiers. Random or deterministic. Standard library.

## uuid4 — random UUID

```python
import uuid

id = uuid.uuid4()
str(id)         # "a8098c1a-f86e-11da-bd1a-00124fdbe841"
id.hex          # "a8098c1af86e11dabd1a00124fdbe841"
id.bytes        # 16 raw bytes
id.int          # huge integer representation
```

94 bits of randomness. Collision probability: negligible (2^94 space). The workhorse for distributed ID generation when you don't need ordering.

## uuid5 — namespaced (deterministic)

```python
# Same namespace + same name = same UUID every time
namespace = uuid.NAMESPACE_DNS
video_id = uuid.uuid5(namespace, "myapp/videos/cat.mp4")
# Always produces the same UUID for this input

# Use with URL namespace
uuid.uuid5(uuid.NAMESPACE_URL, "https://example.com/videos/42")
```

Uses SHA-1 under the hood. Deterministic — useful for content-addressed IDs where you want the same ID for the same content without storing a lookup table.

## uuid1 — time-based (ordered)

```python
uuid.uuid1()  # includes MAC address and timestamp — ordering, but privacy leak
```

Only use when you need time-ordered UUIDs AND don't mind exposing your MAC address. `uuid4` is the safe default.

## Common patterns

```python
# Generate and use
id = str(uuid.uuid4())                         # string form
id = uuid.uuid4().hex                           # 32-char hex (no dashes)
id = base64.urlsafe_b64encode(uuid.uuid4().bytes).decode().rstrip("=")  # 22-char URL-safe

# Primary keys (with uuid4)
import uuid
class Video:
    def __init__(self, title: str):
        self.id = str(uuid.uuid4())
        self.title = title

# Content-addressed (with uuid5)
def video_id(path: str) -> str:
    return str(uuid.uuid5(uuid.NAMESPACE_URL, f"https://example.com/{path}"))
```

## uuid4 vs auto-increment vs ULID

| | uuid4 | AUTO_INCREMENT | ULID |
|---|---|---|---|
| Ordered | No | Yes | Yes (ms precision) |
| Unique globally | Yes | No (per-table) | Yes |
| Size | 128 bits | 32/64 bits | 128 bits |
| URL-friendly | Yes (hex) | Yes | Yes (Crockford base32) |
| Library needed | No (stdlib) | DB-dependent | python-ulid |

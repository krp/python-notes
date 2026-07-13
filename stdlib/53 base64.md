# base64

Binary-to-text encoding. Transmit binary data in text protocols. Standard library.

## Basic encoding/decoding

```python
import base64

data = b"Hello, world!"

# Standard (RFC 4648, uses + and /)
enc = base64.b64encode(data)           # b'SGVsbG8sIHdvcmxkIQ=='
dec = base64.b64decode(enc)             # b'Hello, world!'
```

Base64 expands data by ~33% (3 bytes → 4 characters). The `==` padding indicates how many bytes the original was short of a multiple of 3.

## URL-safe variant

```python
# Standard: + and /  (breaks in URLs/query strings)
# URL-safe: - and _  (safe in URLs, no escaping needed)

url_enc = base64.urlsafe_b64encode(data)  # b'SGVsbG8sIHdvcmxkIQ=='
base64.urlsafe_b64decode(url_enc)          # b'Hello, world!'

# Without padding (common in JWTs)
base64.urlsafe_b64encode(data).rstrip(b"=")  # b'SGVsbG8sIHdvcmxkIQ'
```

Use `urlsafe_b64encode` for anything that goes in a URL, filename, or HTTP header. JWT tokens use unpadded URL-safe base64.

## Standard alphabets

```python
# Standard: A-Z a-z 0-9 + / =
base64.standard_b64encode(data)

# URL-safe: A-Z a-z 0-9 - _ =
base64.urlsafe_b64encode(data)
```

## Common patterns

```python
# HTTP Basic auth
import base64

credentials = base64.b64encode(b"user:pass").decode()
headers = {"Authorization": f"Basic {credentials}"}

# Data URIs
image_base64 = base64.b64encode(image_bytes).decode()
data_uri = f"data:image/png;base64,{image_base64}"

# Kubernetes secrets
echo -n "my-password" | base64   # bXktcGFzc3dvcmQ=

# JWT encoding (header.payload.signature)
def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()

header = b64url(json.dumps({"alg": "HS256"}).encode())
payload = b64url(json.dumps({"sub": "alice"}).encode())
# signature = b64url(hmac.new(key, f"{header}.{payload}".encode(), sha256).digest())
```

## When not base64

Base64 is for encoding BINARY data as TEXT. If your data is already text, you don't need it. If you're transmitting binary over a binary protocol (gRPC, TCP raw, S3 binary upload), you also don't need it. Base64 is for text-based transports: JSON, XML, HTTP headers, URLs, YAML.

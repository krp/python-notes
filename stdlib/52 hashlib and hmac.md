# hashlib and hmac

Cryptographic hash functions and keyed hashing. Standard library.

## hashlib — digest algorithms

```python
import hashlib

# Quick hash
hashlib.sha256(b"hello").hexdigest()
# '2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824'
hashlib.sha256(b"hello").digest()       # bytes, not hex
hashlib.sha256(b"hello").digest_size    # 32 bytes (256 bits)

# Incremental (for streaming/large data)
h = hashlib.sha256()
h.update(b"hello ")
h.update(b"world")
h.hexdigest()  # hash of "hello world"

# Available algorithms
hashlib.algorithms_available  # all algorithms on this system
hashlib.algorithms_guaranteed  # guaranteed everywhere: sha256, sha384, sha512, md5, sha1

# Fast non-crypto hash (Python 3.11+)
hashlib.file_digest(open("large_file.bin", "rb"), hashlib.sha256)
```

## Common algorithms

| Algorithm | Digest size | Use case |
|---|---|---|
| `md5` | 128 bits (16B) | Legacy content checksums, NOT for security |
| `sha1` | 160 bits (20B) | Legacy git commit hashes, NOT for new code |
| `sha256` | 256 bits (32B) | Default — digital signatures, git, blockchains |
| `sha384` / `sha512` | 384/512 bits | High-security applications |
| `blake2b` | Configurable | Faster than SHA-3, keyed mode built-in |

## hmac — keyed hashing

Verifies both integrity AND authenticity. Used in API signatures, JWT, session cookies.

```python
import hmac

secret = b"super-secret-key"
message = b"user=alice;expires=1751443200"

# Create signature
sig = hmac.new(secret, message, hashlib.sha256).hexdigest()

# Verify (constant-time — prevents timing attacks)
expected = hmac.new(secret, message, hashlib.sha256).hexdigest()
valid = hmac.compare_digest(sig, expected)  # True
```

**Always use `hmac.compare_digest` for comparison.** Never `==` on HMAC values — it short-circuits on first differing byte, leaking information through timing. `compare_digest` is constant-time.

## AWS Signature V4 uses HMAC

```python
import hmac, hashlib, datetime

def sign(key: bytes, msg: str) -> bytes:
    return hmac.new(key, msg.encode(), hashlib.sha256).digest()

def get_signature_key(secret_key: str, date: str, region: str, service: str) -> bytes:
    k_date = sign(("AWS4" + secret_key).encode(), date)
    k_region = sign(k_date, region)
    k_service = sign(k_region, service)
    return sign(k_service, "aws4_request")
```

## When to use which

| Need | Use |
|---|---|
| Verify file hasn't changed | `hashlib.sha256` |
| Verify file + confirm sender | `hmac` |
| Store passwords | **None of these** — use `bcrypt` or `argon2` |
| Fast non-crypto hash (dedup, bloom) | `hashlib.shake_128` or `xxhash` (third-party) |

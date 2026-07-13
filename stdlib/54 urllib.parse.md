# urllib.parse

URL parsing, construction, and query string handling. Standard library.

## Parse a URL

```python
from urllib.parse import urlparse, urlunparse

url = "https://alice:pass@example.com:8080/path;params?q=python#frag"
parsed = urlparse(url)
# ParseResult(scheme='https', netloc='alice:pass@example.com:8080',
#             path='/path', params='params', query='q=python', fragment='frag')

parsed.scheme     # "https"
parsed.hostname   # "example.com"
parsed.port       # 8080
parsed.username   # "alice"
parsed.password   # "pass"
parsed.path       # "/path"
parsed.query      # "q=python"
```

## Build a URL

```python
parts = ("https", "example.com", "/path", "", "q=python", "")
urlunparse(parts)  # "https://example.com/path?q=python"
```

## Query strings

```python
from urllib.parse import parse_qs, urlencode

# Parse query string
parse_qs("q=python&page=2&tag=aws&tag=cdk")
# {'q': ['python'], 'page': ['2'], 'tag': ['aws', 'cdk']}

parse_qs("q=python&page=2&tag=aws&tag=cdk")
# Keys map to lists — query params can repeat

# Build query string
urlencode({"q": "python", "page": 2, "tag": ["aws", "cdk"]})
# "q=python&page=2&tag=aws&tag=cdk"
```

## Join URLs

```python
from urllib.parse import urljoin

urljoin("https://example.com/api/", "v1/users")
# "https://example.com/api/v1/users"

urljoin("https://example.com/api/v1/", "/v2/users")
# "https://example.com/v2/users"  — absolute path replaces

urljoin("https://example.com/api/v1/users", "42")
# "https://example.com/api/v1/42"  — replaces last segment
```

## Quote/unquote

```python
from urllib.parse import quote, unquote

quote("hello world")         # "hello%20world"
quote("/path/to/file")       # "/path/to/file"  — / is safe by default

quote_plus("hello world")    # "hello+world"  — spaces as + (form encoding)
unquote_plus("hello+world")  # "hello world"
```

## S3 URL patterns in CDK

```python
# S3 object URL
bucket = "my-bucket"
key = "videos/cat.mp4"
# https://my-bucket.s3.ap-southeast-2.amazonaws.com/videos/cat.mp4

# Virtual hosted-style
f"https://{bucket}.s3.{region}.amazonaws.com/{quote(key)}"

# Path-style (legacy, some regions)
f"https://s3.{region}.amazonaws.com/{bucket}/{quote(key)}"

# S3 URI (used in IAM policies)
f"arn:aws:s3:::{bucket}/{key}"
```

## Avoid parsing URLs manually

Never do `url.split("/")[2]` or regex on URLs. Use `urlparse`. It handles edge cases: IPv6 addresses, port numbers, authentication, fragments, query strings, and percent-encoding. The RFC is 150 pages. Let the library handle it.

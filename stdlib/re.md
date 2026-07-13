# re — Regular Expressions

Pattern matching on strings. Compile once, use many times. Standard library.

## Basic patterns

```python
import re

text = "Contact: alice@example.com or bob@company.co.nz"

# Search — first match
m = re.search(r"(\w+)@([\w.]+)", text)
m.group(0)   # "alice@example.com"  — entire match
m.group(1)   # "alice"              — first capture group
m.group(2)   # "example.com"         — second capture group

# Find all matches
re.findall(r"\w+@[\w.]+", text)
# ['alice@example.com', 'bob@company.co.nz']

# Substitute
re.sub(r"\w+@[\w.]+", "[EMAIL]", text)
# "Contact: [EMAIL] or [EMAIL]"

# Split
re.split(r"\s+", "a   b  c")  # ['a', 'b', 'c']
```

## Compile for performance

```python
# Compile once, reuse
LOG_PATTERN = re.compile(
    r'(\S+) \S+ \S+ \[.*?\] "(\S+) (\S+) \S+" (\d+) (\d+)'
)

for line in log_lines:
    m = LOG_PATTERN.match(line)
    if m:
        ip, method, path, status, size = m.groups()
```

`re.compile` is faster when the pattern is used repeatedly. The compiled object has the same methods as the module-level functions.

## Common patterns

| Pattern | Meaning |
|---|---|
| `\d` | Digit `[0-9]` |
| `\w` | Word char `[a-zA-Z0-9_]` |
| `\s` | Whitespace |
| `.` | Any character except newline |
| `+` | One or more |
| `*` | Zero or more |
| `?` | Zero or one |
| `{n}` | Exactly n |
| `{n,}` | n or more |
| `{n,m}` | n to m |
| `[abc]` | Character class |
| `[^abc]` | Negated class |
| `(group)` | Capture group |
| `(?:...)` | Non-capture group |
| `\b` | Word boundary |
| `^` | Start of string |
| `$` | End of string |
| `\|` | Alternation |

## Match vs search vs fullmatch

```python
re.match(r"\d+", "abc123")    # None — anchored at START
re.search(r"\d+", "abc123")   # Match — finds anywhere
re.fullmatch(r"\d+", "123")   # Match — must match ENTIRE string
```

## Flags

```python
re.IGNORECASE  # case-insensitive
re.MULTILINE   # ^ and $ match line boundaries
re.DOTALL      # . matches newline
re.VERBOSE     # whitespace and #comments ignored — readable patterns

# Combine with |
pattern = re.compile(r"hello", re.IGNORECASE | re.MULTILINE)
```

## When regex is the wrong tool

- Matching HTML/XML → use `html.parser` or `lxml`
- Matching nested structures → regex can't count nesting depth
- Simple string operations → `str.startswith`, `str.endswith`, `str.find`, `in`
- URL parsing → `urllib.parse` (note 54)

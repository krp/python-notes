# textwrap

Format text for terminal output. Wrapping, filling, indenting, shortening. Standard library.

## fill and wrap

```python
import textwrap

text = "Python is a programming language that lets you work quickly and integrate systems more effectively."

# Wrap to width (returns list of lines)
lines = textwrap.wrap(text, width=40)
# ['Python is a programming language that', 'lets you work quickly and integrate', 'systems more effectively.']

# Fill (returns single string with newlines)
print(textwrap.fill(text, width=40))
# Python is a programming language that
# lets you work quickly and integrate
# systems more effectively.

# Initial indent + subsequent indent
print(textwrap.fill(text, width=30, initial_indent="  ", subsequent_indent="    "))
```

## shorten — truncate with placeholder

```python
textwrap.shorten("a very long filename that exceeds limits.txt", width=30, placeholder="...")
# "a very long filename [...]"

textwrap.shorten("short.txt", width=30, placeholder="...")
# "short.txt"  — no truncation if it already fits
```

Used in `tinyps.py` for process names. Smarter than `text[:27] + "..."` — it breaks at word boundaries.

## dedent — remove common leading whitespace

```python
code = """
    def hello():
        print("Hello, world!")
"""

print(textwrap.dedent(code))
# def hello():
#     print("Hello, world!")
```

Essential for docstrings and embedded code in indented blocks. Removes the common leading whitespace across all lines.

## indent — add prefix to every line

```python
text = "line1\nline2\nline3"
print(textwrap.indent(text, "> "))
# > line1
# > line2
# > line3

# Predicate: only indent non-empty lines
textwrap.indent(text, "> ", lambda line: line.strip() != "")
```

## Common patterns

```python
# Terminal output at 80 columns
for line in textwrap.wrap(long_text, width=80):
    print(f"  {line}")

# Error messages
raise ValueError(
    textwrap.fill(f"Invalid config: {details}", width=70)
)

# Log messages
logger.info(textwrap.dedent("""\
    Processing batch:
      files: %d
      size:  %s
"""), count, size)

# Progressive truncation for narrow viewports
name = textwrap.shorten(process_name, width=20, placeholder="…")
```

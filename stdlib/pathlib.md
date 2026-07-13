# pathlib

Object-oriented filesystem paths. Replaces `os.path` and `glob`. Standard library.

## Path creation and navigation

```python
from pathlib import Path

p = Path("videos") / "raw" / "cat.mp4"
p.name          # "cat.mp4"
p.stem          # "cat"
p.suffix        # ".mp4"
p.parent        # Path("videos/raw")
p.parents[0]    # Path("videos/raw")
p.parents[1]    # Path("videos")
p.absolute()    # /home/user/project/videos/raw/cat.mp4
```

## Reading and writing

```python
text = Path("config.json").read_text()       # str
data = Path("data.bin").read_bytes()         # bytes
Path("out.json").write_text(json.dumps(obj))
Path("out.bin").write_bytes(raw_data)
```

One call, no `open()`/`close()`/`with` boilerplate. For large files, use `open()` with `with` as usual.

## Directory traversal

```python
# All .py files recursively (Python 3.12+)
for py_file in Path("src").walk():
    if py_file.suffix == ".py":
        print(py_file)

# Pre-3.12 equivalent:
for py_file in Path("src").rglob("*.py"):
    print(py_file)

# Only files (not dirs)
files = [p for p in Path(".").iterdir() if p.is_file()]
```

## Path operations

```python
p = Path("videos")
p.exists()         # bool
p.is_file()        # bool
p.is_dir()         # bool
p.mkdir(parents=True, exist_ok=True)  # mkdir -p
p.stat().st_size   # file size in bytes
p.stat().st_mtime  # modification timestamp

# Rename / replace
p.rename("videos_new")
p.replace("other/path/file.mp4")  # overwrites

# Relative paths
Path("a/b/c").relative_to("a")     # Path("b/c")
```

## Why pathlib over os.path

```python
# os.path — strings, easy to get wrong
import os.path
dir = os.path.join("videos", "raw")
file = os.path.join(dir, "cat.mp4")
ext = os.path.splitext(file)[1]

# pathlib — objects, / operator, methods
file = Path("videos") / "raw" / "cat.mp4"
ext = file.suffix
```

`/` operator joins paths. Methods return `Path` objects, not strings. Autocomplete works — `p.suffix` is a known attribute, not a function call with a tuple return.

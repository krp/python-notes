# tempfile + shutil

Temporary files and directories. High-level file operations. Both standard library.

## tempfile — guaranteed cleanup

```python
import tempfile, pathlib

# Temporary file (auto-deleted on close)
with tempfile.NamedTemporaryFile(mode="w", suffix=".json", delete=True) as f:
    f.write('{"status": "ok"}')
    f.flush()
    print(f.name)  # /tmp/tmpXXXXXX.json

# Temporary directory (auto-deleted on context exit)
with tempfile.TemporaryDirectory() as tmp:
    tmp_path = pathlib.Path(tmp)
    (tmp_path / "data.json").write_text('{"x": 1}')
    process(tmp_path)  # directory exists for this block
# directory deleted here — even if process() raised
```

`TemporaryDirectory` is the most useful: create a scratch space, do work, guaranteed cleanup. Used in CDK (`cdk.out` is a temp dir pattern), test fixtures, and download-then-process workflows.

## shutil — high-level file ops

```python
import shutil

# Copy
shutil.copy("src.txt", "dst.txt")            # copy file
shutil.copy2("src.txt", "dst.txt")           # copy + metadata
shutil.copytree("src_dir", "dst_dir")        # recursive copy

# Move / rename
shutil.move("old_name", "new_name")          # os.rename, falls back to copy+delete

# Delete
shutil.rmtree("dir_to_delete")               # rm -rf
pathlib.Path("file.txt").unlink()            # delete single file

# Disk usage
shutil.disk_usage("/")                       # (total, used, free) in bytes

# Archives
shutil.make_archive("backup", "zip", "src_dir")   # creates backup.zip
shutil.unpack_archive("backup.zip", "extract_here")

# Which executable
shutil.which("python3")    # "/usr/bin/python3" or None
```

## Common patterns

```python
# Atomic file write (write to temp, then rename)
import tempfile, shutil, pathlib

def atomic_write(path: pathlib.Path, content: str) -> None:
    with tempfile.NamedTemporaryFile(
        mode="w", dir=path.parent, delete=False
    ) as f:
        f.write(content)
    shutil.move(f.name, path)  # atomic on same filesystem
```

```python
# Process a downloaded archive
import tempfile, shutil

with tempfile.TemporaryDirectory() as tmp:
    shutil.unpack_archive("data.zip", tmp)
    for f in pathlib.Path(tmp).rglob("*.csv"):
        process_csv(f)
# temp dir cleaned up automatically
```

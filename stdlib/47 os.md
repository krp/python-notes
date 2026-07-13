# os

Operating system interface. Environment variables, filesystem metadata, process info. Standard library.

## Environment

```python
import os

# Read environment
region = os.environ["AWS_REGION"]          # KeyError if missing
stage = os.environ.get("STAGE", "dev")     # Safe with default
home = os.path.expanduser("~")             # ~/ expansion

# Debug: print all env vars
for k, v in os.environ.items():
    print(f"{k}={v}")
```

Use `os.environ` for environment variables. `pathlib` (note 23) for paths. `subprocess` (note 26) for running commands.

## Filesystem operations pathlib doesn't do

```python
# Scatter/gather directory listing
with os.scandir(".") as entries:
    for entry in entries:
        if entry.is_file():
            print(f"{entry.name}: {entry.stat().st_size} bytes")

# File metadata
st = os.stat("file.txt")
st.st_size      # bytes
st.st_mtime     # modification timestamp
st.st_mode      # permissions bits

# Permissions
os.chmod("script.sh", 0o755)
os.access("file.txt", os.R_OK)  # check readability

# Symbolic links
os.symlink("target", "link")
os.readlink("link")             # read target of symlink

# Working directory
os.getcwd()
os.chdir("/tmp")

# List directory (simple, no metadata)
os.listdir(".")                 # returns strings
```

## Process

```python
os.getpid()          # current process ID
os.getppid()         # parent process ID
os.cpu_count()       # logical CPUs
os.getloadavg()      # 1, 5, 15 min load avg (Unix only)

# Execute a new program (replaces current process)
os.execv("/usr/bin/ls", ["ls", "-la"])  # never returns

# Fork (Unix only — use multiprocessing for portable code)
pid = os.fork()
if pid == 0:
    print("child")
else:
    print(f"parent, child pid={pid}")
```

## Path utilities (prefer pathlib)

```python
os.path.join("a", "b")         # "a/b" — use Path("a") / "b" instead
os.path.basename("/a/b/c")     # "c"
os.path.dirname("/a/b/c")      # "/a/b"
os.path.splitext("file.tar.gz")  # ("file.tar", ".gz")
os.path.exists("/tmp")
os.path.isfile("/tmp")
os.path.isdir("/tmp")
```

`os.path` exists. It works. `pathlib.Path` is the modern replacement (note 23). Use `os.path` only when you need to pass strings to functions that don't accept `Path` objects.

## os.walk → Path.walk (3.12+)

```python
# Old:
for root, dirs, files in os.walk("src"):
    for f in files:
        print(os.path.join(root, f))

# New (Python 3.12+):
for path in Path("src").walk():
    if path.is_file():
        print(path)
```

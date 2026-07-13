# subprocess

Run external commands. Replaces `os.system`, `os.popen`, and backtick syntax. Standard library.

## subprocess.run — the 95% case

```python
import subprocess

# Simple command
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
print(result.returncode)  # 0 = success

# Check for failure
result = subprocess.run(["git", "push"], capture_output=True, text=True)
if result.returncode != 0:
    print(f"Failed: {result.stderr}")

# Or raise on non-zero exit:
subprocess.run(["git", "push"], check=True)  # raises CalledProcessError
```

## Key parameters

| Param | Effect |
|---|---|
| `capture_output=True` | Capture stdout/stderr into `.stdout`/`.stderr` |
| `text=True` | Return strings, not bytes |
| `check=True` | Raise on non-zero exit |
| `timeout=30` | Kill after N seconds |
| `cwd="/path"` | Working directory |
| `env={...}` | Environment variables |
| `input="data"` | Send string to stdin |

## Pipeline equivalent

```python
# ls | grep .py | wc -l  (without shell=True)
ls = subprocess.run(["ls"], capture_output=True, text=True)
grep = subprocess.run(
    ["grep", r"\.py$"],
    input=ls.stdout, capture_output=True, text=True
)
wc = subprocess.run(
    ["wc", "-l"],
    input=grep.stdout, capture_output=True, text=True
)
print(wc.stdout.strip())
```

## shell=True — avoid it

```python
# DANGER: shell injection
filename = "; rm -rf /"
subprocess.run(f"cat {filename}", shell=True)  # executes rm -rf /

# SAFE: no shell parsing
subprocess.run(["cat", filename])  # filename is a single argument
```

Only use `shell=True` when you need shell features (globbing, pipes, `$VAR`). Never with user input.

## Popen — streaming output

For long-running commands where you need output as it arrives:

```python
with subprocess.Popen(
    ["tail", "-f", "app.log"],
    stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True
) as proc:
    for line in proc.stdout:
        print(f"  {line.rstrip()}")
        if "ERROR" in line:
            proc.terminate()
            break
```

`Popen` doesn't wait. Use `.wait()` or iterate stdout. Always use `with` or call `.terminate()`/`.kill()` to clean up.

## Why subprocess over os.system

```python
# os.system — no output capture, escapes are shell-dependent
os.system("ls -la")

# subprocess — typed, safe, controllable
subprocess.run(["ls", "-la"], capture_output=True, text=True, timeout=10)
```

`os.system` and `os.popen` are legacy. `subprocess` is the single correct way to run commands from Python.

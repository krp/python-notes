# argparse

Command-line argument parsing. Replaces manual `sys.argv` munging. Standard library.

## Basic flags and positional args

```python
import argparse

parser = argparse.ArgumentParser(description="Process videos.")
parser.add_argument("input", help="Input file path")
parser.add_argument("--output", "-o", default="out.mp4", help="Output file")
parser.add_argument("--quality", type=int, default=80, choices=range(1, 101))
parser.add_argument("--verbose", "-v", action="store_true")
parser.add_argument("--resolutions", nargs="+", default=["1080p"])

args = parser.parse_args()
print(args.input, args.output, args.quality, args.verbose, args.resolutions)
```

## Subcommands (like git)

```python
parser = argparse.ArgumentParser()
sub = parser.add_subparsers(dest="command")

p_init = sub.add_parser("init")
p_add = sub.add_parser("add")
p_add.add_argument("files", nargs="+")
p_commit = sub.add_parser("commit")
p_commit.add_argument("-m", "--message", required=True)

args = parser.parse_args()
match args.command:
    case "init": ...
    case "add": upload(args.files)
    case "commit": save(args.message)
```

## Common patterns

| Pattern | Code |
|---|---|
| Required flag | `add_argument("--name", required=True)` |
| Flag with default | `add_argument("--port", type=int, default=8080)` |
| Boolean flag | `add_argument("--debug", action="store_true")` |
| Mutually exclusive | `group = parser.add_mutually_exclusive_group()` |
| Custom type | `add_argument("--date", type=lambda s: datetime.fromisoformat(s))` |
| File type (auto-open) | `add_argument("--config", type=argparse.FileType("r"))` |
| Version | `parser.add_argument("--version", action="version", version="1.0")` |

## `type=` is powerful

Any callable that takes a string and returns a value:

```python
import pathlib, json

parser.add_argument("--dir", type=pathlib.Path)
parser.add_argument("--config", type=json.loads)  # parse JSON from CLI
```

If the callable raises, argparse prints a clean error and usage. No manual validation needed.

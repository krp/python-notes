# logging

Structured, leveled, routed output. Replaces `print()` for anything beyond debugging. Standard library.

## Basic setup

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

logger = logging.getLogger(__name__)

logger.debug("verbose detail")    # not shown (below INFO)
logger.info("server started")     # 2025-07-08 14:30:01 [INFO] myapp: server started
logger.warning("disk 90% full")
logger.error("upload failed")
logger.exception("unhandled")     # includes traceback
```

## Logging levels

| Level | Use case |
|---|---|
| `DEBUG` | Detailed diagnostics. Off in production. |
| `INFO` | Confirmation that things work. Deployments, startups. |
| `WARNING` | Something unexpected but not fatal. Deprecation. |
| `ERROR` | Operation failed. Upload error, timeout. |
| `CRITICAL` | Application can't continue. Out of disk, lost database. |

## Loggers are hierarchical

```python
logger = logging.getLogger("myapp.storage.s3")
# Inherits handlers from "myapp.storage", "myapp", and root.
# Configure at the package level, use specific loggers in modules.
```

`__name__` as the logger name gives automatic hierarchy matching your package structure: `myapp.storage.s3` → `myapp.storage` → `myapp` → root.

## Handlers and formatters

```python
import sys, logging

logger = logging.getLogger("myapp")
logger.setLevel(logging.DEBUG)

# Console handler (stderr)
console = logging.StreamHandler(sys.stderr)
console.setLevel(logging.WARNING)
console.setFormatter(logging.Formatter("%(levelname)s: %(message)s"))

# File handler (persistent)
file_handler = logging.FileHandler("app.log")
file_handler.setLevel(logging.DEBUG)
file_handler.setFormatter(logging.Formatter(
    "%(asctime)s [%(levelname)s] %(name)s:%(lineno)d: %(message)s"
))

logger.addHandler(console)
logger.addHandler(file_handler)
```

Multiple handlers: warnings+ to stderr, everything to file. Each handler has its own level and format. This is the production pattern.

## Structured logging

For machine-readable logs (JSON to CloudWatch, Elasticsearch):

```python
import json, logging

class JsonFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            "ts": self.formatTime(record),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        })

handler = logging.StreamHandler()
handler.setFormatter(JsonFormatter())
# {"ts": "2025-07-08 14:30:01", "level": "INFO", "logger": "myapp", "msg": "started"}
```

## `logging` vs `print`

| | `print` | `logging` |
|---|---|---|
| Destination | stdout only | Configurable (file, syslog, HTTP) |
| Levels | None | DEBUG through CRITICAL |
| Timestamps | Manual | Automatic |
| Module name | Manual | Automatic (`%(name)s`) |
| Tracebacks | `traceback.print_exc()` | `logger.exception()` |
| Production | Never | Standard |

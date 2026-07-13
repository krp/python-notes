# configparser

INI-style configuration files. Sections, key-value pairs, interpolation. Standard library.

## Basic usage

```python
import configparser

config = configparser.ConfigParser()
config.read("app.conf")

# Read values
region = config["aws"]["region"]           # "ap-southeast-2"
log_level = config.get("logging", "level")  # same as config["logging"]["level"]
port = config.getint("server", "port")      # 8080 (parsed as int)
debug = config.getboolean("server", "debug")  # True
```

## File format

```ini
[aws]
region = ap-southeast-2
account = 123456789012

[server]
host = 0.0.0.0
port = 8080
debug = yes

[logging]
level = INFO
format = %%(asctime)s [%%(levelname)s] %%(message)s
```

`%%` escapes the `%` character — configparser uses `%` for interpolation by default.

## Interpolation

```python
# app.conf:
[paths]
base = /var/lib/myapp
data = %(base)s/data
logs = %(base)s/logs

# Python:
config["paths"]["data"]  # "/var/lib/myapp/data"
```

`%(key)s` references another value in the same section. `%(section.key)s` references a value in another section. Disable with `configparser.ConfigParser(interpolation=None)`.

## Why you probably don't need it

In 2025, configparser is legacy. Use:
- **JSON** for machine-generated config, API contracts, and nested structures
- **TOML** (`tomllib` in Python 3.11+) for human-written config with comments, dates, and typed arrays
- **Environment variables** for deployment-specific settings (12-factor app)
- **pydantic** `BaseSettings` for loading from env vars, `.env` files, and secrets managers — with validation

```python
# Modern alternative: TOML
import tomllib

with open("config.toml", "rb") as f:
    config = tomllib.load(f)
region = config["aws"]["region"]
```

configparser exists because it was the only built-in option for two decades. It still works. But JSON and TOML are better defaults for new projects.

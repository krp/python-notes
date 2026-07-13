# enum

Typed named constants. CDK uses enums for every fixed-choice property. Type-safe, autocomplete-friendly, no magic strings.

## Basic Enum

```python
from enum import Enum

class Stage(Enum):
    DEV = "dev"
    STAGING = "staging"
    PROD = "prod"

Stage.DEV            # <Stage.DEV: 'dev'>
Stage.DEV.value      # "dev"
Stage.DEV.name       # "DEV"
Stage("dev")         # <Stage.DEV: 'dev'>  — lookup by value
Stage["DEV"]         # <Stage.DEV: 'dev'>  — lookup by name
```

## Iteration

```python
list(Stage)
# [<Stage.DEV>, <Stage.STAGING>, <Stage.PROD>]

[stage.value for stage in Stage]
# ["dev", "staging", "prod"]
```

## auto() — automatic values

```python
from enum import auto

class Color(Enum):
    RED = auto()      # 1
    GREEN = auto()    # 2
    BLUE = auto()     # 3
```

## IntEnum — interoperable with int

Comparable to integers. Useful for HTTP status codes, exit codes, error levels.

```python
from enum import IntEnum

class Status(IntEnum):
    OK = 200
    NOT_FOUND = 404
    SERVER_ERROR = 500

Status.OK == 200       # True — compares to int
isinstance(Status.OK, int)  # True
```

## Flag — bitfield combinations

```python
from enum import Flag, auto

class Permission(Flag):
    READ = auto()      # 1
    WRITE = auto()     # 2
    EXECUTE = auto()   # 4

rw = Permission.READ | Permission.WRITE
Permission.READ in rw     # True
Permission.EXECUTE in rw  # False
```

## CDK pattern: typed service properties

```python
# CDK uses enums for every fixed-choice property:
# s3.BucketEncryption.S3_MANAGED
# lambda_.Runtime.PYTHON_3_14
# s3.StorageClass.GLACIER
# dynamodb.BillingMode.PAY_PER_REQUEST

# Without enums (fragile):
bucket = s3.Bucket(self, "Videos", encryption="AES256")

# With enums (type-safe, autocompleted):
bucket = s3.Bucket(self, "Videos",
    encryption=s3.BucketEncryption.S3_MANAGED)
```

## _generate_next_value_ — custom auto

Control what `auto()` produces. Default just increments integers.

```python
from enum import Enum, auto

class Region(Enum):
    def _generate_next_value_(name, start, count, last_values):
        return f"ap-southeast-{count}"

    SYDNEY = auto()        # "ap-southeast-1"
    MELBOURNE = auto()     # "ap-southeast-2"
```

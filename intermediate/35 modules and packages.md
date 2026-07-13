# Modules and Packages

Organizing Python code. From single files to namespace packages.

## Module = file

Any `.py` file is a module. `import mymodule` executes `mymodule.py` and returns the module object. Modules are cached in `sys.modules` — importing twice returns the same object.

```
myproject/
├── __init__.py          # makes myproject a package
├── storage.py           # import myproject.storage
├── compute.py
└── utils/
    ├── __init__.py
    └── s3.py            # import myproject.utils.s3
```

## Package = directory with `__init__.py`

`__init__.py` can be empty or can contain package-level initialization. It runs once when the package is first imported.

```python
# myproject/__init__.py
from .storage import StorageStack
from .compute import ComputeStack

__all__ = ["StorageStack", "ComputeStack"]
```

Now `from myproject import StorageStack` works directly. `__all__` controls what `from myproject import *` exports.

## Relative imports

```python
# myproject/compute.py
from .storage import StorageStack       # sibling
from .utils.s3 import S3Helper          # subpackage
from ..common import config             # parent package
```

Use relative imports within a package. Absolute imports (`from myproject.storage import ...`) also work but break if the package is renamed.

## `__main__.py` — executable packages

```
myproject/
├── __main__.py          # python3 -m myproject runs this
├── __init__.py
└── ...
```

```python
# __main__.py
from .app import main
main()
```

Now `python3 -m myproject` runs the package. This is how `python3 -m http.server` and `python3 -m json.tool` work.

## Console scripts (setuptools entry_points)

```ini
# pyproject.toml
[project.scripts]
myapp = "myproject.cli:main"
```

Creates a `myapp` command that calls `myproject.cli.main()`. Installed into the environment's `bin/` directory. This is the standard way to ship CLI tools.

## Namespace packages (PEP 420)

Multiple directories contributing to one package. No `__init__.py` needed:

```
# Installed separately, merged at runtime:
company_package_a/
└── myorg/
    └── storage/
        └── __init__.py

company_package_b/
└── myorg/
    └── compute/
        └── __init__.py

# import myorg.storage   → found in package_a
# import myorg.compute   → found in package_b
```

## `__init__.py` patterns

```python
# Re-export for clean public API
from .storage import StorageStack
from .compute import ComputeStack

# Lazy imports for heavy dependencies
def get_client():
    from boto3 import client
    return client("s3")

# Package-level configuration
import logging
logger = logging.getLogger(__name__)
```

## Circular imports

```python
# A imports B, B imports A → ImportError

# FIX 1: Move the import inside the function
def use_b():
    from .b import B_Class
    ...

# FIX 2: Merge A and B into one module
# FIX 3: Create a third module C that both import
```

Circular imports indicate a design problem. The function-local import is a band-aid, not a solution. Restructure your modules.

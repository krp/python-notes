# \_\_init\_subclass\_\_

Hook into class creation when a class is subclassed. Simpler than metaclasses for registration patterns. Python 3.6+.

## Basic hook

Called when a class inherits from this one. The subclass itself is passed as the first argument.

```python
class Base:
    def __init_subclass__(cls, **kwargs):
        print(f"  subclass created: {cls.__name__}")

class Child(Base):
    pass
# subclass created: Child
```

## Registration pattern

Automatically build a registry of all subclasses. Common in plugin systems and serialization frameworks.

```python
class Command:
    _registry: dict[str, type["Command"]] = {}

    def __init_subclass__(cls, *, name: str, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._registry[name] = cls

class UploadCommand(Command, name="upload"):
    def run(self):
        return "uploading..."

class DeployCommand(Command, name="deploy"):
    def run(self):
        return "deploying..."

Command._registry
# {'upload': UploadCommand, 'deploy': DeployCommand}

factory = Command._registry["upload"]()
factory.run()  # "uploading..."
```

The `name=` keyword is passed from the class definition line: `class Foo(Base, name="bar")`. `__init_subclass__` receives it in `**kwargs`.

## Enforcing constraints on subclasses

Validate that subclasses meet requirements at definition time, not instantiation time.

```python
class Stack:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        if not hasattr(cls, 'stack_name'):
            raise TypeError(f"{cls.__name__} must define stack_name")

class MyStack(Stack):
    pass  # TypeError: MyStack must define stack_name

class GoodStack(Stack):
    stack_name = "my-stack"  # OK
```

## CDK usage

CDK uses `__init_subclass__` internally to register constructs:

```python
# Simplified CDK pattern:
class Construct:
    _constructs: list[type["Construct"]] = []

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        Construct._constructs.append(cls)
```

## vs metaclasses

| | `__init_subclass__` | Metaclass |
|---|---|---|
| Scope | Per-class hierarchy | Global — affects all classes of that metaclass |
| Complexity | One method | Separate class, `__new__`, `__init__`, `__call__` |
| Use case | Registration, validation of subclasses | Frameworks that need to intercept ALL class creation |
| Preference | Use first. Upgrade to metaclass only if needed. | Last resort |

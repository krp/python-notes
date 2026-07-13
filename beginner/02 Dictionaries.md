# Dictionaries

Key-value maps. Foundation of JSON, configuration, and CDK properties.

## Creation and access

```python
config = {"region": "ap-southeast-2", "stage": "dev", "log_level": "INFO"}

config["stage"]              # "dev" — KeyError if missing
config.get("missing")        # None — safe access
config.get("missing", "X")   # "X"  — safe with default
"stage" in config            # True — membership check
```

## Iteration

```python
for k, v in config.items():
    print(f"{k} = {v}")

config.keys()    # dict_keys(['region', 'stage', 'log_level'])
config.values()  # dict_values(['ap-southeast-2', 'dev', 'INFO'])
```

## Dict comprehensions

```python
words = ["cat", "elephant", "dog"]
{w: len(w) for w in words}   # {'cat': 3, 'elephant': 8, 'dog': 3}
```

## Merging with `|`

Later keys win on conflict. Python 3.9+.

```python
defaults = {"region": "us-east-1", "stage": "dev", "retries": 3}
overrides = {"stage": "prod", "retries": 5}

merged = defaults | overrides
# {'region': 'us-east-1', 'stage': 'prod', 'retries': 5}
```

## Dict unpacking as kwargs

`**dict` expands key-value pairs into keyword arguments. See [[04 Functions#**kwargs and Unpacking]].

```python
def describe(region: str, stage: str, **extra):
    return f"{stage} in {region} {extra}"

describe(**merged)  # "prod in us-east-1 {'retries': 5}"
```

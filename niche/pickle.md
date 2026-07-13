# pickle

Python object serialization. Save any Python object to bytes and restore it. Standard library.

## How it works

```python
import pickle

data = {"users": [{"name": "Alice", "roles": ["admin"]}], "version": 2}

# Serialize
serialized = pickle.dumps(data)

# Deserialize
restored = pickle.loads(serialized)
assert restored == data
```

## The security model

**Pickle is NOT safe for untrusted data.** Unpickling can execute arbitrary code:

```python
# This deletes your home directory when unpickled:
import pickle, os
malicious = pickle.dumps(os.system("rm -rf ~"))
# pickle.loads(malicious)  # DO NOT RUN
```

Pickle bytecode includes a stack-based VM that can import modules, call functions, and instantiate arbitrary objects. The `__reduce__` method on any class controls how it's serialized — an attacker can craft a pickle that calls `os.system` on load.

**Never unpickle data from:**
- HTTP requests
- User-uploaded files
- External APIs
- Any untrusted source

## .pth files vs .safetensors

`.pth` files are PyTorch model weights saved with `torch.save()`, which uses pickle internally. **Loading a `.pth` from an untrusted source is arbitrary code execution.** This is a real supply-chain attack vector — malicious models on HuggingFace have exploited this.

`.safetensors` is a format designed for safe tensor serialization. Pure data, no code execution. Only stores tensor shapes, dtypes, and raw bytes. The format is:

```
8 bytes: header_size (uint64)
header_size bytes: JSON metadata (tensor names, shapes, dtypes)
remaining bytes: raw tensor data (concatenated)
```

Always use `.safetensors` for model weights. Never load `.pth` files from untrusted sources. This applies to any pickle-based format, not just PyTorch: `joblib`, `dill`, `cloudpickle` all have the same vulnerability.

## When pickle IS safe

- Caching pre-computed data you control
- Inter-process communication within your own system
- Saving/restoring program state you created yourself
- Data formats where the source is trusted and authenticated

## Alternatives

| Format | Safe for untrusted? | Human-readable? | Supports arbitrary objects? |
|---|---|---|---|
| `json` | Yes | Yes | No (dict, list, str, int, float, bool, None only) |
| `pickle` | **No** | No | Yes (any Python object) |
| `safetensors` | Yes | Partial (header is JSON) | Tensors only |
| `msgpack` | Yes (pure data) | No | Limited (extension types) |
| `struct` | Yes | No | Fixed-layout binary only |

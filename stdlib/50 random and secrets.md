# random and secrets

Random numbers. `random` for simulations and games. `secrets` for cryptography and security tokens.

## random — pseudo-random (fast, reproducible)

```python
import random

# Floats
random.random()          # [0.0, 1.0)
random.uniform(1, 10)    # [1.0, 10.0]

# Integers
random.randint(1, 6)     # [1, 6] inclusive — dice roll
random.randrange(0, 100, 5)   # 0, 5, 10, ..., 95

# Sequences
items = ["cat", "dog", "bird"]
random.choice(items)            # pick one
random.sample(items, k=2)       # pick 2 without replacement
random.choices(items, k=10)     # pick 10 with replacement
random.shuffle(items)            # in-place shuffle

# Reproducible
random.seed(42)                  # same sequence every time
```

Mersenne Twister algorithm. Deterministic given the same seed. NOT cryptographically secure — an attacker who knows enough output can predict future values.

## secrets — cryptographically secure (slow, unpredictable)

```python
import secrets

# Tokens (for API keys, session IDs, CSRF tokens)
secrets.token_hex(16)         # 32-char hex string
secrets.token_urlsafe(16)     # 22-char base64 string (URL-safe)

# Random choice
secrets.choice(items)          # cryptographically secure pick

# Random integer
secrets.randbelow(100)         # [0, 100)

# Comparison (constant-time — prevents timing attacks)
secrets.compare_digest(a, b)   # True/False
```

Uses OS entropy (`/dev/urandom` on Linux, `getrandom()` syscall). Suitable for generating passwords, API keys, and session tokens. Slower than `random` — don't use for bulk sampling.

## When to use which

| | `random` | `secrets` |
|---|---|---|
| Game logic, simulations | ✓ | Overkill |
| Shuffling a playlist | ✓ | Overkill |
| Password generation | **No** | ✓ |
| API key generation | **No** | ✓ |
| Session tokens | **No** | ✓ |
| Sampling for ML | ✓ | Overkill |
| Monte Carlo simulation | ✓ | Overkill |

**The rule:** if the random value protects something (auth, crypto, tokens), use `secrets`. Otherwise use `random`.

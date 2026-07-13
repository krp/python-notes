# math

Mathematical functions and constants. Floating-point utilities. Standard library.

## Constants

```python
import math

math.pi        # 3.141592653589793
math.e         # 2.718281828459045
math.tau       # 6.283185307179586  (2π)
math.inf       # float("inf")
math.nan       # float("nan")
```

## Number-theoretic functions

```python
math.gcd(12, 18)           # 6 — greatest common divisor
math.lcm(12, 18)           # 36 — least common multiple (3.9+)
math.comb(5, 2)            # 10 — combinations (n choose k)
math.perm(5, 2)            # 20 — permutations
math.factorial(5)          # 120
math.isqrt(17)             # 4 — integer square root (floor)
```

## Rounding and comparison

```python
math.ceil(3.2)             # 4
math.floor(3.8)            # 3
math.trunc(-3.8)           # -3 (toward zero)
```

```python
# Floating-point comparison
math.isclose(0.1 + 0.2, 0.3)  # True (tolerates rounding)
math.isclose(0.1 + 0.2, 0.3, rel_tol=1e-9, abs_tol=1e-12)

# Check for special values
math.isfinite(float("inf"))    # False
math.isinf(float("inf"))       # True
math.isnan(float("nan"))       # True
```

`isclose` is the correct way to compare floats. `==` on computed floats is unreliable due to binary representation. Use relative tolerance for large numbers, absolute for near-zero.

## Exponential and logarithmic

```python
math.exp(1)                # e^1
math.log(100, 10)          # log₁₀(100) = 2
math.log2(8)               # 3
math.log10(1000)           # 3
math.sqrt(16)              # 4.0
math.pow(2, 10)            # 1024.0 (float — use 2**10 for int)
```

## Trigonometry

```python
math.sin(math.pi / 2)      # 1.0
math.cos(0)                # 1.0
math.tan(math.pi / 4)      # 1.0 (approximately)
math.degrees(math.pi)      # 180.0
math.radians(180)          # 3.14159...
```

All trig functions use radians. Convert with `degrees()` and `radians()`.

## When math vs numpy

```python
import math, numpy as np

# Single values: math
math.sqrt(2)               # fast, built-in

# Arrays: numpy
np.sqrt([1, 4, 9, 16])    # array([1., 2., 3., 4.])
```

`math` for scalar math. `numpy` for vector/array math. Don't import numpy just for `sqrt(2)`.

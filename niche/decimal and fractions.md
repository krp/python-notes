# decimal and fractions

Exact arithmetic. No floating-point surprises. Both standard library.

## decimal — exact decimal arithmetic

```python
from decimal import Decimal

# The float problem:
0.1 + 0.2                # 0.30000000000000004

# The decimal solution:
Decimal("0.1") + Decimal("0.2")  # Decimal('0.3')

# Configurable precision
from decimal import getcontext
getcontext().prec = 50  # 50 significant digits
Decimal(1) / Decimal(7)
# Decimal('0.14285714285714285714285714285714285714285714285714')
```

Use for money, accounting, and anything where `0.1 + 0.2 == 0.3` must be exact. Built on fixed-point arithmetic with configurable precision.

## fractions — exact rational numbers

```python
from fractions import Fraction

Fraction(1, 3) + Fraction(1, 3)  # Fraction(2, 3)
Fraction("0.1") + Fraction("0.2")  # Fraction(3, 10)
Fraction(0.1)                     # Fraction(3602879701896397, 36028797018963968) — whoops!
```

Always construct from strings or integers, not floats. `Fraction(0.1)` captures the binary float approximation, not the decimal value.

## When to use each

| | `float` | `Decimal` | `Fraction` |
|---|---|---|---|
| Speed | Fast (hardware) | Slow (software) | Slowest |
| Precision | ~15 decimal digits | Configurable | Exact |
| Use case | Scientific, ML, graphics | Money, accounting | Symbolic math |
| Representation | Binary (IEEE 754) | Decimal (base-10) | Numerator/denominator |

In CDK and infrastructure code, `float` is the right default. Cloud costs are floats. S3 sizes are integers. `Decimal` matters in fintech, billing systems, and compliance. Know it exists, reach for it when you need exact decimal arithmetic, but don't default to it.

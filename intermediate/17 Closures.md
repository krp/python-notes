# Closures

Functions that capture variables from their enclosing scope. The bridge between lambdas and decorators.

## Functions are first-class objects

Assign them, pass them, return them. No special syntax.

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

say_hello = greet          # assign to variable
greetings = [greet]        # put in a list
say_hello("Alice")         # "Hello, Alice"
greetings[0]("Bob")        # "Hello, Bob"
```

## Functions returning functions

The inner function captures variables from the outer scope. This IS a closure.

```python
def make_multiplier(factor: int):
    def multiply(x: int) -> int:
        return x * factor    # factor is captured from outer scope
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)

double(5)   # 10
triple(5)   # 15

# Each closure gets its OWN copy of factor
double.__closure__[0].cell_contents  # 2
triple.__closure__[0].cell_contents  # 3
```

## The loop gotcha

Late binding. All closures capture the SAME variable, not its value at creation time.

```python
# BUG — all print 4, not 0 1 2 3
funcs = []
for i in range(4):
    funcs.append(lambda: i)   # captures i, not its current value
[f() for f in funcs]          # [4, 4, 4, 4]

# FIX — capture with a default argument
funcs = []
for i in range(4):
    funcs.append(lambda i=i: i)  # i is now a default, evaluated at creation
[f() for f in funcs]             # [0, 1, 2, 3]
```

## `nonlocal` — rebind closure variables

Without `nonlocal`, assignment creates a new local variable in the inner function.

```python
def make_counter(start: int = 0):
    def counter() -> int:
        nonlocal start         # rebind the outer variable
        start += 1
        return start
    return counter

c = make_counter(10)
c()  # 11
c()  # 12
c()  # 13
```

## Closures as lightweight objects

A closure is an object with one method and encapsulated state. "Code is data."

```python
def tagger(tag: str):
    def wrap(text: str) -> str:
        return f"<{tag}>{text}</{tag}>"
    return wrap

h1 = tagger("h1")
p = tagger("p")

h1("Title")  # "<h1>Title</h1>"
p("Body")    # "<p>Body</p>"
```

This is the pattern decorators rely on. `@timer` is just `func = timer(func)` — `timer` returns a closure over `func`.

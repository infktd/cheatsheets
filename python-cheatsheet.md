# Python Cheat Sheet

## Basics

```python
# Print output
print("Hello, world!")

# Variables
x = 5
name = "Alice"

# Comments
# This is a single-line comment
"""
This is a
multi-line comment
"""
```

## Data Types

```python
int_num = 10        # Integer
float_num = 3.14    # Float
string = "Text"     # String
boolean = True      # Boolean
list_data = [1, 2, 3]
dict_data = {"key": "value"}
tuple_data = (1, 2)
set_data = {1, 2, 3}
```

## Control Flow

```python
# If statement
if x > 0:
    print("Positive")
elif x < 0:
    print("Negative")
else:
    print("Zero")

# For loop
for i in range(5):
    print(i)

# While loop
while x > 0:
    x -= 1
```

## Functions

```python
def greet(name):
    return f"Hello, {name}!"

print(greet("Bob"))
```

## Classes

```python
class Person:
    def __init__(self, name):
        self.name = name

    def say_hello(self):
        print(f"Hello, I'm {self.name}")

p = Person("Alice")
p.say_hello()
```

## Useful Built-in Functions

```python
len([1, 2, 3])        # 3
type("abc")           # <class 'str'>
str(123)              # '123'
int("42")             # 42
sum([1, 2, 3])        # 6
sorted([3, 1, 2])     # [1, 2, 3]
```

## List Comprehensions

```python
squares = [x**2 for x in range(10)]
```

## Exception Handling

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")
finally:
    print("Done")
```

---

> **Tip:** Use `help(<function>)` or `dir(<object>)` for quick introspection!
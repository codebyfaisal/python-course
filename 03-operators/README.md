# Operators
Almost in every programming language, operators are used to perform operations on variables or values or operands.

- Operators perform operations on operands.
- Operators always need at least two operands to perform an operation except unary operators.
- Operators always return a value.

For example: `1 + 2` or `1 + 2 + 3`. At the end, the operation will give a result.

### Syntax using Operators in Python

```
operand1 operator operand2
```

Example:

```
a + b
```

## Types

Below are the main types of operators in Python:

* Assignment Operators
* Arithmetic Operators
* Comparison Operators
* Logical Operators
* Unary Operators

## Assignment Operators

Assignment operators are used to assign values to variables.

Example:

```python
x = 5
```

In Assignment operators, the right side expression will be executed first and then assigned to the left side variable.

Assignment operators include:

```bash
=
+=
-=
*=
/=
%=
**= 
//=   and so on.
```

## Arithmetic Operators

Arithmetic operators are used to perform mathematical operations like addition, subtraction, multiplication, and division and returns a single value.

Arithmetic operators include:

```bash
+
-
*
/
%
**
//
```

### Example:

```python
a = 3
b = 5

c = a + b   # 8
d = a - b   # -2
e = a * b   # 15
f = a / b   # 0.6
g = a % b   # 3
h = a ** b  # exponentiation (3^5 = 243)
i = a // b  # floor division (0)
```

## Comparison Operators

Comparison operators are used to compare values. It returns a boolean value (True or False).

Comparison operators include:

```bash
==
!=
>
<
>=
<=
```

### Example:

```python
a = 3
b = 5

c = a == b   # False
d = a != b   # True
e = a > b    # False
f = a < b    # True
g = a >= b   # False
h = a <= b   # True
```

`!=` checks if a is not equal to b.

## Logical Operators

Logical operators are used to perform logical operations on boolean values (True or False). It works like combinations where the operator decides which combination will be true or false.

It works like: inputs → processing → output.

There will be one or multiple inputs but only one output.

### AND (`and`)

AND Operator will return True only if all inputs are True. Otherwise, the result is False.

```bash
True  and True  ==> True  
True  and False ==> False  
False and True  ==> False  
False and False ==> False  
```

### Example:

```python
a = True
b = False

c = a and b
print(c)      # False
```

Multiple values:

```python
a = True
b = False
c = False

d = a and b and c 
print(d)              # False
# to produce True: all inputs must be True
```

### OR (`or`)

OR Operator will return True if at least one input is True. Otherwise, the result is False.

```bash
True  or True  ==> True  
True  or False ==> True  
False or True  ==> True  
False or False ==> False  
```

Example:

```python
a = True
b = False

c = a or b
print(c)    # True
```

Multiple values:

```python
a = True
b = False
c = False

d = a or b or c
print(d)          # True
# to produce True: at least one input must be True
```

### NOT (`not`)
NOT Operator simply returns the opposite of the input. 

NOT operator is also a unary operator because it takes only one operand.

```bash
not True  ==> False  
not False ==> True  
```

Example:

```python
a = True
b = not a

print(b)  # False
# now b will be False
```

## Identity Operators

Identity operators are used to compare the objects, not if they are equal, but if they are actually the same object, with the same memory location.

```bash
is
is not
```

### Example:

```python
a = [1, 2, 3]
b = [1, 2, 3]

c = a is b
print(c)  # False
# a and b are not the same object
# values are the same but they are not the same object in memory
# both are pointing to different memory location
```

```python
a = [1, 2, 3]
b = a

c = a is b
print(c)  # True
# a and b are the same object
# both a and b are the same object in memory
```

## Membership Operators
Membership operators are used to check if a string/element is present in a sequence.

```bash
in
not in
```

### Example:

```python
a = [1, 2, 3]

b = 2 in a
print(b)  # True

a = ['google', 'apple', 'microsoft']
b = 'apple' in a
print(b)  # True
print('lenovo' in a)  # False
```


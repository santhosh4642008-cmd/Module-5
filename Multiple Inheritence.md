# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.


## 🎯 Aim

To write a Python program to calculate Add, Sub & Division using Multiple Inheritance.

## 🧠 Algorithm

1. Define `Calculation1` class with `Summation(a, b)` method.
2. Define `Calculation2` class with `Subtraction(a, b)` method.
3. Define `Derived` class inheriting both `Calculation1` and `Calculation2`.
4. Define `Division(a, b)` method in the `Derived` class.
5. Get two numbers from the user.
6. Create an object of the `Derived` class.
7. Display the sum, difference, and division results.

## 💻 Program

```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division is not possible")
```

## Output Example

```text
Enter first number: 20
Enter second number: 5
Addition: 25.0
Subtraction: 15.0
Division: 4.0
```

## Result

Thus, the Python program to calculate addition, subtraction, and division using multiple inheritance was executed successfully.

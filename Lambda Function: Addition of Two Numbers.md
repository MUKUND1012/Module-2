# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```
a = int(input("Enter the first integer: "))
b = int(input("Enter the second integer: "))

f = lambda a, b: a + b

print(f"The sum of {a} and {b} is: {f(a, b)}")
```

## Output
```
Enter the first integer: 12
Enter the second integer: 8
The sum of 12 and 8 is: 20
```

## Result
The Python program successfully takes two integer inputs from the user, defines a lambda function f to calculate their sum, and displays the result.


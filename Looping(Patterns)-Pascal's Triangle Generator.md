# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
import math

rows = int(input("Enter the number of rows: "))

for n in range(rows):
    # Print leading spaces to shape the triangle
    print(" " * (rows - n), end="")
    
    # Compute and print values using C(n, k) = n! / (k! * (n - k)!)
    for k in range(n + 1):
        val = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(val, end=" ")
    print()

## Sample Output

<img width="414" height="295" alt="{286191D3-D1B5-4586-AB94-7A350F9035B3}" src="https://github.com/user-attachments/assets/f9faa503-acc4-4339-85b4-a7c7f9066ecc" />

## Result
Thus, the Python program to generate Pascal's Triangle for a given number of rows was written and executed successfully.

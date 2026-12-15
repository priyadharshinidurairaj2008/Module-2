## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
~~~
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a palindrome.")
else:
    print(num, "is not a palindrome.")
~~~
## Output
<img width="404" height="178" alt="{B85211B1-A813-4125-9F88-B1D90AAF39D8}" src="https://github.com/user-attachments/assets/412e63ab-b08a-409f-a185-469963c94cb0" />

## Result
Thus, the Python program to check whether a given number is a palindrome using loops was written and executed successfully.

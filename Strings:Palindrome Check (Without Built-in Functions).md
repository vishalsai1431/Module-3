# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
~~~
s = "google"

rev = s[::-1]

if s == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
~~~
## Output
<img width="215" height="52" alt="Screenshot 2026-12-20 193956" src="https://github.com/user-attachments/assets/8345c99f-4b40-4f0b-bb53-51a6c14cebc6" />

## Result
Thus, the given string "google" is not a palindrome because its reverse is different from the original string.

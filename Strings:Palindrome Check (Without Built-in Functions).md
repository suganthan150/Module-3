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
```
s = "google"
rev = s[::-1]

if s == rev:
    print("Palindrome")
else:
    print("Not a palindrome")
```
<img width="620" height="341" alt="image" src="https://github.com/user-attachments/assets/8d1902ca-a336-42f4-b348-2a3966824e1a" />

## Output
<img width="307" height="136" alt="image" src="https://github.com/user-attachments/assets/46061dbc-9249-4452-8f06-ddd3f0567a49" />

## Result
the output was verified sucessfully

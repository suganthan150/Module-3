# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)
```
<img width="746" height="308" alt="Screenshot 2026-12-19 093558" src="https://github.com/user-attachments/assets/727f60c4-fb2c-4eb5-8416-47898f1fc180" />

## Output

<img width="260" height="138" alt="image" src="https://github.com/user-attachments/assets/8c11a425-de1e-478f-8ef0-190b75c4a470" />

## Result
the output was verified sucessfully

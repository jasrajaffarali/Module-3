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
    print(s, "is a Palindrome")
else:
    print(s, "is not a Palindrome")

```

## Output
<img width="1919" height="1017" alt="{23BD7F48-F577-44D5-B936-0B77B4DDC7D4}" src="https://github.com/user-attachments/assets/bfbd2cf6-04c3-4e1f-8270-483e99640d4c" />


## Result
The Python program to check whether the string "google" is a palindrome was executed successfully and the output was verified.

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
s = "Yoga"

rev = s[::-1]

print("Original string:", s)
print("Reversed string:", rev)

if s == rev:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")
```

## Output

<img width="767" height="348" alt="image" src="https://github.com/user-attachments/assets/c26ec2ed-f845-4923-8b8f-0f1d8fcbbaaa" />


## Result

Thus, the Python program to check whether the string "google" is a palindrome using string slicing was executed successfully and the output was verified.

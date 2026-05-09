# Password Strength Checker

## Overview
This project is a Python-based Password Strength Checker that evaluates the security level of a password using different validation rules. The program checks password length, uppercase letters, lowercase letters, numbers, and special characters to determine password strength.

## Features
- Checks password length
- Detects uppercase and lowercase letters
- Validates numbers and special characters
- Classifies passwords as:
  - Weak
  - Medium
  - Strong
  - Very Strong
- Provides suggestions to improve password security

## Technologies Used
- Python
- Regular Expressions (`re` module)

## How It Works
The program takes a password as input and analyzes it based on:
1. Minimum password length
2. Presence of uppercase letters
3. Presence of lowercase letters
4. Presence of numbers
5. Presence of special characters

Based on these checks, the program calculates password strength and displays improvement suggestions if needed.

## Installation & Execution

### Step 1: Clone Repository
```bash
git clone https://github.com/your-username/password-strength-checker.git
```

### Step 2: Navigate to Project Folder
```bash
cd password-strength-checker
```

### Step 3: Run the Program
```bash
python password_checker.py
```

## Example Output

```text
Enter your password: Hello123

Password Strength: Strong

Suggestions to improve password:
- Add at least one special character.
```

<img width="1600" height="900" alt="WhatsApp Image 2026-05-09 at 8 30 26 PM" src="https://github.com/user-attachments/assets/f01785da-bf73-4289-9616-8e041b596dcd" />

## Project Structure

```text
password-strength-checker/
│
├── password_checker.py
├── README.md
└── screenshots/
```

## Future Enhancements
- GUI version using Tkinter
- Password strength meter
- Hidden password input
- Real-time password validation

## Author
Nandhitha V N 

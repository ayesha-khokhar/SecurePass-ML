# 🔐 Password Strength Checker

A simple Python command-line tool that checks the strength of a password based on various security criteria.

---

## 📋 Features

- Checks password **length** (minimum 8 characters)
- Verifies presence of **digits**
- Verifies presence of **uppercase letters**
- Verifies presence of **lowercase letters**
- Checks for **special characters** (e.g. `!@#$%^&*`)
- Classifies password as **Weak**, **Medium**, or **Strong**
- Runs in a **loop** until the user types `exit`

---

## 🚀 How to Run

Make sure Python is installed on your system, then run:

```bash
python "password strength checker.py"
```

---

## 🖥️ Usage

```
Welcome to the password strength checker...
Enter your password (or type 'exit' to quit): mypassword
Weak password must contain a digit..

Enter your password (or type 'exit' to quit): MyP@ssw0rd
Strong: Your password is secured..

Enter your password (or type 'exit' to quit): exit
Thank you for using this tool...
```

---

## 🔍 Strength Criteria

| Condition                        | Result               |
|----------------------------------|----------------------|
| Less than 8 characters           | ❌ Weak              |
| No digit                         | ❌ Weak              |
| No uppercase letter              | ❌ Weak              |
| No lowercase letter              | ❌ Weak              |
| No special character             | ⚠️ Medium            |
| All conditions passed            | ✅ Strong            |

---

## 🛠️ Technologies Used

- **Python 3**
- **`re` module** (Regular Expressions) — for special character detection

---

## 📁 Project Structure

```
password_strength_checker/
│
└── password strength checker.py   # Main Python script
```

---

## 👩‍💻 Author

Made with ❤️ using Python

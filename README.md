## 🔐 File Encryption & Decryption Tool (Python)
📌 Overview

The File Encryption & Decryption Tool is a Python-based cybersecurity project that enables secure protection of sensitive files using symmetric key cryptography. This tool allows users to encrypt files to prevent unauthorized access and decrypt them back when needed using the same secret key.

The project demonstrates practical implementation of cryptographic techniques used in cybersecurity for data protection, secure storage, and privacy.
---

## 📌 Project Overview

This project allows users to:

* Encrypt a text file into an unreadable format
* Decrypt the encrypted file back to its original content
* Protect sensitive information using a secret key

It is ideal for students and beginners learning about cybersecurity, cryptography, and secure file handling.

---

## ✨ Features

* 🔒 Encrypt any text file
* 🔓 Decrypt encrypted files
* 🗝️ Secret key–based protection
* 💻 Simple command‑line interface
* 📚 Clean and beginner‑friendly code

---

## 🔑 Encryption Method

This project uses symmetric key cryptography, where the same secret key is used for both encryption and decryption.

Algorithm Used:

* Fernet (from Python cryptography library)

* Fernet guarantees that:

* Data cannot be manipulated or read without the key

* Encryption is secure and authenticated

---

## 🛠️ Technologies Used

* Python 3
* Cryptography library (Fernet)
* File handling

---

## 📁 Project Structure

```
File-Encryption-Project/
│
├── file_encryption_tool.py    # Main program
├── secret.key                 # Encryption key
├── secret.txt                 # Original file
├── secret.txt.enc             # Encrypted file
├── decrypted_secret.txt       # Decrypted output

```

---

## ⚙️ Installation

1. Make sure Python 3 is installed on your system.
2. Download the project files.
3. Open a terminal in the project folder.
4. Install the required dependency:

```
pip install cryptography
```

---

## ▶️ Usage Guide

### 🔐 Encrypt a File

* Run the program

* Select option 1 — Encrypt File

* Enter file name

* Encrypted file will be created with .enc extension

---

### 🔓 Decrypt a File

* Run the program

* Select option 2 — Decrypt File

* Enter encrypted file name

* Original file will be restored
---

## ⚠️ Important Notes

* Keep `secret.key` safe. Without it, decryption is impossible.
* Do not share your key publicly.
* If the decrypted file is empty, ensure:

  * The correct key is used
  * The encrypted file is not corrupted

---

## 🎯 Learning Objectives

This project helps you understand:

* Basics of encryption and decryption
* Symmetric key cryptography
* Secure file handling in Python

---

## 👨‍💻 Author

Ravi varma

---

## ⭐ Support

If you found this project helpful, consider giving it a star ⭐ on GitHub.

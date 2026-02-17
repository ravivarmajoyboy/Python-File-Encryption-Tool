# 🔐 Secret File Encryption & Decryption Tool

A beginner-friendly Python project that demonstrates how to securely encrypt and decrypt text files using a secret key. This tool uses symmetric encryption to protect file contents and restore them only with the correct key.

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

## 🛠️ Technologies Used

* Python 3
* Cryptography library (Fernet)
* File handling

---

## 📁 Project Structure

```
secret-file-tool/
│
├── encrypt.py            # Script to encrypt files
├── decrypt.py            # Script to decrypt files
├── secret.key            # Generated encryption key
├── secret.txt            # Original file
├── encrypted_secret.txt  # Encrypted output
├── decrypted_secret.txt  # Decrypted output
└── README.md             # Project documentation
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

## ▶️ Usage

### 🔐 Encrypt a File

Run:

```
python encrypt.py
```

Output:

* Generates `secret.key` (if not already created)
* Creates `encrypted_secret.txt`

---

### 🔓 Decrypt a File

Run:

```
python decrypt.py
```

Output:

* Creates `decrypted_secret.txt` containing the original text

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

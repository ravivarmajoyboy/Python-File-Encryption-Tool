🔐 File Encryption & Decryption Tool (Python)
📌 Overview

The File Encryption & Decryption Tool is a Python-based cybersecurity project that enables secure protection of sensitive files using symmetric key cryptography. This tool allows users to encrypt files to prevent unauthorized access and decrypt them back when needed using the same secret key.

The project demonstrates practical implementation of cryptographic techniques used in cybersecurity for data protection, secure storage, and privacy.

🎯 Project Objectives

Implement file-level data protection

Demonstrate real-world encryption techniques

Protect confidential information from unauthorized access

Provide hands-on experience with cryptography in cybersecurity

🛡️ Key Features

🔑 Secure key generation

🔐 File encryption

🔓 File decryption

📁 Support for any file type

🧠 Menu-driven command-line interface

⚡ Fast and efficient processing

🧠 Technologies Used

Python

Cryptography Library (Fernet Symmetric Encryption)

File Handling

Command Line Interface (CLI)

🔑 Encryption Method

This project uses symmetric key cryptography, where the same secret key is used for both encryption and decryption.

Algorithm Used:

Fernet (from Python cryptography library)

Fernet guarantees that:

Data cannot be manipulated or read without the key

Encryption is secure and authenticated

⚙️ Installation & Setup
1️⃣ Install Python

Download and install Python (version 3.x).

2️⃣ Install Required Library

Run the following command in terminal:

pip install cryptography

3️⃣ Clone or Download Project

Download the project files from repository.

4️⃣ Run the Program
python file_encryption_tool.py

📖 Usage Guide
🔐 Encrypt a File

Run the program

Select option 1 — Encrypt File

Enter file name

Encrypted file will be created with .enc extension

🔓 Decrypt a File

Run the program

Select option 2 — Decrypt File

Enter encrypted file name

Original file will be restored

📂 Project Structure
File-Encryption-Project/
│
├── file_encryption_tool.py    # Main program
├── secret.key                 # Encryption key
├── secret.txt                 # Original file
├── secret.txt.enc             # Encrypted file
├── decrypted_secret.txt       # Decrypted output

📸 Output Screenshots

(Add your screenshots here)

Suggested screenshots:

Program execution

Encryption success

Encrypted file created

Decryption success

Final restored file

🚀 Applications

Secure file storage

Personal data protection

Confidential document security

Educational cybersecurity demonstrations

Privacy protection

⚠️ Security Note

The secret key must be kept secure. Anyone with access to the key can decrypt the encrypted files.

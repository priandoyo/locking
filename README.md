# Ransomware: File Encryption and Recovery Workshop

A hands-on cybersecurity workshop using **Google Colab and Python** to demonstrate how files can be encrypted (locked) and subsequently decrypted (unlocked).

This workshop introduces the basic principles of ransomware, symmetric encryption, encryption keys, and file recovery.

The exercise uses synthetic text files and the Python Fernet cryptographic library. No real customer data or external systems are involved.

## 1. Workshop Objectives

By completing this workshop, participants will understand:

- The difference between Google Drive and Google Colab.
- How Python creates and manages files and directories.
- What encryption and decryption mean.
- What a cryptographic key is.
- How symmetric encryption works using Fernet.
- How encrypted files can be restored using the correct key.
- Why encryption key management and backup are important for cybersecurity.

## 2. Understanding Google Drive vs Google Colab

Before starting, it is important to understand that Google Drive and Google Colab serve different purposes.

### Google Drive: File Storage

Google Drive is a cloud-based file storage and sharing service.

Think of it as an online folder where you can store documents, spreadsheets, images, and notebooks.

For example:

```text
Google Drive/
├── My Drive/
│   ├── Documents/
│   ├── Reports/
│   └── locking.ipynb
```

Google Drive stores files. It does not automatically execute Python code.

### Google Colab: Computing Environment

Google Colab provides a hosted Python runtime where Python code can be executed.

Think of Colab as a temporary computer or server in the cloud.

When you execute Python code in Colab:

- Python runs in the Colab runtime.
- Files can be created and processed in its filesystem.
- Libraries can be installed.
- Code can perform calculations, encryption, and decryption.

For this workshop, files are created under:

```text
/content/ransomware_lab/
```

This directory belongs to the Colab runtime, not automatically to Google Drive.

### How They Work Together

```text
Google Drive
(File Storage)
      |
      | Open notebook
      v
Google Colab
(Python Runtime)
      |
      | Execute Python code
      v
/content/
(Runtime Filesystem)
      |
      v
Create, Encrypt and Decrypt Files
```

**Important distinction:** Google Drive and Google Colab are separate services. Colab can access Google Drive when it is mounted, but the Colab runtime has its own filesystem.

The `/content/` directory is temporary runtime storage. Files stored there may disappear when the runtime is terminated or reset.

For this workshop, we use `/content/` to keep the exercise simple and isolated.

## 3. Understanding Encryption and Fernet

### What is Encryption?

Encryption is the process of transforming readable information (plaintext) into an unreadable format (ciphertext).

For example:

**Original information (plaintext):**

```text
Customer ID: C001
Name: John
Balance: 5000000
```

**After encryption (ciphertext):**

```text
gAAAAAB...
```

The encrypted content cannot be read as ordinary text. It must be decrypted using the appropriate key.

### What is Symmetric Encryption?

Symmetric encryption uses the same secret key for both encryption and decryption.

```text
Original Data
     |
     v
Encryption + Secret Key
     |
     v
Encrypted Data
     |
     v
Decryption + Same Secret Key
     |
     v
Original Data
```

Examples of symmetric encryption algorithms include AES (Advanced Encryption Standard).

### What is Fernet?

Fernet is a high-level symmetric authenticated encryption implementation provided by Python's `cryptography` library.

Fernet uses:

- AES-128 in CBC mode for encryption.
- HMAC-SHA256 for message authentication and integrity.
- PKCS7 padding for the encryption process.

Fernet is useful for this workshop because it provides a simple interface for encryption and decryption without requiring participants to implement cryptographic algorithms themselves.

The key is generated using:

```python
key = Fernet.generate_key()
```

The encryption object is initialized using:

```python
cipher = Fernet(key)
```

Encryption:

```python
encrypted = cipher.encrypt(original)
```

Decryption:

```python
decrypted = cipher.decrypt(encrypted)
```

The same secret key is used for both operations.

### Encryption Key

An encryption key is a secret value used by a cryptographic algorithm.

In this exercise, Fernet generates the key automatically.

The key is saved separately as:

```text
recovery.key
```

This allows the final workshop cell to retrieve the key and restore the encrypted files.

**Important:** In a real ransomware incident, the victim may not have access to the attacker's decryption key. Our workshop deliberately preserves a recovery key to demonstrate legitimate file recovery.

## 4. Workshop Environment

### Requirements

- Google account.
- Google Colab.
- Internet connection for installing the Python library.
- Basic familiarity with Python.

Python libraries:

```python
pathlib
cryptography
```

`pathlib` is included in Python. It is used to manage file and directory paths.

`cryptography` is installed in the notebook and provides the Fernet implementation.

### Open the Notebook

Open the notebook directly using Google Colab:

[Open Locking Notebook in Google Colab](https://colab.research.google.com/github/priandoyo/locking/blob/main/locking.ipynb)

Alternatively, download `locking.ipynb` from this repository and upload it to Google Colab.

## 5. Practical Exercise

The workshop consists of four notebook cells.

### Cell 1 — Generate Environment

**Objective:** Create the working directory and generate sample text files.

The Python code creates a directory structure:

```text
/content/
└── ransomware_lab/
    └── victim/
        ├── customer.txt
        ├── transaction.txt
        ├── employee.txt
        └── account.txt
```

The files contain synthetic banking information.

Example:

```text
customer.txt

Customer ID: C001
Name: John
Balance: 5000000
```

The Python code uses `pathlib` to create directories and write files.

At this stage, all files are readable in their original format.

![Cell 1 - Generate Environment](cell1.png)

### Cell 2 — Encrypt (Lock) Files

**Objective:** Encrypt the sample text files using Fernet.

The notebook performs the following operations:

1. Install the `cryptography` library.
2. Generate a secret encryption key.
3. Initialize the Fernet cipher.
4. Save the recovery key separately.
5. Read the original text files.
6. Encrypt their contents.
7. Save encrypted files using the `.locked` extension.
8. Remove the original plaintext files.

For example:

```text
Before:

customer.txt
transaction.txt
employee.txt
account.txt

After:

customer.locked
transaction.locked
employee.locked
account.locked
```

The `.locked` extension is simply a filename convention. The actual encryption is performed by Fernet.

At the end of this cell, the files are now encrypted.

![Cell 2 - Files Locked](cell2-locked.png)

### Cell 3 — Ransom Note

**Objective:** Display a message indicating that the files are encrypted.

The notebook creates a text file named:

```text
README_RESTORE.txt
```

The message informs the user that the files are no longer accessible in their original readable format.

This cell illustrates how a ransom note can be presented as part of a ransomware incident.

### Cell 4 — Decrypt (Unlock) Files

**Objective:** Restore the original files using the recovery key.

The notebook performs the following operations:

1. Read the previously saved `recovery.key`.
2. Initialize the Fernet cipher.
3. Locate all `.locked` files.
4. Read the encrypted content.
5. Decrypt the content using Fernet.
6. Restore the original `.txt` filenames.
7. Remove the encrypted versions.

For example:

```text
Before:

customer.locked
transaction.locked
employee.locked
account.locked

After:

customer.txt
transaction.txt
employee.txt
account.txt
```

The original file contents are restored.

![Cell 3 - Files Unlocked](cell3-unlocked.png)

## 6. Learning Outcomes

After completing the exercise, participants should understand the following concepts:

| Concept | Learning |
|---|---|
| File System | How Python creates and manages files |
| Encryption | How plaintext is transformed into ciphertext |
| Symmetric Encryption | How the same secret key encrypts and decrypts data |
| Fernet | How Python implements authenticated symmetric encryption |
| Key Management | Why encryption keys must be protected |
| Recovery | How encrypted files can be restored using the correct key |

## 7. Cybersecurity Discussion

The practical exercise provides a foundation for discussing ransomware and business continuity.

Consider the following questions:

1. What happens when an organization loses its encryption key?
2. What happens if the recovery key is stolen or compromised?
3. Why should backup storage be separated from production systems?
4. How can an organization detect unexpected file encryption?
5. Why should organizations regularly test their backup restoration procedures?
6. How does ransomware affect the availability of banking services?

### CIA Triad Perspective

Ransomware can affect the three fundamental information security objectives:

- **Confidentiality:** Attackers may also steal sensitive information.
- **Integrity:** Files may be modified, corrupted, or manipulated.
- **Availability:** Encrypted files may become inaccessible.

File encryption ransomware primarily demonstrates an availability impact, although real-world incidents can affect all three objectives.

## 8. Important Notes

This is an educational exercise demonstrating file encryption and recovery. It is not a complete ransomware implementation.

The exercise is deliberately limited to synthetic files in a dedicated Colab working directory.

The recovery key is preserved separately for the purpose of the workshop. In a production environment, encryption keys should be securely managed and protected, and backups should be maintained independently.

**The main lesson:** Encryption is a legitimate security technology. The security risk depends on how it is used, who controls the key, and whether an organization can recover its data.

---

## Repository

GitHub: [https://github.com/priandoyo/locking](https://github.com/priandoyo/locking)

Notebook: [locking.ipynb](locking.ipynb)

**Technology:** Python | Google Colab | Fernet | Cryptography

**Workshop topic:** Cybersecurity | Ransomware | Encryption | Data Recovery

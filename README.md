# CRYPTIX

A desktop cryptography app made with Python and PySide6.

## Features

- Encryption: AES-256-GCM text encryption and decryption
- Hashing: SHA-256, SHA-512, SHA3-256 and SHA3-512
- Password Lab: Generates secure passwords
- Cipher Lab: Caesar, Atbash and Vigenère ciphers
- Key Vault: Stores credentials locally, encrypted
- History: Keeps track of stuff you've done

## Tech used

- Python
- PySide6
- Cryptography
- SQLite

## Installation

Clone the repo and go into the folder.

Make a virtual env:

```bash
python -m venv .venv
```

Activate it (Linux):

```bash
source .venv/bin/activate
```

Install the dependancies:

```bash
pip install PySide6 cryptography
```

Run it:

```bash
python main.py
```

Made for Hack Club.

Thanks for checking out CRYPTIX! (if u made it this far, try pressing CTRL + H in CRYPTIX ;] )
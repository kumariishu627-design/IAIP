# IAIP - Intern Alpha Internship Project (Cyber Security)

Submitted by: **Isha Kumari**
Domain: **Cyber Security**

This repository contains solutions to all three Cyber Security tasks given by Intern Alpha.

| Task | Folder | Description |
|------|--------|-------------|
| 1 | `task1_caesar_cipher/` | Encrypt / decrypt text with the Caesar Cipher |
| 2 | `task2_image_encryption/` | Image encryption using pixel swapping + XOR |
| 3 | `task3_password_checker/` | Password complexity checker with feedback |

## Setup
```bash
git clone <your-repo-link>
cd IAIP
pip install -r requirements.txt   # needed only for Task 2
```
Python 3.8+ required.

---

## Task 1: Caesar Cipher
**Run:** `python task1_caesar_cipher/caesar_cipher.py`

- Menu-driven: encrypt, decrypt, brute-force, exit.
- User enters a message and a shift value (negative and large shifts also work).
- Preserves upper/lower case; digits, spaces and symbols are unchanged.
- Bonus: brute-force mode shows all 25 shifts, which demonstrates why Caesar cipher is insecure.

**Example**
```
Message: Hello, World!   Shift: 3   ->   Khoor, Zruog!
```

## Task 2: Pixel Manipulation for Image Encryption
**Run (menu):** `python task2_image_encryption/image_encryption.py`
**Run (command line):**
```bash
python task2_image_encryption/image_encryption.py encrypt input.png encrypted.png --key 12345
python task2_image_encryption/image_encryption.py decrypt encrypted.png decrypted.png --key 12345
```

**How it works**
1. **Pixel swapping:** all pixel positions are shuffled with a permutation generated from the secret key.
2. **Mathematical operation:** every pixel value is XOR-ed with a byte derived from the key.
3. Decryption applies the inverse of both steps in reverse order, so the original image is recovered exactly (verified: identical pixel arrays).
4. A wrong key gives a scrambled image, not the original.

`samples/` contains `original.png`, `encrypted.png` and `decrypted.png`.

**Note:** save encrypted images as PNG. JPEG is lossy and would corrupt the data. This is an educational tool, not production-grade encryption.

## Task 3: Password Complexity Checker
**Run:** `python task3_password_checker/password_checker.py`

Checks:
- Length (8 / 12 / 16+)
- Uppercase, lowercase, digits, special characters
- Penalties for common passwords (e.g. `password`), repeated characters (`aaa`) and sequences (`1234`, `qwer`)

Output: strength level (Very Weak to Very Strong), a score bar out of 8, and specific suggestions to improve. Input is hidden using `getpass`.

**Example**
```
Hello@123            -> Medium (6/8)
Tr!ckyP@ssw0rd#2026  -> Very Strong (8/8)
```

---

## Cyber security concepts covered
Symmetric encryption, substitution ciphers, cryptanalysis (brute force), permutation and XOR diffusion, password entropy and credential hygiene.

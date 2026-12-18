# Hybrid Encryption System Using AES and RSA

**Developed by Muhammad Imran**

A Java Swing desktop application demonstrating hybrid encryption. It encrypts file and text data with AES-256-GCM and protects the AES key using RSA-2048 with OAEP-SHA256.

## Features

- User sign-up and sign-in interface
- RSA-2048 public/private key-pair generation
- File encryption and decryption (`.henc` package format)
- Text encryption and decryption (Base64 output)
- AES-GCM integrity verification
- Local processing: file contents and keys are handled on the computer running the app
- GUI process log and an overview of how hybrid encryption works

## Technologies

- Java
- Java Swing (GUI)
- Java Cryptography Architecture (JCA/JCE)
- AES-256-GCM
- RSA-2048-OAEP with SHA-256

## Requirements

- JDK 11 or newer (JDK 17+ recommended)
- A desktop environment capable of displaying Swing windows

## Run the application

Open a terminal in the project folder.

### Compile

```bash
javac SecurePortal.java
```

### Run

```bash
java SecurePortal
```

The login/sign-up window should open. Create an account, then sign in.

## How to use

1. Launch the application and create an account.
2. Open **RSA Key Management** and generate a key pair.
3. Share `public.key` with the person who will encrypt data for you. Keep `private.key` confidential and backed up.
4. For file encryption, select the source file and recipient's public key, then click **Encrypt File**. The output is saved with `.henc` appended.
5. To decrypt, select the `.henc` file and your matching private key, then click **Decrypt File**.
6. For text encryption/decryption, use the **Text Encryption** tab and select the appropriate key.

## Important security notes

- This is an educational/demo desktop project, not a production-ready identity or secure storage service.
- The current sign-up implementation uses a four-digit numeric password and a salted SHA-256 hash. SHA-256 alone is not a password-hardening algorithm; production software should use Argon2id, scrypt, or PBKDF2 with a suitable work factor and longer passwords.
- `users.dat` is a local account file and is not a server-side user database.
- Keep private keys secure. Anyone with the matching private key can decrypt files intended for that key pair.
- Do not commit private keys, real user data, encrypted sensitive files, or generated `users.dat` to a public repository.
- Encryption is performed locally by this Swing application. GitHub Pages cannot host/run this Java desktop GUI as a website.

## Project files

```text
Hybrid-Encryption-System/
├── SecurePortal.java
├── README.md
├── .gitignore
├── LICENSE
└── CONTRIBUTING.md
```

## Author

**Muhammad Imran**

## License

See [LICENSE](LICENSE).

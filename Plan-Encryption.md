Encryption Planning:
--------------------

### 1\. Encryption Library:

-   Selection of a robust encryption library is critical. The program uses the `cryptography` library, a widely recognized and secure choice for cryptographic operations.

### 2\. Algorithm Choice:

-   AES (Advanced Encryption Standard) is chosen for its widespread use and strong security. The GCM (Galois/Counter Mode) mode is employed for authenticated encryption.

### 3\. Key Derivation:

-   To derive a secure encryption key from the user's master password, PBKDF2-HMAC-SHA256 (Password-Based Key Derivation Function 2) is employed. A high number of iterations (100,000) ensures key strength.

### 4\. Nonce Generation:

-   Each encryption operation requires a unique nonce. The program uses a randomly generated 16-byte nonce for each encryption.

### 5\. Authentication Tag:

-   GCM mode provides an authentication tag for verifying data integrity. The tag is included in the encrypted data.

### 6\. Data Encoding:

-   Base64 encoding is used to represent binary data as ASCII text, facilitating storage and transmission of encrypted data.

Encryption Implementation:
--------------------------

### 1\. Key Derivation:

-   The `_derive_key` function uses the user's master password and a random salt to derive a secure key using PBKDF2-HMAC-SHA256.

### 2\. Encryption:

-   The `_encrypt` function takes plaintext, encrypts it using AES-GCM, and returns a Base64-encoded string containing the nonce, authentication tag, and ciphertext.

### 3\. Decryption:

-   The `_decrypt` function reverses the encryption process. It decodes the Base64 string, extracts the nonce and authentication tag, and decrypts the ciphertext to obtain the original plaintext.

Integration in Password Manager:
--------------------------------

### 1\. Secure Storage:

-   Password entries (websites, usernames, passwords) are encrypted before storage in the JSON file. This ensures that even if the file is accessed, the sensitive information remains confidential.

### 2\. Secure Retrieval:

-   During loading, the program decrypts the stored entries using the user's master password. This allows the Password Manager to retrieve and display the decrypted data.

### 3\. User Authentication:

-   The master password serves as the key for encryption and is crucial for decrypting and accessing stored passwords. It acts as the primary authentication factor.
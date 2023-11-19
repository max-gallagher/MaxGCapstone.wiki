# Encryption Implementation

Encryption Implementation Overview:
-----------------------------------

### 1\. Key Derivation:

-   The `_derive_key` function utilizes the PBKDF2-HMAC-SHA256 algorithm for key derivation.
-   It takes the user's master password and a randomly generated salt to derive a secure encryption key.
-   Parameters like the number of iterations (100,000) and key length (32 bytes) are chosen for security reasons.

### 2\. Encryption:

-   The `_encrypt` function employs AES-GCM for authenticated encryption.
-   A 16-byte nonce is generated using `os.urandom(16)` for each encryption operation.
-   The plaintext is encrypted using the derived key, and the resulting ciphertext, along with the nonce and authentication tag, is Base64 encoded.

### 3\. Decryption:

-   The `_decrypt` function reverses the encryption process.
-   It decodes the Base64 string to obtain the nonce, authentication tag, and ciphertext.
-   Using these components and the derived key, it decrypts the ciphertext to obtain the original plaintext.

### 4\. Integration in Password Manager:

-   Password entries are encrypted before storage in the JSON file using the `_encrypt` function.
-   During loading, the program decrypts the stored entries using the user's master password and the `_decrypt` function.
-   This ensures that only users with the correct master password can access the stored passwords.


# Functions made

### Function to derive a key from the master password
    def _derive_key(self, password):
        salt = b'some_random_salt'
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            iterations=100000,
            salt=salt,
            length=32,
            backend=default_backend()
        )
        key = kdf.derive(password.encode())
        return key

### Function to encrypt data
    def _encrypt(self, plaintext, key):
        nonce = os.urandom(16)  # Generate a new nonce for each encryption
        cipher = Cipher(algorithms.AES(key), modes.GCM(nonce), backend=default_backend())
        encryptor = cipher.encryptor()
        ciphertext = encryptor.update(plaintext.encode()) + encryptor.finalize()
        return base64.urlsafe_b64encode(nonce + encryptor.tag + ciphertext).decode()

### Function to decrypt data
    def _decrypt(self, ciphertext, key):
        try:
            data = base64.urlsafe_b64decode(ciphertext)
            nonce = data[:16]
            tag = data[16:32]  # Extract the authentication tag

            if len(tag) < 16:
                raise ValueError("Authentication tag must be 16 bytes or longer.")

            cipher = Cipher(algorithms.AES(key[:32]), modes.GCM(nonce, tag))
            decryptor = cipher.decryptor()
            plaintext = decryptor.update(data[32:])
            plaintext += decryptor.finalize()
            return plaintext.decode()
        except binascii.Error as e:
            print(f"Error decoding base64: {e}")
            return ""
        except cryptography.exceptions.InvalidTag:
            print("Authentication tag verification failed. The provided tag is incorrect.")
            return ""
        except ValueError as ve:
            print(f"ValueError: {ve}")
            return ""
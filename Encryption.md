class PasswordManagerWidget(QWidget):
    # ... (existing code) ...

    # Function to derive a key from the master password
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

    # Function to encrypt data
    def _encrypt(self, plaintext, key):
        nonce = os.urandom(16)  # Generate a new nonce for each encryption
        cipher = Cipher(algorithms.AES(key), modes.GCM(nonce), backend=default_backend())
        encryptor = cipher.encryptor()
        ciphertext = encryptor.update(plaintext.encode()) + encryptor.finalize()
        return base64.urlsafe_b64encode(nonce + encryptor.tag + ciphertext).decode()

    # Function to decrypt data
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
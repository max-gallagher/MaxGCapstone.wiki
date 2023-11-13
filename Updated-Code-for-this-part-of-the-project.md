Main Application Window (`PasswordManager`):
--------------------------------------------

The `PasswordManager` class defines the main window of the application. It sets the window title, size, and initializes the login widget (`LoginWidget`) as the initial central widget. The main window serves as the entry point for the Password Manager application.

class PasswordManager(QMainWindow):

```
class PasswordManager(QMainWindow):

    def __init__(self):

        super().__init__()

        self.setWindowTitle("Password Manager")

        self.setGeometry(100, 100, 600, 400)

        # Set the login widget as the initial central widget

        self.login_widget = LoginWidget(self)

        self.setCentralWidget(self.login_widget)
```

User Login Widget (`LoginWidget`):
----------------------------------

The `LoginWidget` class handles user authentication. It includes input fields for the username and password, as well as a login button. Upon clicking the login button, the program checks the provided credentials against a predefined user database (`user_exists` function). If the login is successful, the user is prompted to enter a master password. Upon entering the master password, the application transitions to the password management widget (`PasswordManagerWidget`).

```
class LoginWidget(QWidget):

    def __init__(self, parent):

        super().__init__()

        self.parent = parent

        layout = QVBoxLayout()

        self.username_label = QLabel("Username:")

        self.username_entry = QLineEdit()

        self.password_label = QLabel("Password:")

        self.password_entry = QLineEdit()

        self.password_entry.setEchoMode(QLineEdit.Password)

        self.login_button = QPushButton("Login")

        self.login_button.clicked.connect(self.login)

        layout.addWidget(self.username_label)

        layout.addWidget(self.username_entry)

        layout.addWidget(self.password_label)

        layout.addWidget(self.password_entry)

        layout.addWidget(self.login_button)

        self.setLayout(layout)

    def login(self):

        username = self.username_entry.text()

        password = self.password_entry.text()

        # Check if the provided username and password exist in the user database

        if user_exists(username, password):

            master_password, ok = QInputDialog.getText(self, 'Master Password', 'Enter your master password:')

            if ok:

                # If login is successful, switch to the password manager widget

                self.parent.setCentralWidget(PasswordManagerWidget(self.parent, username, master_password))

        else:

            QMessageBox.warning(self, "Login Failed", "Invalid username or password. Please try again.")
```

Password Management Widget (`PasswordManagerWidget`):
-----------------------------------------------------

The `PasswordManagerWidget` class is the core of the Password Manager application. It allows users to generate, save, and manage passwords. The widget includes input fields for website, username, password length, and generated passwords. Additionally, it features buttons for password generation, saving passwords, and toggling the visibility of stored passwords.
```
class PasswordManagerWidget(QWidget):
    def __init__(self, parent, username, master_password):
        super().__init__()

        self.parent = parent
        self.username = username
        self.passwords = []
        self.password_key = self._derive_key(master_password)

        # Load stored passwords from a JSON file
        self.load_passwords()

        layout = QVBoxLayout()

        form_layout = QFormLayout()
        self.website_entry = QLineEdit()
        self.username_entry = QLineEdit()
        self.password_entry = QLineEdit()
        self.password_entry.setEchoMode(QLineEdit.Password)
        self.length_entry = QLineEdit()
        self.generate_button = QPushButton("Generate Password")
        self.generate_button.clicked.connect(self.generate_password)
        self.save_button = QPushButton("Save Password")
        self.save_button.clicked.connect(self.save_password)
        self.result_label = QLabel()

        form_layout.addRow("Website:", self.website_entry)
        form_layout.addRow("Username:", self.username_entry)
        form_layout.addRow("Password Length:", self.length_entry)
        form_layout.addRow("Password Generated:", self.password_entry)
        form_layout.addRow(self.generate_button)
        form_layout.addRow(self.save_button)
        form_layout.addRow(self.result_label)

        layout.addLayout(form_layout)

        self.password_list = QListWidget()
        layout.addWidget(self.password_list)

        self.show_password_button = QPushButton("Show Passwords")
        self.show_password_button.clicked.connect(self.show_passwords)
        layout.addWidget(self.show_password_button)

        self.setLayout(layout)
```

### Key Functions:

-   Password Generation (`generate_password`): Generates a random password based on user-specified length and displays it in the corresponding input field.

```
    def generate_password(self):
        try:
            length = int(self.length_entry.text())
            characters = string.ascii_letters + string.digits + string.punctuation
            password = ''.join(random.choice(characters) for _ in range(length))
            self.password_entry.setText(password)
        except ValueError:
            QMessageBox.warning(self, "Invalid Length", "Please enter a valid password length.")
```

-   Saving Passwords (`save_password`): Captures website, username, and password input, creates a timestamp, and saves the password entry. The data is encrypted before being stored in a JSON file.

```
def save_password(self):
        website = self.website_entry.text()
        username = self.username_entry.text()
        password = self.password_entry.text()

        # Get the current date and time
        current_datetime = datetime.datetime.now()

        if not website or not username or not password:
            QMessageBox.warning(self, "Error", "Please enter website, username, and password.")
            return

        # Create a password entry dictionary with a timestamp
        entry = {
            "website": website,
            "username": username,
            "password": password,
            "timestamp": current_datetime.strftime("%Y-%m-%d %H:%M:%S")  # Format the timestamp
        }
        self.passwords.append(entry)
        self.save_passwords()  # Save the updated password list to a JSON file
        self.update_password_list()  # Update the displayed password list
        self.clear_entries()  # Clear the input fields
        self.result_label.setText("Password saved successfully!")
```

-   Showing Passwords (`show_passwords`): Toggles the visibility of stored passwords, displaying or hiding them in the list.

```
 def show_passwords(self):
        for index in range(self.password_list.count()):
            item = self.password_list.item(index)
            password_item = self.passwords[index]
            item_text = f"Website: {password_item['website']} | Username: {password_item['username']} | Date Generated: {password_item['timestamp']} | Password: {password_item['password']}"
            item.setText(item_text)

            # Toggle the "show_password" flag
            password_item["show_password"] = not password_item.get("show_password", False)
```

-   Loading and Saving Passwords (`load_passwords` and `save_passwords`): Reads encrypted password data from a JSON file, decrypts it, and updates the password list. The updated password list is encrypted and saved back to the file.

```
 # Function to load passwords from a JSON file
    def load_passwords(self):
        try:
            with open(f"{self.username}_passwords.json", "r") as file:
                encrypted_passwords = json.load(file)

            for entry in encrypted_passwords:
                decrypted_entry = {
                    "website": self._decrypt(entry['website'], self.password_key),
                    "username": self._decrypt(entry['username'], self.password_key),
                    "password": self._decrypt(entry['password'], self.password_key),
                    "timestamp": entry['timestamp']
                }
                self.passwords.append(decrypted_entry)

        except FileNotFoundError:
            self.passwords = []
        except json.decoder.JSONDecodeError:
            print("JSON file is empty or not in a valid format.")

    # Function to save passwords to a JSON file
    def save_passwords(self):
        encrypted_passwords = []
        for entry in self.passwords:
            encrypted_entry = {
                "website": self._encrypt(entry['website'], self.password_key),
                "username": self._encrypt(entry['username'], self.password_key),
                "password": self._encrypt(entry['password'], self.password_key),
                "timestamp": entry['timestamp']
            }
            encrypted_passwords.append(encrypted_entry)

        with open(f"{self.username}_passwords.json", "w") as file:
            json.dump(encrypted_passwords, file)
```

-   Encryption and Decryption (`_encrypt` and `_decrypt`): Utilizes the `cryptography` library to encrypt and decrypt sensitive data. The master password is used to derive an encryption key (`_derive_key`). The encryption process involves generating a nonce, encrypting the plaintext, and appending the nonce and tag. Decryption extracts the nonce and tag for authentication before decrypting the ciphertext.

### Function to derive a key from the master password
```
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
```

### Function to encrypt data

```
def _encrypt(self, plaintext, key):
        nonce = os.urandom(16)  # Generate a new nonce for each encryption
        cipher = Cipher(algorithms.AES(key), modes.GCM(nonce), backend=default_backend())
        encryptor = cipher.encryptor()
        ciphertext = encryptor.update(plaintext.encode()) + encryptor.finalize()
        return base64.urlsafe_b64encode(nonce + encryptor.tag + ciphertext).decode()
```

### Function to decrypt data
```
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
```

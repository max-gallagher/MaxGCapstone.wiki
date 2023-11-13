Main Application Window (`PasswordManager`):
--------------------------------------------

The `PasswordManager` class defines the main window of the application. It sets the window title, size, and initializes the login widget (`LoginWidget`) as the initial central widget. The main window serves as the entry point for the Password Manager application.

>    class PasswordManager(QMainWindow):

>        def __init__(self):

>            super().__init__()

>            self.setWindowTitle("Password Manager")

>            self.setGeometry(100, 100, 600, 400)

>            # Set the login widget as the initial central widget

>            self.login_widget = LoginWidget(self)

>            self.setCentralWidget(self.login_widget)


User Login Widget (`LoginWidget`):
----------------------------------

The `LoginWidget` class handles user authentication. It includes input fields for the username and password, as well as a login button. Upon clicking the login button, the program checks the provided credentials against a predefined user database (`user_exists` function). If the login is successful, the user is prompted to enter a master password. Upon entering the master password, the application transitions to the password management widget (`PasswordManagerWidget`).

Password Management Widget (`PasswordManagerWidget`):
-----------------------------------------------------

The `PasswordManagerWidget` class is the core of the Password Manager application. It allows users to generate, save, and manage passwords. The widget includes input fields for website, username, password length, and generated passwords. Additionally, it features buttons for password generation, saving passwords, and toggling the visibility of stored passwords.

### Key Functions:

-   Password Generation (`generate_password`): Generates a random password based on user-specified length and displays it in the corresponding input field.

-   Saving Passwords (`save_password`): Captures website, username, and password input, creates a timestamp, and saves the password entry. The data is encrypted before being stored in a JSON file.

-   Showing Passwords (`show_passwords`): Toggles the visibility of stored passwords, displaying or hiding them in the list.

-   Loading and Saving Passwords (`load_passwords` and `save_passwords`): Reads encrypted password data from a JSON file, decrypts it, and updates the password list. The updated password list is encrypted and saved back to the file.

-   Encryption and Decryption (`_encrypt` and `_decrypt`): Utilizes the `cryptography` library to encrypt and decrypt sensitive data. The master password is used to derive an encryption key (`_derive_key`). The encryption process involves generating a nonce, encrypting the plaintext, and appending the nonce and tag. Decryption extracts the nonce and tag for authentication before decrypting the ciphertext.
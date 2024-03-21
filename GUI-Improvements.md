## Updated Login GUI

The main changes that were made on the login page where ones to improve visuals when it comes to clarity and all around making it more pleasant to look at. This was done by improving font size, adding a title banner, and adding color to buttons.

```python
class PasswordManager(QMainWindow):
    # Main window for the Password Manager application.

    def __init__(self):
        # Initialize the PasswordManager
        super().__init__()

        # Set window title and initial size
        self.setWindowTitle("Password Manager")

        # Initialize the login widget
        self.login_widget = LoginWidget(self)
        self.setCentralWidget(self.login_widget)
        self.setGeometry(100, 100, 850, 400)  

class LoginWidget(QWidget):
    # Widget for the login page of the Password Manager.

    def __init__(self, parent):
        # Initialize the LoginWidget.
        super().__init__()
        self.parent = parent  # Reference to the parent window

        layout = QVBoxLayout()  # Vertical layout for the login page

        # Title Banner
        title_banner = QLabel("Max Guard (Name is W.I.P)")
        title_banner.setAlignment(Qt.AlignCenter)
        title_banner.setFont(QFont("Tahoma", 24, QFont.Bold))  # Set font to Tahoma
        layout.addWidget(title_banner)

        # Username and Password Fields
        self.username_label = QLabel("Username:")
        self.username_label.setFont(QFont("Arial", 14, QFont.Bold))  # Increase font size and set bold
        self.username_entry = QLineEdit()
        self.username_entry.setFont(QFont("Arial", 12))  # Set font size for username entry
        self.password_label = QLabel("Password:")
        self.password_label.setFont(QFont("Arial", 14, QFont.Bold))  # Increase font size and set bold
        self.password_entry = QLineEdit()
        self.password_entry.setEchoMode(QLineEdit.Password)
        self.password_entry.setFont(QFont("Arial", 12))  # Set font size for password entry

        # Login and Create User Buttons
        self.login_button = QPushButton("Login")
        self.login_button.clicked.connect(self.login)

        self.create_user_button = QPushButton("Create New User")
        self.create_user_button.clicked.connect(self.create_new_user)

        # Add widgets to the layout
        layout.addWidget(self.username_label)
        layout.addWidget(self.username_entry)
        layout.addWidget(self.password_label)
        layout.addWidget(self.password_entry)
        layout.addWidget(self.login_button)
        layout.addWidget(self.create_user_button)

        self.setLayout(layout)  # Set the layout for the widget
```

## Updated Password Manager Page GUI

```python
class PasswordManagerWidget(QWidget):
    # Widget for managing passwords.

    def __init__(self, parent, username, master_password):
        # Initialize the PasswordManagerWidget.
        super().__init__()

        self.parent = parent
        self.username = username
        self.passwords = []
        self.password_key = self._derive_key(master_password)

        self.setGeometry(100, 100, 850, 1000)  # Initial size of the window

        self.load_passwords()  # Load passwords from S3

        layout = QVBoxLayout()  # Vertical layout for the widget

        # Form layout for password input fields
        form_layout = QFormLayout()
        self.website_entry = QLineEdit()
        self.username_entry = QLineEdit()
        self.password_entry = QLineEdit()
        self.password_entry.setEchoMode(QLineEdit.Password)
        self.length_entry = QLineEdit()
        self.custom_password_entry = QLineEdit()  # Add custom password entry field
        self.generate_button = QPushButton("Generate Password")
        self.generate_button.clicked.connect(self.generate_password)
        self.save_button = QPushButton("Save Password")
        self.save_button.clicked.connect(self.save_password)
        self.delete_password_button = QPushButton("Delete")  # Button to delete password
        self.delete_password_button.clicked.connect(self.delete_password)  # Connect delete button to delete_password method
        self.result_label = QLabel()

        # Add widgets to the form layout
        form_layout.addRow("Website:", self.website_entry)
        form_layout.addRow("Username:", self.username_entry)
        form_layout.addRow("Password Length:", self.length_entry)
        form_layout.addRow("Custom Password:", self.custom_password_entry)  # Add custom password entry field
        form_layout.addRow(self.generate_button)
        form_layout.addRow(self.save_button)
        form_layout.addRow(self.delete_password_button)
        form_layout.addRow(self.result_label)

        layout.addLayout(form_layout)  # Add form layout to the main layout

        # List widget to display passwords
        self.password_list = QListWidget()
        self.password_list.itemClicked.connect(self.copy_password_to_clipboard)  # Connect itemClicked signal to copy_password_to_clipboard method
        layout.addWidget(self.password_list)

        # Button to show/hide passwords
        self.show_password_button = QPushButton("Show/Hide Passwords")
        self.show_password_button.clicked.connect(self.toggle_show_passwords)  # Correct the connection
        layout.addWidget(self.show_password_button)

        # Buttons for sorting passwords
        self.sort_by_website_button = QPushButton("Sort by Website")
        self.sort_by_website_button.clicked.connect(self.sort_by_website)
        self.sort_by_username_button = QPushButton("Sort by Username")
        self.sort_by_username_button.clicked.connect(self.sort_by_username)
        self.sort_by_datetime_button = QPushButton("Sort by Date/Time")  # Button to sort by date/time
        self.sort_by_datetime_button.clicked.connect(self.sort_by_datetime)  # Connect button to sort_by_datetime method

        # Add sort buttons to layout
        layout.addWidget(self.sort_by_website_button)
        layout.addWidget(self.sort_by_username_button)
        layout.addWidget(self.sort_by_datetime_button)

        self.setLayout(layout)  # Set the layout for the widget
```
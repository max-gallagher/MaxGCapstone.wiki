# Custom Password Implementation in Password Manager Application 
(accessibility feature)

## Overview

In the Password Manager application, a custom password feature has been implemented to allow users to specify their own passwords when generating new password entries. This feature allows for increased flexibility and accessibility by giving users control over the passwords they use for various accounts and websites.

## Implementation Details

### User Interface

A new input field labeled "Custom Password" has been added to the password input form in the Password Manager widget. This field allows users to enter their desired password manually if they choose not to generate a random password.

```python
self.custom_password_entry = QLineEdit()  # Add custom password entry field
```

### Saving Custom Passwords

When the user clicks the "Generate and Save Password" button, the application checks if the "Custom Password" field is populated. If it is, the entered custom password is used for the new password entry. Otherwise, if the custom password field is empty, the application proceeds to generate a random password based on the specified length.

```python
if custom_password:  # Use custom password if provided
    password = custom_password
else:
    try:
        password_length = int(password_length_text)
        if password_length < 8:
            QMessageBox.warning(self, "Weak Password", "Password length must be at least 8 characters.")
            return
        password = self.generate_random_password(password_length)
    except ValueError:
        QMessageBox.warning(self, "Invalid Length", "Please enter a valid password length.")
        return
```

### Password Strength Validation
If the user enters a custom password, the application performs a password strength validation to ensure that the password meets certain criteria. These criteria include having at least one uppercase letter, one lowercase letter, one digit, and one special character. This validation ensures that the custom password meets basic security standards.

```python
def is_secure_password(self, password):
    # Validate password strength (at least one uppercase, one lowercase, one digit, and one special character)
    if not any(char.isupper() for char in password):
        return False
    if not any(char.islower() for char in password):
        return False
    if not any(char.isdigit() for char in password):
        return False
    if not any(char in string.punctuation for char in password):
        return False
    return True
```

Here is the error you get if you do not follow the required fields:

```python
if custom_password and not self.is_secure_password(custom_password):
    QMessageBox.warning(self, "Weak Password", "Password must contain at least one uppercase letter, one lowercase letter, one digit, and one special character.")
    return
```
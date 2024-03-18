# Copy Password Function

## Overview
The "Copy Password" function in the Password Manager application allows users to easily copy passwords to the clipboard for convenient usage. This function improves user accessibility by providing a quick way to access and use passwords without manually typing them.

## How it works

* This make use of the QApplication.clipboard method in order to access you clipboard and copy the password to it  

* All you need to do to copy a password from the app is once you are logged into the GUI click on one of the passwords, that password will now be copied to your clipboard and can now be pasted 

## Function Code
```python
def copy_password_to_clipboard(self, item):
    # Copy password to clipboard.
    password = item.text().split("Password: ")[-1]
    clipboard = QApplication.clipboard()
    clipboard.setText(password)
```

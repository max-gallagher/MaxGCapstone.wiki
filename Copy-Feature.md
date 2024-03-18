# Copy Password Function

## Overview
The "Copy Password" function in the Password Manager application allows users to easily copy passwords to the clipboard for convenient usage. This function improves user accessibility by providing a quick way to access and use passwords without manually typing them.

## Implementation Details
The implementation of the "Copy Password" function involves the following steps:
1. **Selection**: When a user clicks on a password entry in the password list, the corresponding password is selected.
2. **Extraction**: The password text is extracted from the selected password entry.
3. **Copying**: The extracted password text is copied to the system clipboard.

## Function Code
```python
def copy_password_to_clipboard(self, item):
    # Copy password to clipboard.
    password = item.text().split("Password: ")[-1]
    clipboard = QApplication.clipboard()
    clipboard.setText(password)

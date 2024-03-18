# Deleting Passwords Function

## Overview
The "Delete Passwords" function in the Password Manager application enables users to remove passwords from their saved list. This feature provides users with control over their stored passwords and allows them to manage their password entries effectively.

## How it works

* Once logged into the GUI on the password manager page there is now a "Delete" button

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/30977188-65f6-4b80-b92c-d94b0cf56919)

* In order to delete a password all you need to do is click on a password (it will be highlighted blue) and then click the delete button

## Function Code 
```python
def delete_password(self):
    # Delete selected password.
    selected_items = self.password_list.selectedItems()
    if selected_items:
        selected_item = selected_items[0]
        index = self.password_list.row(selected_item)
        del self.passwords[index]
        self.save_passwords()
        self.update_password_list()
        QMessageBox.information(self, "Password Deleted", "Password deleted successfully.")
    else:
        QMessageBox.warning(self, "No Password Selected", "Please select a password to delete.") 
```
## Required GUI changes

GUI buttons to use the function
```python
 self.delete_password_button = QPushButton("Delete")  # Button to delete password
        self.delete_password_button.clicked.connect(self.delete_password)  # Connect delete button to delete_password method
```

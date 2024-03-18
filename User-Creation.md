# User Creation Function

## Overview
The User Creation function in the Password Manager application allows for the creation of new user accounts. This feature enables the creation of new users into the system through AWS, granting them access to the password management functionality.

## How it Works

* When the program first starts running and you are at the login screen below the login button there will now be an option to create a new user

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/c1209d5b-555e-452b-b8c2-07cb7b4471c9)

* Once you click that you will be asked to type a username and a new password

* This will now add these two to the users file in the S3 Bucket

## Function Code
```python
def create_new_user(self):
    # Handle creating a new user.
    username, ok = QInputDialog.getText(self, 'Create New User', 'Enter new username:')
    if ok:
        password, ok = QInputDialog.getText(self, 'Create New User', 'Enter password:')
        if ok:
            try:
                # Load existing users from S3
                obj = s3.get_object(Bucket='mgcapstonepasswordmanager', Key="users.json")
                users = json.loads(obj['Body'].read().decode('utf-8'))
            except Exception as e:
                print(f"Error loading users: {e}")
                users = {}

            # Add new user to the dictionary
            users[username] = password

            try:
                # Save updated user dictionary to S3
                s3.put_object(Bucket='mgcapstonepasswordmanager', Key="users.json", Body=json.dumps(users))
                QMessageBox.information(self, "New User Created", "New user created successfully.")
            except Exception as e:
                print(f"Error creating new user: {e}")
```

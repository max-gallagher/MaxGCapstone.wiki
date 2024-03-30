# Multi-Factor Authentication (MFA) Setup

## Overview
MFA is something that is extremely important for having a secure password manager, I ended up deciding on using email based MFA as it is the most accessible and easy to set up. This was done by making use of the smtplib and email.mime.text python libraries as well as gmails smtp service.

## Implementation Details

### Gmail Setup

* Create a new gmail account to use to send the MFA email

* Set up MFA for that new gmail account (as of September 2023 this is required for this to work)

* Go to https://myaccount.google.com/u/3/apppasswords and put in the name of the app you are using

![image](https://github.com/max-gallagher/MaxGCapstone/assets/70865313/6a614dc1-38f2-4d49-ba17-9d18519dae8b)

* Save the password that you are given as it will be the password you put in your code

### Libraries Used

**smtplib**: The `smtplib` module in Python is used for sending email messages via SMTP. It lets us establish an SMTP connection to an email server (in this case gmail) and send email messages through the program.

**email.mime.text**: The `email.mime.text` module allows the creation of MIME email message objects with text content. This allowed me to easily format the email being sent from the program

### Username Requirement
To enforce MFA, we require users to log in using their email address as the username. This ensures that we have a verified email address for sending MFA verification codes.

```python
def login(self):
    # Handle login functionality.
    username = self.username_entry.text()
    password = self.password_entry.text()

    if user_exists(username, password):
        # Generate verification code and send email
        verification_code = generate_verification_code()
        send_verification_email(username, verification_code)
        # Prompt for verification code
        entered_code, ok = QInputDialog.getText(self, 'Verification Code', 'Enter the verification code sent to your email:')
        if ok and verify_code(entered_code, verification_code):
            # Switch to PasswordManagerWidget if verification successful
            master_password, ok = QInputDialog.getText(self, 'Master Password', 'Enter your master password:')
            if ok:
                # Switch to PasswordManagerWidget if master password is entered correctly
                self.parent.setCentralWidget(PasswordManagerWidget(self.parent, username, master_password))
        else:
            QMessageBox.warning(self, "Verification Failed", "Invalid verification code. Please try again.")
    else:
        QMessageBox.warning(self, "Login Failed", "Invalid username or password. Please try again.")
```

### Sending Verification Email
When a user logs in with their email address, we generate a random verification code and send it to the user's email address using the SMTP protocol. We utilized the smtplib library in Python to achieve this functionality.
```python
def send_verification_email(email, code):
    # Send verification code to the user's email.
    subject = "Verification Code for Max Guard"
    body = f"Your verification code for Max Guard is: {code}"
    message = MIMEText(body)
    message['Subject'] = subject
    message['From'] = EMAIL_SENDER
    message['To'] = email

    try:
        with smtplib.SMTP_SSL(SMTP_SERVER, SMTP_PORT) as server:
            server.login(EMAIL_SENDER, EMAIL_SENDER_PASSWORD)
            server.send_message(message)
            print("Verification email sent successfully.")
    except Exception as e:
        print(f"Error sending verification email: {e}")
```

### Verification Code Input
After sending the verification code, we prompt the user to input the code they received via email. This code is then compared with the generated verification code to authenticate the user.

```python
if ok and verify_code(entered_code, verification_code):
 def login(self):
        # Handle login functionality.
        username = self.username_entry.text()
        password = self.password_entry.text()

        if user_exists(username, password):
            # Generate verification code and send email
            verification_code = generate_verification_code()
            send_verification_email(username, verification_code)
            # Prompt for verification code
            entered_code, ok = QInputDialog.getText(self, 'Verification Code', 'Enter the verification code sent to your email:')
            if ok and verify_code(entered_code, verification_code):
                # Switch to PasswordManagerWidget if verification successful
                master_password, ok = QInputDialog.getText(self, 'Organizational Group', 'Enter what organizational group you want to use:')
                if ok:
                    # Switch to PasswordManagerWidget if master password is entered correctly
                    self.parent.setCentralWidget(PasswordManagerWidget(self.parent, username, master_password))
            else:
                QMessageBox.warning(self, "Verification Failed", "Invalid verification code. Please try again.")
        else:
            QMessageBox.warning(self, "Login Failed", "Invalid username or password. Please try again.")
```
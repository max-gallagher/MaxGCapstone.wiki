# Sorting Functions

## Overview
The sorting functions in the Password Manager application allow users to organize their password entries based on different criteria. These functions enhance usability by providing users with flexibility in managing and accessing their stored passwords.

# How they work

* Once logged in and on the password manager page there will now be 3 buttons on the bottom of the page for the 3 different ways I have set up for sorting

* Sorting by website sorts the passwords by website they are made for in alphabetical order

* Sorting by username works in a similar way where it is alphabetical

* At the moment sorting by Date/Time only sorts by most recent by if time allows I would like to make it so it can be swapped to do oldest as well

## Functions Code

### Sort by Website
```python
def sort_by_website(self):
    # Sort passwords by website.
    self.password_list.clear()
    sorted_passwords = sorted(self.passwords, key=lambda x: x['website'])
    self.passwords = sorted_passwords
    self.update_password_list()
```

### Sort by Username
```python
def sort_by_username(self):
    # Sort passwords by username.
    self.password_list.clear()
    sorted_passwords = sorted(self.passwords, key=lambda x: x['username'])
    self.passwords = sorted_passwords
    self.update_password_list()

```

### Sort by Date/Time of Creation
```python
def sort_by_datetime(self):
    # Sort passwords by date/time.
    self.password_list.clear()
    sorted_passwords = sorted(self.passwords, key=lambda x: datetime.datetime.strptime(x['timestamp'], "%Y-%m-%d %H:%M:%S"), reverse=True)
    self.passwords = sorted_passwords
    self.update_password_list()
```
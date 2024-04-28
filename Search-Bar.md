## Description

I updated my password manager widget in order to contain search bar used for sorting. This was done by using a query that was based on what was typed in the search bar in order to filter passwords based on website and username.

## Libraries used

* PyQT5

## Functions needed for the search bar

```python
        # Add search input field
        self.search_entry = QLineEdit()
        self.search_entry.setPlaceholderText("Search Passwords")
        self.search_entry.textChanged.connect(self.search_passwords)
        layout.addWidget(self.search_entry)
```
```python
    def search_passwords(self, query):
        # Filter passwords based on search query
        if query:
            filtered_passwords = [entry for entry in self.passwords if query.lower() in entry['website'].lower() or query.lower() in entry['username'].lower()]
            self.update_password_list(filtered_passwords)  # Update password list with filtered passwords
        else:
            self.update_password_list()  # If search query is empty, show all passwords
```
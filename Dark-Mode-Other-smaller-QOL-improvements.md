## Dark Mode
Dark/High Contrast mode is a QOL feature that gives users the option to improve visibility in a way that puts less strain on someone's eyes especially after long periods of usage. This was done through creating a new style sheet in addition to the default one that involves different background and font options. 

 
## Implementation

### Dark Mode Style Sheet

```python
dark_stylesheet = """
QWidget {
    background-color: #282828;
    color: #f0f0f0;
    font-family: Arial, sans-serif;
}

QLineEdit {
    border: 1px solid #555555;
    border-radius: 5px;
    padding: 5px;
    background-color: #3a3a3a;
    color: #ffffff;
}

QPushButton {
    background-color: #007bff;
    color: #ffffff;
    border: none;
    border-radius: 5px;
    padding: 8px 16px;
}

QPushButton:hover {
    background-color: #0056b3;
}

QLabel {
    font-weight: bold;
    color: #f0f0f0;
}

QListWidget {
    border: 1px solid #555555;
    border-radius: 5px;
    padding: 5px;
    background-color: #3a3a3a;
    color: #ffffff;
}

QListWidget::item {
    padding: 5px;
}

QListWidget::item:selected {
    background-color: #007bff;
    color: #ffffff;
}
"""
```

### Theme Swap
```python
    def create_button(self):
        # Create a button for toggling high contrast/dark mode
        self.toggle_mode_button = QPushButton('Contrast Mode', self)
        self.toggle_mode_button.setCheckable(True)
        self.toggle_mode_button.setChecked(False)  # Default to unchecked
        self.toggle_mode_button.clicked.connect(self.toggle_mode)
        self.toggle_mode_button.setGeometry(10, 10, 120, 30)
        self.toggle_mode_button.setStyleSheet("QPushButton { background-color: #083e78; color: #ffffff; border: 1px solid #007bff; border-radius: 10px; }"
                                              "QPushButton:checked { background-color: #6c757d; border-color: #6c757d; }")

    def toggle_mode(self):
        # Toggle between default and high contrast/dark mode
        if self.toggle_mode_button.isChecked():
            # Apply dark mode stylesheet
            self.setStyleSheet(dark_stylesheet)
        else:
            # Apply default stylesheet
            self.setStyleSheet(default_stylesheet)
```
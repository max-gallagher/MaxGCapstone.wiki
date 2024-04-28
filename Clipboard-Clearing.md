## Description 

Using the QTimer and QApplication I made it so that when a password is copied using my copy_password function a timer would start that when completed would clear the users clipboard. This is currently set to 30 seconds but can easily be changed when needed. There is also a pop up that comes up when the password is cleared in order to inform the user

## Libraries used

* PyQT5
  * Specifically QTimer and QApplication

## Function for clipboard clearing


```python 
        QTimer.singleShot(30000, self.clear_clipboard)

    def clear_clipboard(self):
        clipboard = QApplication.clipboard()
        clipboard.clear()
        QMessageBox.information(self, "Clipboard Cleared", "Clipboard cleared.")
```
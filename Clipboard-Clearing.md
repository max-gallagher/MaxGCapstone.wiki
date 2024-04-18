
```python 
        QTimer.singleShot(30000, self.clear_clipboard)

    def clear_clipboard(self):
        clipboard = QApplication.clipboard()
        clipboard.clear()
        QMessageBox.information(self, "Clipboard Cleared", "Clipboard cleared.")
```
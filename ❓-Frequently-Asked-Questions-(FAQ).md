This FAQ covers common questions and troubleshooting tips for **LiveSync**. If your question isn't answered here, feel free to open an [issue](https://github.com/a-gior/LiveSync/issues).  

---

### 🔹 **How do I configure LiveSync?**  
You can configure LiveSync using the **Configuration Panel** (`Ctrl+Shift+P` → LiveSync: Open Configuration Panel) or by manually editing `.vscode/settings.json`. See the [Configuration](https://github.com/a-gior/LiveSync/wiki/%E2%9A%99%EF%B8%8FConfiguration) for detailed instructions.  

---

### 🔹 **What authentication methods does LiveSync support?**  
LiveSync supports two authentication methods:  
- **auth-password** → Uses a standard username and password.  
- **auth-sshKey** → Uses an SSH key pair for secure authentication.  

See the [SSH Key Authentication Guide](https://github.com/a-gior/LiveSync/wiki/%F0%9F%94%90-Using-SSH-Key-Authentication) for setup instructions.  

---

### 🔹 **How does LiveSync handle file changes?**  
LiveSync lets you define how different file events (save, open, rename, delete, etc.) are handled using **check**, **check&action**, **action**, or **none**.  
For details, see [Event Handling Configuration](https://github.com/a-gior/LiveSync/wiki/%E2%9A%A1Event-Handling-&-Sync-Configuration).  

---

### 🔹 **How do I exclude files/folders from sync?**  
You can define patterns in the **ignoreList** setting.  
Example (`.vscode/settings.json`):  
```json  
"LiveSync.ignoreList": [".git", "node_modules", "*.log"]
```  
Ignored files will not be synced.  

---

### 🔹 **Can I manually trigger uploads or downloads?**  
Yes! You can use:  
- **Right-click in the Explorer → Upload/Download**  
- **LiveSync Tree View → Click upload/download icons**  
- **Run Commands via Command Palette (`Ctrl+Shift+P`)**  

See [Explorer & Tree View Commands](https://github.com/a-gior/LiveSync/wiki/%F0%9F%96%B1%EF%B8%8F-Explorer-Context-Menu-Commands) for more.  

---

### 🔹 **What happens when I save a file?**  
It depends on your **actionOnSave** setting:  
- `"save"` → Uploads the file immediately.  
- `"check&save"` → Checks for remote changes before uploading.  
- `"check"` → Only checks for changes.  
- `"none"` → No action is taken.  

See [Event Handling](https://github.com/a-gior/LiveSync/wiki/%E2%9A%A1Event-Handling-&-Sync-Configuration) for details.  

---

### 🔹 **How can I see the difference between local and remote files?**  
- **LiveSync Tree View** → Click the **Compare with Remote** icon.  
- **Right-click on a file in the Explorer** → Select **Compare with Remote**.  

---

### 🔹 **How do I report a bug or request a feature?**  
Open a new [issue](https://github.com/a-gior/LiveSync/issues) on GitHub and describe your problem or suggestion.  

---

### 🔹 **Why isn’t LiveSync working as expected?**  
Try these troubleshooting steps:  
1. **Check Logs** → Run `LiveSync: Show Logs` in the Command Palette.  
2. **Test Connection** → Run `LiveSync: Test Connection` to verify server access.  
3. **Check Settings** → Ensure `.vscode/settings.json` is correctly configured.  
4. **Restart VS Code** → Sometimes, a restart helps apply changes.   

---

### 💬 **Still need help?**  
Join the discussion on GitHub by opening an [issue](https://github.com/a-gior/LiveSync/issues)! 🚀  

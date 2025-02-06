Before using LiveSync, you need to configure it to connect to your remote server and define sync behavior.

---

## 🛠️ Setup Options

You can configure LiveSync using either:
1. **The Configuration Panel (Recommended)**
2. **Manually Editing the VS Code Settings JSON**

---

## 🖥️ **Option 1: Use the Configuration Panel (Recommended)**  

LiveSync provides an intuitive **Configuration Panel** to set up your connection without manually editing JSON files.

### **Steps to Configure**
1. Open **Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P` on Mac).
2. Search for **LiveSync: Open Configuration Panel** and select it.
3. Fill in your **remote server details** (hostname, port, username, authentication method, etc.).
4. *(Optional)* Click **Test Connection** to verify connectivity.
5. Click **Save** to apply the configuration.

### **Alternative Access**
- You can also open the Configuration Panel by clicking on the **LiveSync icon in the status bar**.

📷 **Example Configuration Panel**
![LiveSync Configuration Panel](https://raw.githubusercontent.com/a-gior/LiveSync/main/docs/screenshots/configuration_panel_remote_server.png)

📷 **Example Status Bar Icon**
![LiveSync Status Bar](https://raw.githubusercontent.com/a-gior/LiveSync/main/docs/screenshots/status_bar_icon.png)


---

## ✍️ **Option 2: Manual Configuration via settings.json**

If you prefer, you can manually define the configuration in `.vscode/settings.json`.

### **Steps to Configure**
1. Open **VS Code Settings** (`Ctrl+,` / `Cmd+,` on Mac).
2. Search for `LiveSync`.
3. Fill in the required fields, or open `.vscode/settings.json` and manually add your configuration.

### **Example Configuration**
```json
{
    "LiveSync.hostname": "your.server.com",
    "LiveSync.port": 22,
    "LiveSync.username": "your-username",
    "LiveSync.authMethod": "auth-password", // or "auth-sshKey"
    "LiveSync.password": "your-password",
    "LiveSync.privateKeyPath": "/path/to/private-key",
    "LiveSync.remotePath": "/var/www/project",
    "LiveSync.actionOnSave": "check&save",
    "LiveSync.ignoreList": [".git", "node_modules"]
}

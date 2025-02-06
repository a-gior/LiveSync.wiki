LiveSync allows you to configure **how file events are handled** between your local and remote environment. Each event can be customized to perform different actions, ensuring **safe synchronization**.

## **Available File Events & Actions**  

Each of the following events can be configured individually in the settings.  
If **check** is enabled for any event, **a confirmation popup** will appear before performing the operation, allowing you to:  
✅ Proceed with the operation  
❌ Cancel the operation  
🔍 Show differences (available for file saving & upload)  

### 📂 **File Created**  
- **check** → Checks if the file already exists remotely before creating.  
- **create** → Creates the file on the remote server.  
- **check&create** → Performs a check before creating.  
- **none** → No action is taken.  

### 📝 **File Saved**  
- **check** → Checks if the file has changed remotely before saving.  
- **save** → Uploads the file after saving.  
- **check&save** → Performs a check before uploading, prompting a confirmation popup with an option to compare differences.  
- **none** → No action is taken.  

### 🗑️ **File Deleted**  
- **check** → Checks if the file exists remotely before deletion.  
- **delete** → Deletes the file remotely.  
- **check&delete** → Performs a check before deleting.  
- **none** → No action is taken.  

### ✏️ **File Renamed/Moved**  
- **check** → Checks if the file exists in the new location remotely before renaming/moving.  
- **move** → Moves/renames the file remotely.  
- **check&move** → Performs a check before moving.  
- **none** → No action is taken.  

### 📥 **File Opened**  
- **check** → Checks if the file has changed remotely before opening.  
- **download** → Downloads the remote file before opening.  
- **check&download** → Performs a check before downloading.  
- **none** → No action is taken.  

### 📤 **File Uploaded**  
- **check** → Checks if the file has changed remotely before uploading.  
- **upload** → Uploads the file immediately.  
- **check&upload** → Performs a check before uploading, prompting a confirmation popup with an option to compare differences.  
- **none** → No action is taken.  

### 📥 **File Downloaded**  
- **check** → Checks if the file has changed locally before downloading.  
- **download** → Downloads the file immediately.  
- **check&download** → Performs a check before downloading.  
- **none** → No action is taken.  

---

## **Configuring Event Handling**  

You can configure these event behaviors in two ways:

### 🔹 **Option 1: Configuration Panel (Recommended)**  
1. Open **LiveSync: Open Configuration Panel** (`Ctrl+Shift+P` → search for **LiveSync**).  
2. Navigate to the **File Event Actions** section.  
3. Set the desired action for each event using the dropdown menus.  
4. Click **Save** to apply the settings.  

📷 **Example: Event Handling Configuration**  
![Event Handling Configuration](https://github.com/a-gior/LiveSync/blob/main/documentation/screenshots/configuration_panel_file_events.png)

### 🔹 **Option 2: Manually Editing Settings**  
Alternatively, you can edit `.vscode/settings.json` and configure the following properties manually:

```json
{
  "LiveSync.actionOnCreate": "check&create",
  "LiveSync.actionOnSave": "check&save",
  "LiveSync.actionOnDelete": "check&delete",
  "LiveSync.actionOnMove": "check&move",
  "LiveSync.actionOnOpen": "check&download",
  "LiveSync.actionOnUpload": "check&upload",
  "LiveSync.actionOnDownload": "check&download"
}

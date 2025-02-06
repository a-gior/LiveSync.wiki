The LiveSync Tree View provides an overview of all differences between your **local workspace** and the **remote server**. It allows you to **sync files, view changes, and refresh differences** directly from VS Code.  

---

## 🖥️ **Enabling the Tree View**  

Once LiveSync is installed and configured, the tree view should appear automatically in the **Explorer Panel** under the **LiveSync** section.  

If it doesn’t appear, enable it manually:  

1. Open the **Command Palette** (`Ctrl+Shift+P` or `Cmd+Shift+P` on Mac).  
2. Search for **View: Open View...** and select it.  
3. Find **LiveSync** under the Explorer section and click to enable it.  

📷 **Example: LiveSync Tree View**  
![LiveSync Tree View](https://github.com/a-gior/LiveSync/blob/main/documentation/screenshots/tree_view_folder_unchanged.png)  

---

## 🔍 **Understanding the Tree View**  

Each file or folder in the tree view is marked with an **icon** indicating its sync status:  

| Icon | Status | Description |
|------|--------|-------------|
| **A** | Added | The file exists only in the local workspace. |
| **M** | Modified | The file exists on both local and remote but has different content. |
| **U** | Unchanged | The file is identical on both local and remote. |
| **R** | Removed | The file exists only on the remote server. |

---

## ⚡ **Tree View Actions**  

Right-clicking on a file or folder provides several options:  

### **File Actions**  
- 📥 **Download** → Fetch the remote file and replace the local one.  **Safety Check**: This action performs the check detailed in the [Event Handling](#)
- 📤 **Upload** → Send the local file to the remote server.  
- 🔍 **Compare with Remote** → Show a side-by-side diff of the local and remote versions.  

### **Folder Actions**  
- 📥 **Download Folder** → Download all remote files inside the selected folder.  
- 📤 **Upload Folder** → Upload all local files in the selected folder.  
- 🔄 **Refresh Differences** → Recalculate sync differences for this folder.  

### **Global Actions**  
- 🔄 **Refresh All** → Refresh all differences in the entire project.  
- 📂 **Toggle Tree/List View** → Switch between hierarchical and flat file structures.  
- 🚫 **Show/Hide Unchanged Files** → Toggle visibility of files that have no differences.  
- 📉 **Collapse All** → Minimize all folders for a cleaner view.  

📷 **Example: Right-click Menu in Tree View**  
![LiveSync Tree View Menu](https://raw.githubusercontent.com/a-gior/LiveSync/main/docs/screenshots/tree_view_context_menu.png)  

---

## 🔄 **Syncing Changes**  

### **Manual Syncing**  
To sync changes, simply use the **upload/download** options from the context menu or click on the icons next to each file.  

### **Automatic Syncing (Optional)**  
LiveSync allows you to configure automatic sync behaviors using the **action settings** (e.g., `actionOnSave`, `actionOnDelete`).  
See **[Configuration Settings](https://github.com/a-gior/LiveSync/wiki/Configuration-Settings)** for more details.  

---

## 🎯 **Next Steps**  
Now that you know how to use the tree view, check out **[Explorer View Commands](https://github.com/a-gior/LiveSync/wiki/Explorer-View-Commands)** for additional ways to sync files directly from VS Code’s file explorer! 🚀  

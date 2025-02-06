LiveSync supports authentication via SSH keys, providing a secure way to connect to your remote server **without using passwords**.  

---

## **How SSH Key Authentication Works**  

Instead of logging in with a password, SSH key authentication uses a **private key** stored on your local machine and a **public key** added to the remote server’s `authorized_keys` file.  

---

## **Steps to Set Up SSH Key Authentication**  

### **1️⃣ Generate an SSH Key (If You Don’t Have One)**  

Run the following command in your terminal or command prompt to generate an SSH key pair:  

```sh  
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"  
``` 

- It will prompt you for a file name to save the key (`id_rsa` by default).  
- Press **Enter** to accept the default location:  
  - **Linux/macOS:** `~/.ssh/id_rsa`  
  - **Windows:** `C:\Users\YourUser\.ssh\id_rsa`  
- If prompted, you can set a **passphrase** for extra security (optional).  

---

### **2️⃣ Add the Public Key to Your Remote Server**  

Once the key is generated, copy the **public key** (`id_rsa.pub`) to the remote server’s `authorized_keys` file:  

#### **Automatic Method** (Linux/macOS):  

Run the following command to automatically add your key to the remote server (replace `your-user` and `your-server.com`):  

```sh  
ssh-copy-id your-user@your-server.com  
``` 

#### **Manual Method** (If `ssh-copy-id` is not available):  

1. Copy your public key manually:  

    ```sh  
    cat ~/.ssh/id_rsa.pub  
    ``` 

2. Connect to your server:  

    ```sh  
    ssh your-user@your-server.com  
    ```  

3. Open the `authorized_keys` file:  

    ```sh  
    mkdir -p ~/.ssh && nano ~/.ssh/authorized_keys  
    ```  

4. Paste the contents of your `id_rsa.pub` file inside and save.

5. Ensure the correct permissions are set:  

    ```sh  
    chmod 600 ~/.ssh/authorized_keys  
    chmod 700 ~/.ssh  
    ``` 

---

### **3️⃣ Configure LiveSync to Use Your Private Key**  

Now, in LiveSync, set the path to your **private key** (`id_rsa`) in your settings.  

#### **Option 1: Use the Configuration Panel**
1. Open the **LiveSync Configuration Panel** (`Ctrl+Shift+P` → LiveSync: Open Configuration Panel).  
2. Set **Authentication Method** to `auth-sshKey`.  
3. Enter the **Private Key Path** (you can use `~` as a shortcut for your user directory).  
4. (Optional) Enter the **Passphrase** if your key is encrypted.  
5. Click **Save**.  

#### **Option 2: Manually Edit `.vscode/settings.json`**  

Alternatively, open `.vscode/settings.json` and add the following:  

```json  
{
  "LiveSync.hostname": "your.remote.server",
  "LiveSync.port": 22,
  "LiveSync.username": "your-username",
  "LiveSync.authMethod": "auth-sshKey",
  "LiveSync.privateKeyPath": "~/.ssh/id_rsa",
  "LiveSync.passphrase": ""
}
``` 

---

## ✅ **Testing the Connection**  

Once configured, test the connection by running:  

```sh  
ssh -i ~/.ssh/id_rsa your-user@your-server.com  
```  

or using **LiveSync: Test Connection** in the Command Palette (`Ctrl+Shift+P`).

---

Now, LiveSync will authenticate with your **SSH private key** instead of requiring a password every time you connect! 🎉

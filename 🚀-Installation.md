# 🏠 Overview
MineSphere Template is static website and does not require a backend or database. This installation page guides you trough steps required to set up the template on your web hosting environment. This installation process assumes a basic web hosting setup with access to file manager or FTP panel. No advanced technical knowledge is required, and each step is explained.

> [!NOTE]
> If you still have questions or encounter any issues during installation, please reach out trough following support channels:
> - **[Support (Forums)](https://www.robiofficial.com/t/support)**

# 🚀 Installation
### Step 1️⃣: Access Your Hosting (FTP) Panel
- **Option A:** Hosting File Manager (most common)
1. Log in to your hosting control panel (cPanel/Plesk)
2. Open File Manager

- **Option B:** FTP Client
>[!TIP]
> I recommend using **[FileZilla](https://filezilla-project.org/)** which is free FTP solution and easy to use.  
> Enter: Host (FTP server), Username, Password, Port (usually 21). Click Connect.

### Step 2️⃣: Open the Correct Website Folder
Navigate to one of these common folders (depends on Hosting service):
- `public_html` (most common)
- `www`
- `htdocs`
> [!WARNING]
> This is the **root folder** of your website.

### Step 3️⃣: Upload
1. Click Upload (File Manager) or Drag and drop `index.html` into the root folder.
> [!TIP]
> If and old `index.html` exists then rename it or replace it if you no longer need it.

### Step 4️⃣: Check Your Website
1. Open browser.
2. Go to your domain.

# 🐞 Common Troubleshooting
1️⃣ **Page not showing?**
- Make sure the file is named exactly: `index.html`
- Confirm it is inside the root folder (not a subfolder).

2️⃣ **Permission issues?**
- File permissions should be `644`.
- Folder permissions should be `755`.


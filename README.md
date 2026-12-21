# 🔐 Secure Drive Vault (`vault.html`)

> **A single-file, 100% offline browser tool that password-protects and encrypts folders directly on your SSD, pen drive, or device—with zero installation and zero internet access.** 🛡️💾

---

## 🖼️ UI / UX Overview

### 💻 Desktop UI (Windows & Linux)
![Secure Drive Vault Desktop UI](./assets/desktop_ui.svg)

### 📱 Mobile UI (Android Phone)
![Secure Drive Vault Mobile UI](./assets/mobile_ui.svg)

---

## 🌟 Highlights

- 📦 **One File Only**: Everything lives inside [`vault.html`](./vault.html) — just copy it onto any pen drive, SSD, or PC.
- 🌐 **100% Offline & Private**: Zero servers, zero CDNs, zero external scripts, zero network calls.
- 🖥️ **Cross-Platform**: Works on **Windows**, **Linux**, and **Android Phones** using your browser's built-in cryptography.
- 📁 **In-Place Encryption**: Creates **no extra folders** (`vault_data/` or `inbox/`). Encrypted files stay organized inside their own subfolders with random names and no extensions.
- 🧠 **In-Memory Viewing**: Photos, videos, PDFs, audio, and text open **in memory only**—nothing unencrypted is written to the drive when viewing.

---

## 🛠️ Languages & Tech Stack

| Layer | Technology / Language | Purpose |
| :--- | :--- | :--- |
| 📄 **Structure** | **HTML5** | Single-file app shell, modals, media viewers, file inputs |
| 🎨 **Styling & UX** | **CSS3 Neumorphism (Soft UI)** (Custom Properties, Grid, Flexbox, `@media`) | Soft dual-shadow extruded & recessed UI in Dark & Light modes, responsive desktop table & mobile cards |
| ⚡ **Logic** | **Vanilla JavaScript (ES6+)** | Async chunking, subfolder tree, state management, DOM rendering |
| 🔒 **Cryptography** | **Web Crypto API** (`AES-256-GCM`, `PBKDF2-SHA256`) | Key derivation (`600,000` rounds), key wrapping, chunk encryption |
| 📂 **Drive Access** | **File System Access API** (`showDirectoryPicker`) | Direct read/write/delete on Windows & Linux (Chrome / Edge) |
| 📱 **Mobile Fallback** | **HTML5 File API** (`<input type="file" multiple>`) | Multi-file & multi-header unlock on Android Phone |
| 🎬 **Video Streaming** | **Blob URLs & MediaSource API (MSE)** | Chunk-by-chunk decryption and playback in memory |

---

## 🧭 How It Works (Visual Flow)

```mermaid
flowchart TD
    A["🚀 Open vault.html in Browser"] --> B{"🖥️ Device Type?"}
    B -- "Windows / Linux (Chrome or Edge)" --> C["📂 Click: Choose Folder (Lock or Open)"]
    B -- "Phone (Android Chrome)" --> D["📱 Tap: Open Locked Folder on Phone"]
    C --> E{"🔍 Is .vault.hdr present?"}
    E -- "No (Plain Folder)" --> F["🔑 Set Folder Password & Save 48-char Recovery Key"]
    F --> G["🔒 Encrypt Files in 4 MB Chunks → Verify → Delete Originals"]
    E -- "Yes (Locked Folder)" --> H["🔓 Enter Password or Recovery Key"]
    D --> H
    H --> I["📁 Browse Subfolders, View in Grid/List, Add Notes, Verify, or Restore"]
```

---

## 📁 Folder Layout on Your Drive

When you lock a folder (for example, `MyPhotos/`), **no extra wrapper folders** are created. Your folder looks like this on the drive:

```text
MyPhotos/
├── .vault.hdr                  🔑 Encrypted master key (locked by Password + Recovery Key)
├── .vault.idx                  📜 Encrypted index (hides real file names, sizes & subfolders)
├── a3f9c012e4b8...             🔒 Encrypted file (random 32-char hex name, no extension)
└── Vacation/
    └── 7d41be90c2a1...         🔒 Encrypted subfolder file (random name, no extension)
```

- **Subfolder names** inside `.vault.idx` are encrypted, and every file is split into **4 MB `AES-256-GCM` chunks** with its own random **12-byte IV** and `fileId:chunkIndex` authentication tag.

---

## ✨ Complete Feature List

| Feature | Emoji | Description |
| :--- | :---: | :--- |
| **AES-256-GCM + 600k PBKDF2** | 🔐 | Random 256-bit master key per folder wrapped twice (by Password and by Recovery Key). |
| **Safe Locking Order** | ✅ | Writes encrypted chunks → decrypts & verifies every chunk + byte size → updates `.vault.idx` → deletes plain original. |
| **Live Progress & Remaining Count** | 📊 | Shows real-time overall percentage (`0%–100%`) and `X/Y done • Z remaining` badge during encryption and decryption. |
| **Auto-Detect Plain Files** | 🕵️ | If anyone pastes unencrypted files into a locked folder later, unlocking it automatically detects them and asks to encrypt. |
| **Subfolder Navigation** | 📁 | Interactive subfolder cards, `+ Subfolder` creation, `Move` between subfolders, and breadcrumb bar (`⬅ Back` / `Root / Subfolder`). |
| **Favorites, Filters & Sort** | ⭐ | Star (`★`) important files, filter by **Images / Videos / PDFs / Notes / Favorites**, and sort by **Name / Size / Date**. |
| **Drag-and-Drop Encryption** | 🖱️ | Drag files directly onto the unlocked folder window to encrypt them into the current subfolder. |
| **Vault Trash / Recycle Bin** | 🗑️ | Move deleted files to a hidden Trash inside `.vault.idx` with **Restore** or **Delete Forever** (password-protected). |
| **One-Click Encrypted Backup** | 📦 | Export the entire encrypted folder into a single `.vaultbak` file (and open `.vaultbak` directly in Phone/Compatibility Mode). |
| **Clipboard Auto-Clear (30s)** | 📋 | Automatically clears the clipboard 30 seconds after copying your Recovery Key. |
| **Light / Dark Theme Toggle** | ☀️ | Switch between Dark Mode and Light Mode from the header. |
| **List & Photo Grid View** | 🖼️ | Switch between Table/Mobile-Card View and a **Grid View** with in-memory image thumbnails. |
| **Forward & Backward Viewer** | ◀️▶️ | View Images, Videos, Audio, PDFs, and Text in memory and step between files with **◀ Prev** / **Next ▶** (or Arrow keys). |
| **Create Secure Notes** | 📝 | Write `.txt` / `.md` notes directly inside the vault and encrypt them straight into the current subfolder. |
| **Editable Text & Instant Rename** | ✏️ | Edit text files and re-encrypt on save, or rename files instantly inside `.vault.idx`. |
| **No-Extension File Support** | 🧩 | Files with removed extensions prompt for a manual extension (e.g. `.jpg`, `.mp4`) every time—never remembered or guessed. |
| **Auto-Lock Idle Timer** | ⏱️ | Automatically locks the folder and wipes keys/decrypted URLs from memory after inactivity (`5m`, `10m`, `15m`, or `Off`). |
| **Instant Change Password** | 🔑 | Change the folder password without re-encrypting files, while keeping your existing Recovery Key valid. |
| **Recovery Key (8 × 6)** | 🆘 | 48-character recovery key shown once at lock time (confirm last 6 chars). Unlocks the folder and sets a new password. |
| **Verify Folder Integrity** | 🛡️ | One-click health check that verifies every encrypted file's `AES-256-GCM` chunk tags. |
| **Password-Protected Delete** | 🗑️ | Deleting any file requires entering the folder password or recovery key first. |
| **Decrypt & Restore Folder** | ♻️ | Restores all files to their original names and subfolders and cleans up `.vault.hdr`, `.vault.idx`, and encrypted chunks. |

---

## 🚀 Step-by-Step Usage Guide

### 💻 Windows & Linux (Chrome or Edge)
1. Copy [`vault.html`](./vault.html) onto your PC, SSD, or pen drive.
2. Open [`vault.html`](./vault.html) in **Google Chrome** or **Microsoft Edge**.
3. Click **Choose Folder (Lock or Open)** and pick any folder:
   - **To Lock a Plain Folder**: Enter a strong passphrase → watch the live encryption progress → **write down your 48-character Recovery Key on paper** and type the last 6 characters to confirm.
   - **To Open a Locked Folder**: Enter your folder password (or click **Forgot password? Use recovery key**) → browse subfolders, switch to Grid View, create notes, verify integrity, or click **Decrypt & Restore**.

### 📱 Phone (Android Chrome + OTG Pen Drive)
1. Connect your pen drive via OTG (or use phone storage) and open [`vault.html`](./vault.html) in **Chrome**.
2. Tap **Open Locked Folder on Phone**.
3. Open your locked folder and tap **⋮ → Select all** (this selects `.vault.hdr`, `.vault.idx`, and the encrypted files in one tap).
4. Tap **Unlock Folder**, enter your folder password, and view photos, videos, PDFs, or text files in memory.
   - *Tip*: Even if you select files from both a parent folder and a subfolder with different passwords, `vault.html` automatically matches the password to the right folder!
   - *Note*: Android browsers do not allow web pages to delete files on storage, so **+ Lock Files on Phone** downloads the encrypted files for you to move manually.

---

## 🛡️ Security Rules & Best Practices

- 🔑 **Use a Strong Passphrase**: 4 to 5 random words (e.g. `correct horse battery staple river`) is strongly recommended.
- 📝 **Save Your Recovery Key Offline**: Write it on paper and keep it **away from the drive**. Losing both the password and the recovery key means permanent data loss—there is no backdoor.
- 💾 **Keep an Encrypted Backup**: A physical SSD or pen drive can fail or be deleted by the OS; keep a second copy of your encrypted folder on another drive or cloud storage.
- 🔒 **Lock When Done**: Click **Lock Folder** (or rely on **Auto-Lock**) to wipe keys and decrypted data from memory.

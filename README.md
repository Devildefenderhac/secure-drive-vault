# Secure Drive Vault (`vault.html`)

A **single-file, 100% offline** browser tool for locking and encrypting folders directly on your SSD, pen drive, or local storage—with **zero installation** and **zero network requests**.

## Key Features
- **Single-File Offline Tool**: Everything lives in `vault.html` (pure HTML, CSS, and JavaScript). No server, no backend, no external scripts or CDNs.
- **Strong Encryption (Web Crypto API)**:
  - **Cipher**: `AES-256-GCM` with a random 256-bit master key per folder and unique 12-byte IVs per chunk.
  - **Key Derivation**: `PBKDF2` with `SHA-256` and `600,000` iterations + random 16-byte salts.
  - **Chunked Streaming**: Large files (such as videos) are split into `4 MB` chunks, each authenticated with `fileId:chunkIndex` AAD.
- **In-Place Folder Lock**:
  - No extra `vault_data/` or `inbox/` folders are created.
  - Encrypted files are stored inside their own subfolders with random hex names and no extensions; `.vault.hdr` and `.vault.idx` live in the locked folder.
  - **Safe Locking Order**: Writes encrypted chunks → decrypts & verifies every chunk and total byte size → updates `.vault.idx` → deletes the plain original.
- **Auto-Detect Plain Files**:
  - Any plain file pasted into a locked folder later is automatically detected when you unlock the folder, with a prompt to encrypt it.
- **In-Memory Viewing & Editing**:
  - Photos, PDFs, audio, videos, and text files open **in memory only** (nothing plain is written to the drive) with **◀ Prev / Next ▶** navigation.
  - Text files can be edited and re-encrypted on save.
  - Files without an extension prompt for a manual extension every time they are opened (never stored or guessed).
- **Subfolder Navigation**:
  - Browse subfolders with breadcrumbs while keeping subfolder names encrypted inside `.vault.idx`.
- **Recovery Key**:
  - Generates a 48-character (8 groups of 6) recovery key shown once at lock time (with last-group confirmation).
  - Supports **Forgot password? Use recovery key** to unlock and set a new password without re-encrypting files.
- **Protected Deletion**:
  - Deleting any file requires verifying the folder password or recovery key.

---

## How to Use

### Windows & Linux (Chrome / Edge)
1. Copy `vault.html` onto your pen drive, SSD, or PC.
2. Open `vault.html` in **Chrome** or **Edge**.
3. Click **Choose Folder (Lock or Open)**:
   - **Plain folder**: Set a password, save your Recovery Key on paper, and your files are encrypted in place.
   - **Locked folder**: Enter the password (or Recovery Key) to browse subfolders, view files in memory, add files, or click **Decrypt & Restore Folder**.

### Phone (Android Chrome)
1. Connect your pen drive via OTG (or use local storage) and open `vault.html` in **Chrome**.
2. Tap **Open Locked Folder on Phone**.
3. Open your locked folder and tap **⋮ → Select all** (selects `.vault.hdr`, `.vault.idx`, and encrypted files).
4. Enter the folder password to view files in memory or download decrypted copies.
   - *(Note: Android browsers block folder deletion/write-back APIs, so locking on Phone downloads encrypted files that you move manually.)*

---

## Security Notes
- Use a strong passphrase (4–5 random words recommended).
- Store your **Recovery Key** on paper away from the drive. If you lose both the password and the recovery key, data cannot be recovered.
- Keep a second encrypted backup of important files in case the physical drive fails.

# DJ-MARK-Song-Scrapper
A lightweight Windows desktop tool that speeds up DJ preparation by building organized track crates from SoundCloud searches. It lets users search, select correct versions (remix, extended, club edits), and capture links into structured playlists for fast DJ set building and crate management workflow.

# 🎧 DJ MARK Song Scraper v1.3

A lightweight Windows desktop tool that helps DJs quickly build organized track crates by collecting SoundCloud links during music digging sessions.

---

## 🚀 Features

* Crate-based track organization (Commercial, Techno, etc.)
* Fast SoundCloud search integration SoundCloud
* Clipboard-based link capture
* Automatic tab closing for faster workflow
* Structured export of DJ crates
* Simple and fast GUI interface
* Stop button for full control during operation

---

## 📦 Installation

1. Download the installer:

   ```
   DJ_MARK_Installer.exe
   ```

2. Run the installer

3. Follow setup instructions

4. Launch from:

   * Desktop shortcut OR
   * Start Menu → DJ MARK Song Scraper

---

## 🎧 How to Use

### 1. Prepare your crate file

Create a `.txt` file using this format:

```txt
[Commercial]
Artist - Song - Remix
Artist - Song - Extended Mix

[Techno]
Artist - Track Name
```

---

### 2. Load file into the app

* Click **“Load Crate File”**
* Select your `.txt` file

---

### 3. Start scraping workflow

* Click **“Start Crates”**
* The app opens SoundCloud search automatically
* For each track:

  * Find correct version (remix, edit, etc.)
  * Copy SoundCloud link (Ctrl + C)
  * Press **C** to capture

---

### 4. Stop anytime

* Click **STOP button** to safely stop the process

---

## 📁 Output

After completion, the app generates:

```
dj_crate_output.txt
```

Format:

```txt
[Commercial]
https://soundcloud.com/...

[Techno]
https://soundcloud.com/...
```

---

## ⚠️ Requirements

* Windows OS
* Internet connection required
* SoundCloud access
* Clipboard permission enabled

---

## 🧠 Purpose

This tool is designed to speed up DJ preparation by simplifying:

* track searching
* version selection
* crate organization
* set preparation workflow

Instead of manually saving links, everything is captured and structured automatically.

---

## 🛠 Tech Stack

* Python
* Tkinter (GUI)
* Pyperclip (clipboard handling)
* Keyboard automation
* Web browser integration

---

## 📌 Disclaimer

This tool does not download music.
It only organizes user-collected links for DJ preparation.

# 🧩 Seyori's Gitcloner Bot

A Telegram bot that helps you **download GitHub repositories, folders, files, and release assets** directly inside Telegram.  
No more manual cloning or zip downloads — just send a command, and the bot does all the heavy lifting for you.

👉 Try it now: [Seyori's Gitcloner](https://t.me/seyorisgitclonebot)

---

## ✨ Features

- 📂 **Clone entire repositories** (with full source code).
- 📁 **Download specific folders or files** from GitHub.
- 📊 **Fetch GitHub repository statistics** (stars, forks, watchers, size, license, etc.).
- 📦 **Download release assets** by selecting from available files.
- 📤 **Automatic compression & file splitting** for large repos (so you never lose data).
- ⚡ **Fast downloads** using GitHub’s CDN and Telegram’s file infrastructure.

---

## 🚀 Commands

All commands are sent in **Telegram chat** with the bot.

### `/start`
Shows welcome message with available commands and bot info.

---

### `/clone <github-url>`
Clone a full repository, a folder inside a repo, or a single file.

**Examples:**
- `/clone https://github.com/oluwaseyori/gitcloner`
- `/clone https://github.com/oluwaseyori/gitcloner/tree/main/path/to/folder`
- `/clone https://github.com/oluwaseyori/gitcloner/blob/main/path/to/file.py`

---

### `/stats <github-url>`
Get quick stats about a repository.

**Example:**
```
/stats https://github.com/oluwaseyori/gitcloner
```

**Output:**
- Stars ⭐
- Forks 🍴
- Watchers 👀
- License 📜
- Repo Size 💾
- Last Updated ⏰
- Default Branch 🌿
- GitHub link 🔗

---

### `/release <release-url>`
Download assets from a specific GitHub release.  

The bot will display a list of files with sizes, and you can tap to download the one you need.

**Example:**
```
/release https://github.com/username/repository/releases/tag/v1.0.0
```

---

## 📦 Large File Handling

- Files **≤ 45MB** → Sent directly in chat.  
- Files **≤ 2GB** → Uploaded via a staging channel, then forwarded to you.  
- Files **> 2GB** → Automatically split into parts (e.g., `.part001`, `.part002`, etc.) with recombination instructions:
  ```bash
  cat repo.zip.part* > repo.zip
  unzip repo.zip
  ```

---

## 🛠 How It Works

1. Send the bot a GitHub link with the correct command.
2. The bot clones/downloads the repo or file in a temp workspace.
3. It compresses the data and optimizes it for Telegram upload.
4. The file is sent back to you inside Telegram.

---

## 📷 Example Workflow

- You:  
  `/clone https://github.com/oluwaseyori/gitcloner`

- Bot:  
  `Cloning gitcloner...`  
  `Compressing...`  
  `Uploading...`  

- Result:  
  You receive `gitcloner.zip` directly in your chat.

---

## 🔒 Notes

- This bot currently works best with public repos.
- Be mindful of Telegram’s **2GB per file upload limit**.
- GitHub repositories with very large histories are cloned shallowly (`--depth=1`) for speed.

---

## 👤 Author

- Created by [Seyori](https://t.me/s3yori)  
- Bot link: [Seyori's Gitcloner](https://t.me/seyorisgitclonebot)

---

## ❤️ Support

If you enjoy using this bot, consider:
- Sharing it with friends.  
- Following the author for updates.

---

# 🤖 GitHub Downloader Bot

A powerful Telegram bot that simplifies downloading from GitHub. Just send any GitHub URL and get your files instantly!

## ✨ Features

- **📁 Clone Repositories** - Download entire GitHub repositories as ZIP files
- **📂 Download Folders** - Get specific folders from any repository
- **📄 Single Files** - Download individual files directly
- **📦 Release Assets** - Browse and download release assets with an interactive menu
- **⚡ Direct Downloads** - Direct asset URLs work immediately
- **📊 Repository Stats** - Get quick statistics for any repository
- **🔄 Auto File Splitting** - Handles files up to 2GB (splits larger files)
- **🎯 Smart Filename Handling** - Preserves original names while ensuring compatibility

## 🚀 How to Use

Simply send any GitHub URL to the bot and it will handle everything automatically!

### Examples:

| URL Type | Example | What happens |
|----------|---------|--------------|
| **Repository** | `https://github.com/user/repo` | Downloads entire repo as ZIP |
| **Folder** | `https://github.com/user/repo/tree/main/folder` | Downloads specific folder |
| **File** | `https://github.com/user/repo/blob/main/file.py` | Downloads single file |
| **Release Tag** | `https://github.com/user/repo/releases/tag/v1.0` | Shows menu to select assets |
| **Direct Asset** | `https://github.com/user/repo/releases/download/v1.0/app.apk` | Downloads immediately |

### Commands

- `/start` - Welcome message and usage guide
- `/stats <github_url>` - Get repository statistics (stars, forks, size, etc.)

## 📱 Examples

**Clone a repository:**
```
Send: https://github.com/octocat/Hello-World
Get: Hello-World.zip with the entire repository
```

**Download a specific folder:**
```
Send: https://github.com/octocat/Hello-World/tree/main/src
Get: Hello-World_src.zip containing only the src folder
```

**Browse release assets:**
```
Send: https://github.com/octocat/Hello-World/releases/tag/v1.0
Get: Interactive buttons to choose which asset to download
```

**Direct file download:**
```
Send: https://github.com/octocat/Hello-World/releases/download/v1.0/app.apk
Get: app.apk file immediately
```

## ⚙️ File Size Handling

- **< 50MB** - Sent directly to you
- **50MB - 2GB** - Uploaded via channel and forwarded (faster, more reliable)
- **> 2GB** - Automatically split into parts with merge instructions

## 🛡️ Limitations

- Maximum file size: 2GB (splits larger files)
- Release assets limited to first 15 items per release
- GitHub API rate limits apply (but bot handles them gracefully)

## 👨‍💻 About

- Access bot via [Telegram](https://t.me/seyorisgitclonebot)
- Created by [Seyori](https://t.me/s3yori) on Telegram

---

**Ready to use? Just send any GitHub URL to get started!**

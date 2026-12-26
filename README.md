# SD Maid Pro
![sd maid pro preview](sdmaid.jpg)

<p align="center">
  <strong>Deep System Cleaner + Storage Analyzer – Termux No Root</strong><br>
  <em>"Clean deep. Analyze deeper. Reclaim your storage." – Mr.X</em>
</p>

## Introduction
SD Maid is a powerful system cleaning and storage analysis tool built for **Termux (Android)** without root access. It offers **20 specialized cleaning and analysis tools** that help you remove junk files, duplicate files, empty folders, zero-byte files, backup files, archives, thumbnails, APKs, temporary files, cache directories, and more. Every scan features live progress feedback so you always know the tool is working. SD Maid Pro is designed to be fast, safe, and easy to use—perfect for freeing up space and keeping your device tidy.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ termux-setup-storage
$ git clone https://github.com/Whomrx666/Sdmaid.git
$ cd Sdmaid
$ python3 install.py
```

## Run manually
```bash
$ python3 sdmaid.py
```

## Features
- **20 Cleaning & Analysis Tools** – Each tool is independent and easy to run.
- **Deep Corpse Cleaner** – Remove junk files, cache directories, thumbnails, logs, temporary files, and more.
- **Duplicate Finder (MD5)** – Find duplicate files with identical content using MD5 hash and delete extras.
- **Duplicate by Name Finder** – Locate files with the same name (case-insensitive) across storage.
- **Empty Folder Cleaner** – Detect and delete empty folders recursively.
- **Zero-Byte File Cleaner** – Remove files with zero size.
- **Backup Files Cleaner** – Delete .bak, .old, .backup, .sav, .orig files.
- **Archive Cleaner** – Delete .zip, .rar, .7z, .tar, .gz, .bz2, .xz archives.
- **DCIM Deep Thumbnail Cleaner** – Clear .thumbnails folders and .thumbdata files in DCIM.
- **.nomedia Remover** – Delete all .nomedia files to make media visible again.
- **Custom Extension Remover** – Delete files with a user-specified extension.
- **Old Files Remover** – Remove files older than a specified number of days.
- **Large Files Finder & Cleaner** – Find and delete files above a size threshold.
- **System Log Cleaner** – Delete .log, .logcat files.
- **Temporary Files Cleaner** – Delete .tmp, .temp, .cache files.
- **Cache Folder Deep Cleaner** – Delete contents of cache/tmp folders.
- **Thumbnail Cleaner (All)** – Remove all .thumbnails directories and .thumbdata files.
- **APK Cleaner** – Find and delete .apk files.
- **Database & SQLite Cleaner** – Delete .db, .sqlite, .db-journal, .db-wal, .db-shm files.
- **Download Fragment Cleaner** – Delete incomplete download parts (.part, .crdownload, etc.).
- **Storage Detail Analyzer** – Show total/used/free space, usage bar, and top 10 largest folders.
- **Live Progress Feedback** – Every scan displays real-time progress so you never wonder if it's stuck.
- **Cyberpunk UI** – Neon colors, loading screen, and clean menu.
- **No Root Required** – Works entirely on /sdcard with standard Python.

## Menu Options
The main menu lists all 20 tools, each with a number. Select a number to run that tool.

| #  | Tool | Description |
|----|------|-------------|
| 1  | Deep Corpse Cleaner | Junk files, cache, thumbnails, logs, temp files |
| 2  | Duplicate Finder (MD5) | Find and delete duplicate files by content hash |
| 3  | Duplicate by Name | Find files with identical names |
| 4  | Empty Folder Cleaner | Delete empty folders |
| 5  | Zero-Byte File Cleaner | Delete 0-byte files |
| 6  | Backup Files Cleaner | Delete .bak, .old, .backup, etc. |
| 7  | Archive Cleaner | Delete compressed archives |
| 8  | DCIM Deep Thumbnail Cleaner | Clean thumbnails in DCIM |
| 9  | .nomedia Remover | Remove .nomedia files |
| 10 | Custom Extension Remover | Delete files with any extension |
| 11 | Old Files Remover | Delete files older than X days |
| 12 | Large Files Finder & Cleaner | Delete files larger than X MB |
| 13 | System Log Cleaner | Delete log files |
| 14 | Temporary Files Cleaner | Delete temporary files |
| 15 | Cache Folder Deep Cleaner | Clean cache/tmp directories |
| 16 | Thumbnail Cleaner (All) | Delete all thumbnails |
| 17 | APK Cleaner | Delete APK files |
| 18 | Database & SQLite Cleaner | Delete database files |
| 19 | Download Fragment Cleaner | Delete incomplete download parts |
| 20 | Storage Detail Analyzer | Show storage usage and largest folders |
| 0  | Exit | Quit the program |

## Instructions
1. **Grant storage access** – Run `termux-setup-storage` if you haven't already, then allow the permission.
2. **Install** the tool using the commands above.
3. **Run** `python3 sdmaid.py` to start.
4. **Select a tool** – Enter the number of the tool you want to use (1–20) and press Enter.
5. **Follow prompts** – Each tool may ask for confirmation before deleting, or for parameters like age, size, extension.
6. **View results** – After scanning, the tool shows what it found and allows you to delete or cancel.
7. **Exit** – Use option `0` or press Ctrl+C to quit safely.

## Observation
This tool is intended for **personal device maintenance and educational purposes only**. It deletes files from your device storage—always double-check what is being removed. The author is not responsible for any data loss or damage caused by misuse. Use at your own risk, and make sure you have backups of important files before cleaning.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-SDMAID-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>
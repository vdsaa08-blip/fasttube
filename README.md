# ⚡ FastTube

A simple, fast desktop app to download YouTube videos and audio in various qualities — built with Python & Tkinter.

---

## 📁 Folder Structure

```
fasttube/
├── fasttube.py              ← Main app (run this)
├── requirements.txt         ← Python dependencies
├── README.md
├── assets/
│   ├── icon.ico             ← App icon (Windows)
│   ├── icon.png             ← App icon (macOS/Linux)
│   └── logo.png             ← Optional logo
├── scripts/
│   ├── build_windows.bat    ← Build .exe on Windows
│   └── build_unix.sh        ← Build binary on macOS/Linux
├── downloads/               ← Default download folder
├── dist/                    ← Auto-created by PyInstaller
└── build/                   ← Auto-created by PyInstaller
```

---

## ✅ Requirements

| Tool | Version |
|------|---------|
| Python | 3.10+ |
| yt-dlp | latest |
| FFmpeg | any recent |
| PyInstaller | 6.0+ (optional, for .exe) |

---

## 🚀 Installation

### 1. Install Python
Download from [python.org](https://python.org). On Windows, check **"Add Python to PATH"**.

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Install FFmpeg
- **Windows**: Download from [ffmpeg.org](https://ffmpeg.org/download.html), extract, add `bin/` to PATH.
- **macOS**: `brew install ffmpeg`
- **Linux**: `sudo apt install ffmpeg`

Verify: `ffmpeg -version`

---

## ▶️ Run the App

```bash
python fasttube.py
```

---

## 🖥️ How to Use

1. Paste a YouTube URL into the input field.
2. Select **Video** or **Audio**.
3. Click **Fetch Options** — available qualities will appear.
4. Choose a quality from the dropdown.
5. (Optional) Click **Browse** to change the save folder.
6. Click **Download** — progress bar shows status.
7. File is saved in the `downloads/` folder (or your chosen folder).

---

## 📦 Build Executable

### Windows
```bat
scripts\build_windows.bat
```
Output: `dist\FastTube.exe`

### macOS / Linux
```bash
chmod +x scripts/build_unix.sh
./scripts/build_unix.sh
```
Output: `dist/FastTube`

> **Note:** FFmpeg must be installed on the target machine. Rebuild after updating `yt-dlp`.

---

## 🎵 Audio Quality Options

| Label | Format | Bitrate |
|-------|--------|---------|
| Fast M4A | M4A (native) | ~70K |
| Classic MP3 | MP3 | 128K |
| MP3 | MP3 | 160K |
| MP3 Best | MP3 | 320K |

## 🎬 Video Quality Options

`144p` · `240p` · `360p` · `480p` · `720p` · `1080p` · `1440p` · `2160p`

---

## ⚠️ Disclaimer

> Downloading content from YouTube may violate its Terms of Service, especially for copyrighted material.  
> This app is **for educational and personal use only**.  
> Always respect copyright laws. The developers are not responsible for any misuse.

---

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| Options not loading | Check URL or internet connection |
| Audio not converting | Ensure FFmpeg is in PATH |
| .exe not working | Make sure FFmpeg is installed on that machine |
| yt-dlp broken | Run `pip install -U yt-dlp` and rebuild |

---

## 📄 License

MIT License — free to use, modify, and distribute.
# Windows Setup Guide – Python & Media Tooling (All Steps in One Flow)


This guide sets up a Windows environment for Python development and general media tooling.

⚠️ Important  
This guide does NOT include DRM bypass, token extraction, decryption of protected content, or platform-specific circumvention.  
Use all tools only for content you own or are legally authorized to access.

---

## Complete Setup (Start to Finish)

### 1. Install Python

- Open: https://www.python.org/downloads/
- Click **Download Python 3.x**
- Run installer
- **Must check**: `Add python.exe to PATH`
- Click **Install Now**
- Finish and close installer

Verify:
```bat
python --version
pip --version

## STEP 2 to STEP 5 — Complete Windows Tool Setup (Clear & Beginner-Friendly)

This section explains **FFmpeg, yt-dlp, aria2, and Bento4 installation** in a **simple, linear way** so anyone reading the README can follow without confusion.  
Copy this section **as-is** into `README.md`.

---

## STEP 2: Install FFmpeg (Mandatory)

FFmpeg is used for handling audio/video files.

### Download
1. Open this link in your browser:  
   https://www.gyan.dev/ffmpeg/builds/
2. Scroll down and download:  
   **ffmpeg-release-essentials.zip**

### Extract
3. Right-click the downloaded ZIP file → **Extract All**
4. Extract it directly to `C:\`
5. Rename the extracted folder to: C:\ffmpeg


### Final Required Path
FFmpeg executable must be located at:C:\ffmpeg\bin\ffmpeg.exe



### Add FFmpeg to System PATH
1. Press **Windows key**
2. Search **Environment Variables**
3. Open **Edit the system environment variables**
4. Click **Environment Variables**
5. Under **System variables**, select `Path` → **Edit**
6. Click **New**
7. Paste: C:\ffmpeg\bin

8. Click **OK** → **OK** → **OK**

### Verify
Open a **new Command Prompt**:
```bat
ffmpeg -version

If version info appears, FFmpeg is installed correctly.

STEP 3: Install yt-dlp (Optional)

yt-dlp is a command-line media downloader.
Use only for public or authorized sources.

Install
pip install -U yt-dlp

Verify
yt-dlp --version


STEP 4: Install aria2 (Optional)

aria2 is a fast command-line download accelerator.

Download

Open:
https://github.com/aria2/aria2/releases

Download the Windows 64-bit ZIP file

Extract

Extract the ZIP to C:\

Rename the folder to:

C:\aria2

Add aria2 to PATH

Add this path using the same PATH method as FFmpeg:

C:\aria2

Verify

Open a new Command Prompt:

aria2c --version

STEP 5: Install Bento4 SDK (Media Inspection Tools)

Bento4 provides MP4 inspection and packaging utilities.
Use only for lawful testing or analysis of media files.

Download

Open:
https://www.bento4.com/downloads/

Download the Windows SDK ZIP
(Bento4-SDK-xxx-x86_64-microsoft-win32.zip)

Extract

Extract the ZIP to C:\

Rename the folder to:

C:\Bento4

Required Folder Structure

Make sure this path exists:

C:\Bento4\bin

Add Bento4 to PATH

Add this path to System PATH:

C:\Bento4\bin

Verify

Open a new Command Prompt:

mp4info --help


If help text appears, Bento4 is installed correctly.

Notes

Always open a new CMD window after changing PATH

Folder names and paths must match exactly

Incorrect paths are the most common cause of errors




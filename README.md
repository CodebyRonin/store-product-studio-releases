# Store Product Studio — downloads

Store Product Studio is a Windows program for small shops. It makes consistent product
images in every color you sell, with your own stores, products, colors and export
settings.

This repository contains **downloads, release notes and issue reports only**. The
program's source code is not published here.

## Download

Open **[Releases](../../releases/latest)** and download one of these:

- `Store_Product_Studio_Setup_v<version>_x64.exe`: the installer (recommended). It
  checks for updates automatically.
- `Store_Product_Studio_Portable_v<version>_x64.zip`: the portable copy. Extract it to a
  folder; it keeps its data beside the program and does not update itself.

`SHA256SUMS.txt` lists the checksum of every file. To verify a download in PowerShell:

```powershell
Get-FileHash .\Store_Product_Studio_Setup_v<version>_x64.exe -Algorithm SHA256
```

The program is not yet signed with a Windows publisher certificate. Windows may say
*Windows protected your PC*; choose **More info → Run anyway** only for files downloaded
from this page.

## Updates

Installed copies check for updates when they start and once a day while open, without
delaying the start. When an update exists, they show the version and its notes; nothing
is installed until you approve it. Every update is cryptographically signed, and a
modified download is rejected. Your stores, products, images, colors, settings, history
and saved connections are kept. If an update needs to convert your library, the program
first makes a verified copy of it. Help → Check for Updates checks at any time; checks
can be turned off in Settings.

## Help and problems

Use **Help → Report an Issue** in the program, or open an
[issue](../../issues/new/choose). Never post passwords, access tokens or private customer
data in an issue.

This is a pre-launch testing version (0.x).

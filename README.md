# Tandrive downloads

Tandrive shares drives and folders between your Windows PCs. Pick a drive or a folder on one PC, and add it on the other: it becomes a drive letter there, in every program. It uses the file sharing that Windows already has and does all the settings for you. It is free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/tandrive-releases/releases/latest) and install `Tandrive-<version>-Setup.exe` on each PC.

**What it needs**

- Windows 10 or 11, 64-bit, with Microsoft Edge WebView2, which Windows 11 and most Windows 10 PCs already have. Setup tells you when it is missing.
- Both PCs on the same home network, or a network cable between the two. They do not need the internet.

**First time**

1. Open Tandrive on both PCs and click "Get this PC ready". Windows asks for permission.
2. On one PC, click Share next to a drive, or "Share a folder".
3. On the other PC it shows up by itself, or click Scan. Click Add.
4. The first time, check that both PCs show the same number and say yes on both.

It works the other way round too.

**Good to know**

- Added drives come back after a restart, and work without Tandrive being open. The other PC has to be on and awake.
- It works on networks that Windows calls public and on private ones, and never changes which kind yours is. Only PCs on the same local network can reach the shares, and only PCs you connected yourself can open them.
- You choose for each share whether the other PC may change files or only open them.
- Restart each PC once after setting up, so that programs that run as administrator see the drives too.
- Removing Tandrive takes back everything it set up. Your files stay where they are.
- Two PCs that are exact copies (clones) of each other cannot share: recent versions of Windows refuse that.
- It looks for a new version when it opens (you can turn that off) and updates when you say so. Every update is checked against its SHA-256 file.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time.

The open-source parts it uses are listed in `LICENSES.txt`, which comes with it.

More free apps: https://games.kb3dprints.com/#apps

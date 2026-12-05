# MacSweeper

A safety-first cleaner for Mac: junk cleanup, disk space map, app uninstaller, startup items and malware checks.
Works on macOS 13 (Ventura) and newer, on Apple silicon and Intel Macs.

## Install

1. Open the [latest release](https://github.com/Ruhmaji/macsweeper/releases/latest) and download **MacSweeper-x.y.zip**.
2. Double-click the zip, then drag **MacSweeper** into your **Applications** folder.
3. Open MacSweeper. The first time, macOS will say it can't check the app. Click **Done**, then open
   **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to MacSweeper.
   You only do this once.
4. When MacSweeper asks, turn it on under **Full Disk Access** so it can check everything.

## Updates

MacSweeper checks for updates by itself. When one is ready, a green **Update** button appears in the sidebar.
Click it and MacSweeper updates and reopens. Updates are signed, and anything not signed by MacSweeper's
release key is refused.

## Safety

- Anything it removes goes to the **Trash** first, so you can put it back.
- Files of apps that are open, or that were used in the last 30 minutes, are left alone.
- It never touches documents, iCloud/Dropbox/OneDrive files, passwords, keychains, AI assistant data, or system files.
- Everything it does is listed in **History**.

## Privacy

MacSweeper doesn't collect or send any of your data. The only thing it contacts is this GitHub page,
to check for updates.

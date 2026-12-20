# Muri

Tiny pixel buddies who live on your desktop and help you get things done. Tell your buddy what you need to do: they remind you gently, keep you company while you focus, and cheer when you finish. Made for minds that wander.

![Ruffy, Sky and Bunbun sitting on windows on a computer screen](muri-desktop.png)

This is a test version. Thanks for trying it!

## Download

Go to **[Releases](../../releases/latest)** and pick your file.

### Windows

- **Muri-Setup-Windows.exe** is the one for almost everyone.
- **Muri-Setup-Windows-ARM.exe** is for laptops with a Snapdragon chip.
- **Muri-Setup-Windows-32-bit.exe** is only for very old 32-bit PCs.

Not sure? Open **Settings → System → About** and look at **System type**.

Double-click the file. Windows will show a blue box that says "Windows protected your PC", because Muri isn't signed yet. Click **More info**, then **Run anyway**. Muri installs, adds Start menu and desktop shortcuts, and opens.

### Mac

- **Muri-Mac-Apple-chip.zip** is for Macs from late 2020 on (M1, M2, M3, M4).
- **Muri-Mac-Intel.zip** is for older Macs.

Unzip it, drag **Muri** into **Applications**, then open **Terminal** and paste this line once:

```
xattr -cr /Applications/Muri.app && codesign --force --deep -s - /Applications/Muri.app
```

## Privacy

Muri reads only where your windows are, so your buddy can sit on them. It never reads what's in them, never takes pictures of your screen, and keeps your list and account on your computer.

## Uninstall

Windows: **Settings → Apps → Installed apps → Muri → Uninstall**. Mac: drag Muri from Applications to the Trash.

# Muri

Tiny pixel buddies who live on your desktop and help you get things done. Tell your buddy what you need to do: they remind you gently, keep you company while you focus, and cheer when you finish. Made for minds that wander.

![Ruffy, Sky and Bunbun sitting on windows on a computer screen](muri-desktop.png)

This is a test version. Thanks for trying it!

## Download

Go to the **[latest release](https://github.com/malachinelsonphotos3-dotcom/muri/releases/latest)** and pick your file under **Assets**.

### Windows

- **Muri Setup for Windows** is the one for almost everyone.
- **Muri Setup for Windows - ARM** is for laptops with a Snapdragon chip.
- **Muri Setup for Windows - 32-bit** is only for very old 32-bit PCs.

Not sure? Open **Settings → System → About** and look at **System type**.

Double-click the file. Windows will show a blue box that says "Windows protected your PC", because Muri isn't signed yet. Click **More info**, then **Run anyway**. Muri installs, adds Start menu and desktop shortcuts, and opens.

### Mac

- **Muri for Mac - Apple chip** is for Macs from late 2020 on (M1, M2, M3, M4).
- **Muri for Mac - Intel** is for older Macs.

Unzip it, drag **Muri** into **Applications**, then open **Terminal** and paste this line once:

```
xattr -cr /Applications/Muri.app && codesign --force --deep -s - /Applications/Muri.app
```

## Privacy

Muri reads only where your windows are, so your buddy can sit on them. It never reads what's in them, never takes pictures of your screen, and keeps your list and account on your computer.

## Uninstall

Windows: **Settings → Apps → Installed apps → Muri → Uninstall**. Mac: drag Muri from Applications to the Trash.

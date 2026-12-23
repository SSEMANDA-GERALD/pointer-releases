# Pointer

Pointer turns your phone into a presentation remote: change slides, point at the screen and read
your speaker notes from anywhere in the room.

Pointer Web runs in your browser with nothing to install: open
[pointerweb.ten31.workers.dev](https://pointerweb.ten31.workers.dev). This repository holds the
downloads for the phone and Windows apps.

## Download

| App             | For                                              | Download                                                                                                                            |
| --------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Pointer Desktop | Windows 10 or 11 with the PowerPoint desktop app | [Pointer-Desktop-Setup.exe](https://github.com/SSEMANDA-GERALD/pointer-releases/releases/latest/download/Pointer-Desktop-Setup.exe) |
| Pointer Mobile  | Android phones                                   | [Pointer.apk](https://github.com/SSEMANDA-GERALD/pointer-releases/releases/latest/download/Pointer.apk)                             |

Every version, with its checksums, is on the
[Releases page](https://github.com/SSEMANDA-GERALD/pointer-releases/releases).

## Pointer Desktop for Windows

Pointer Desktop runs beside PowerPoint and lets Pointer Mobile control the real slideshow, with
your animations and videos, over the same Wi-Fi or your phone's hotspot. No account or internet
connection is needed.

1. Download and run `Pointer-Desktop-Setup.exe`. It installs for your Windows account only, so no
   administrator password is needed.
2. If Windows shows **Windows protected your PC**, choose **More info**, then **Run anyway**. The
   installer isn't code-signed yet.
3. Open your presentation in PowerPoint, then open Pointer Desktop and scan its QR code with
   Pointer Mobile.

If the computer doesn't have Microsoft WebView2, the installer adds it, which needs an internet
connection during installation. To update, download the latest installer and run it.

## Pointer Mobile for Android

Pointer Mobile works with [Pointer Web](https://pointerweb.ten31.workers.dev) over the internet, and with Pointer Desktop over the same
Wi-Fi, even without internet. It isn't on Google Play yet, so it's installed from the `.apk` file:

1. Open `Pointer.apk` on your phone.
2. If Android asks, let your browser install apps (the setting is called **Install unknown
   apps**).
3. If Play Protect says it doesn't recognise the app, choose **Install anyway**.
4. Open Pointer and sign in, or scan the code shown by Pointer Desktop.

To update, install the new version over the old one. Your sign-in and paired computers are kept.

## Checking a download

Each release includes a `.sha256` file with each download's SHA-256 checksum. To check the
Windows installer in PowerShell:

```powershell
Get-FileHash .\Pointer-Desktop-Setup.exe -Algorithm SHA256
```

The value it shows should match the one in `Pointer-Desktop-Setup.exe.sha256` (capital letters
don't matter).

Pointer's source code is private; this repository only publishes the apps.

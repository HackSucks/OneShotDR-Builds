# OneShotDR-Builds

See the website for info, or listen to the video: https://youtu.be/GUxkZAtBbk8

## Why there are no game files

In the interest of trying to prevent piracy of a good game, the .apk files you grab from the Releases page do NOT include the game files. Including those would enable piracy, which I don't want for small indie games.

## How to make the game function

You'll need:

- Your own copy of **OneShot: WME** (NOT the original 2016 version)
- Python (the version for your platform is listed below)
- JDK 8 or above (you can get it as OpenJDK from https://adoptium.net/temurin/releases)
- The .apk and ResAdder 2.0 from the Releases page

Then:

1. Extract ResAdder into a folder.
2. Run `python -m resadder` in it (or use the .bat on Windows, .sh on UNIX). You get a CLI, and optionally a GUI.
3. Select your game folder.
4. Let it decrypt the data and make the APK.
5. Install THAT .apk on your device and play OneShot.

Supported: Windows x64 (CPython 3.12), Linux x64 (3.14), Linux arm64 and armv7 (3.12), Termux arm64 and x64 (3.14).

## Current versions

- **Release:** 1.3.3-HOTFIX
- **Canary:** 1.1-CAN

## Bugs

Bugs are inevitable, so I would appreciate it if you reported them so I can get them fixed as fast as possible. I'm also playtesting the game myself to fix any bugs.

## Credits

- Future Cat, developers of OneShot
- Obviously, me

## Tools I used

**Decomp**

- ILSpy and dnSpy
- Visual Studio IDE

**Port**

- Visual Studio Code IDE
- MGCB tools by MonoGame developers
- .NET CLI

**ResAdder**

- xnbcli
- zipalign and jarsigner

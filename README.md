# OneShotDR-Builds

See the website for info, or listen to the video: https://youtu.be/GUxkZAtBbk8

## Why there are no game files

In the interest of trying to prevent piracy of a good game, the .apk files you grab from the Releases page do NOT include the game files. Including those would enable piracy, which I don't want for small indie games.

## How to make the game function

You'll need:

- An installation of **OneShot: WME** (doesn't matter where it's from, it just has to be the WME version and NOT the original 2016 version)
- JDK 8 or above (you can get it as OpenJDK from https://adoptium.net/temurin/releases)
- The .apk and the ResAdder .zip from the Releases page

Then:

1. Create a folder.
2. Put the `content` and `gamedata` folders from your OneShot: WME installation in it, along with the .apk you downloaded.
3. Unzip ResAdder into that same folder.
4. Run the .exe, and let it do its thing.
5. Once it's done, install THAT .apk on your device and play OneShot.

**NOTICE!** While ResAdder 2.0 is being made, 1.3.3-HOTFIX is temporarily the full game. This will change when ResAdder 2.0 is finished.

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
- PyInstaller

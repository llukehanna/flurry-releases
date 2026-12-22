# Flurry

Snow that falls over your desktop, piles up on windows, and a Christmas wallpaper collection. Free, for Mac and Windows 11.

## Download

- **Windows 11:** [Flurry.exe](https://github.com/llukehanna/flurry-releases/releases/latest/download/Flurry.exe)
- **Mac (macOS 26 or later):** [Flurry-mac.zip](https://github.com/llukehanna/flurry-releases/releases/latest/download/Flurry-mac.zip)

Both update themselves after that.

## Install on Windows

1. Open the downloaded `Flurry.exe`. If your browser asks, choose **Keep**.
2. Windows SmartScreen says "Windows protected your PC" (Flurry isn't code-signed). Click **More info**, then **Run anyway**. This happens only once.
3. Flurry installs itself, adds a Start menu shortcut, starts at login, and snow begins. You can delete the downloaded file.
4. Flurry lives in the tray. If you don't see the snowflake icon, click the **^** arrow by the clock, then drag the snowflake onto the taskbar to keep it there.

## Install on Mac

1. Open the downloaded zip (Safari unzips it for you), then drag `Flurry.app` into **Applications**.
2. Open it from Applications. macOS asks once whether to open an app downloaded from the internet: click **Open**.
3. Flurry lives in the menu bar as a snowflake. A short welcome shows you around.

If you open it straight from Downloads, Flurry asks you to move it to Applications first, so it can start at login.

## First things to try

- **Snow on or off:** the snowflake menu, or Ctrl+Option+S on Mac and Ctrl+Alt+S on Windows.
- **Where the snow falls:** it starts behind your windows, on the desktop. Move or minimize a window to see it. Position › In front of windows puts it over everything.
- **Wallpapers:** open Wallpapers… from the menu and press **Download Wallpapers** to fetch the Christmas collection (up to 10 GB, in the background). Pick one and press Apply, or Shuffle.
- **Settings…** has everything else: snow amount, wind, piles, when to pause, and launch at login.

## If something goes wrong

- **Windows Defender quarantined it:** restore it from Windows Security › Protection history.
- **No snow:** the snow is behind your windows unless you chose In front, so move a window aside first. Then check the menu for a "Paused" line. Snow pauses on battery (turn off Pause on Battery in the menu to keep it falling), during calls, and when the screen locks.

## Uninstall

**Mac:** untick Launch at Login in the menu, quit Flurry, then drag Flurry from Applications to the Trash. To remove its settings and saved snow too, delete `~/Library/Application Support/Flurry`, `~/Library/Caches/com.lukeghanna.Flurry` and `~/Library/Preferences/com.lukeghanna.Flurry.plist` (in Finder, Go › Go to Folder…).

**Windows:** untick Launch at Login in the tray menu, quit Flurry, then delete `%LOCALAPPDATA%\Programs\Flurry` (the app), the Flurry shortcut in the Start menu, `%LOCALAPPDATA%\Flurry` (logs, thumbnails and snow piles), `%APPDATA%\Flurry` (settings) and `%TEMP%\.net\Flurry`. Paste each path into File Explorer's address bar.

Downloaded wallpapers are in `Pictures/Flurry Wallpapers` in your home folder. Delete that folder too if you don't want them, but its `Mine` folder holds your own pictures.

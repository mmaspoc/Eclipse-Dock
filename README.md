# Eclipse Dock

**A lightweight Windows 11 desktop experience built with Rust, by maspoc.**

Eclipse Dock transforms the Start menu and taskbar with customizable Liquid Glass surfaces, smooth animations and original Windows app icons. Windows remains underneath, with a built-in recovery path.

## Download

**Eclipse Dock 1.0.4 for Windows 11 x64**

- [Download the 1.0.4 Windows installer](https://github.com/mmaspoc/Eclipse-Dock/releases/download/v1.0.4/Eclipse-Dock-Setup-1.0.4.exe)
- [Release notes and checksums](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.4)

Free for personal use. The installer is unsigned. If you have 1.0 through 1.0.3, choose **Update** to keep your settings and pins.

## What changed in 1.0.4

If you saw an empty strip under maximized apps, open **Taskbar settings → Visibility** and choose **Auto-hide** or **Intelligent hide**. Both modes now give apps the space previously reserved for the hidden Windows taskbar on the primary display. **Always visible** still keeps space for the dock.

Eclipse also recognizes fullscreen players that keep their maximized window style. If an app remembers its old size, maximize it again or leave and re-enter fullscreen once. Other Windows toolbars can still reserve their own space.

## Features

- Six taskbar designs, ten Start layouts and five launch animations.
- Native app icons, pinned and running apps, window previews and optional icon bubbles.
- Control Center with Wi-Fi, Bluetooth, sound, battery, brightness (where supported), clock and notifications.
- Media controls, configurable materials, accents, blur, sizing, and transparency.
- Optional launch at sign-in and a built-in Windows taskbar restore action.
- Built with Rust, Win32, Direct2D and DirectWrite. No embedded browser, ads or account requirement.

## Recovery and support

Press **Ctrl+Alt+Shift+R** to restore the Windows taskbar in an emergency. You can also right-click the dock and choose **Restore Windows taskbar**. Report issues through this repository or contact [maspoc](https://github.com/mmaspoc).

This repository hosts downloads, documentation and support. The application source is private.

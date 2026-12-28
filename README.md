# Eclipse Dock

**A lightweight Windows 11 desktop experience built with Rust, by maspoc.**

Eclipse Dock transforms the Start menu and taskbar with customizable Liquid Glass surfaces, smooth animations and original Windows app icons. Windows remains underneath, with a built-in recovery path.

## Safety notice for 1.0.4

**Download paused on 28 December 2026**

Microsoft Defender quarantined the recovery helper, **EclipseRestore.exe**, on a Windows 11 PC running Eclipse Dock 1.0.4. The detection was **Trojan:Win32/Wacatac.C!ml**. We are investigating the cause. A false positive has not been confirmed.

Please do not install, run or redistribute version 1.0.4. Leave quarantined files in place and keep Windows Security enabled. The dock cannot safely replace the Windows taskbar without the recovery helper. If the Windows taskbar is missing, open Task Manager with **Ctrl + Shift + Esc**, select **Windows Explorer** and choose **Restart**.

If you ran this version, check [Windows Security protection history](https://support.microsoft.com/en-us/windows/protection-history-f1e5fd95-09b4-46d1-b8c7-1059a1e09708) and run a scan. You can turn off Eclipse Dock under **Settings → Apps → Startup** while we investigate.

[Release status](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.4)

## Features

- Six taskbar designs, ten Start layouts and five launch animations.
- Native app icons, pinned and running apps, window previews and optional icon bubbles.
- Control Center with Wi-Fi, Bluetooth, sound, battery, brightness (where supported), clock and notifications.
- Media controls, configurable materials, accents, blur, sizing, and transparency.
- Optional launch at sign-in and a built-in Windows taskbar restore action.
- Built with Rust, Win32, Direct2D and DirectWrite. No embedded browser, ads or account requirement.

## Support

Report issues through this repository or contact [maspoc](https://github.com/mmaspoc).

This repository hosts product information and support. The application source is private.

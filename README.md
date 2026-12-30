# Eclipse Dock Desktop

**[Eclipse Dock Desktop 1.0.9 · Pulse (latest listed manual release)](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.9)** · [All releases](https://github.com/mmaspoc/Eclipse-Dock/releases)

Pulse is unsigned and available for manual installation; it does not automatically update existing installations. Review the release's safety guidance, checksum and test limitations before installing. [1.0.8 Horizon](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.8) remains an isolated-testing prerelease.

Windows 11 x64 · Rust · Free for personal use · by [maspoc](https://github.com/mmaspoc)

Eclipse brings a centred dock, Start menu and desktop widgets to Windows 11. Keep your own wallpaper, browse open windows from the dock and use the Windows key to search apps, files and settings.

## Getting started

1. Review the Pulse release notes and checksum. The installer has no Windows publisher signature. Keep Windows Security enabled. If Windows flags a file, stop and leave it quarantined.
2. Run Setup and open **Eclipse Dock Desktop**. Pulse supports upgrades from recognised Desktop versions 1.0.5, 1.0.7 and 1.0.8. Review your sign-in preference after upgrading.
3. In Pulse, use Taskbar settings to choose shared mode or try Eclipse-only mode. On a new profile, the replacement has a 25-second confirmation window; Windows returns automatically unless you keep it.
4. Right-click the dock for settings. Choose **Desktop customisation** for widgets and **Startup** for optional sign-in.

## Desktop features

- Choose from ten Start layouts, six dock designs and five launch animations. Adjust the icon size, blur, accents and gradients.
- Arrange clocks, folders, system monitors and music widgets. Each of the 13 categories has ten styles.
- Use media controls for supported Spotify and Rustify sessions. Select local lyrics files for the lyrics widget.
- Reveal the dock at the bottom of a borderless fullscreen app. The revised edge reduces Windows taskbar flashes when the last window minimises.

In shared mode Windows still manages its taskbar. Eclipse-only mode hides the native taskbars while Eclipse is active, without replacing Explorer. Supported fullscreen browsers and video players can reveal the dock; exclusive fullscreen apps may still block it.

Pulse can optionally match lyrics using LRCLIB: track title and artist may be sent when a local lyrics file is unavailable. Privacy mode disables online lyrics matching.

## Returning to Windows

**Ctrl + Esc** opens Windows Start. Exit Eclipse Dock ends the current session. **Ctrl + Alt + Shift + R** closes this edition and switches off its sign-in shortcut. You can also open the installer and choose **Recovery → Use Windows only**, even if the app will not start.

## Versions 1.0.4 and 1.0.6 remain withdrawn

Microsoft Defender flagged the recovery helper shipped with 1.0.4. The detection has not been confirmed as a false positive. Do not run or redistribute 1.0.4. Leave quarantined files in place and keep Windows Security on. [Read the original safety notice](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.4).

Desktop 1.0.5 runs independently of that helper. It does not repair or uninstall 1.0.4.

Version 1.0.6 was also withdrawn following a Microsoft Defender alert whose cause remains unresolved. Do not run or redistribute either withdrawn version. [Horizon release notes and safety guidance](https://github.com/mmaspoc/Eclipse-Dock/releases/tag/v1.0.8).

## Support

[Report a problem](https://github.com/mmaspoc/Eclipse-Dock/issues) with your Windows version, display scaling and steps to reproduce it. Leave personal information out of public reports. This repository hosts downloads and product information. The application source is private.

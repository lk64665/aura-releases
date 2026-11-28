# AURA Wallpapers

A Windows music visualizer that brings your music to the desktop with synchronized lyrics, animated themes, and ambient perimeter lighting.

This repository distributes Windows installers and automatic-update packages. It is separate from [Aura Platform](https://github.com/lk64665/aura), an AI and finance services project.

## Download

**[Download the latest AURA release](https://github.com/lk64665/aura-releases/releases/latest)**

Choose **AURA.Wallpapers-win-Setup.exe** for installation and automatic updates. A portable ZIP is also available; extract the whole ZIP before opening AURA.exe. Portable copies do not receive installed-app automatic updates.

## Features

- Synchronized lyrics when available, with Unicode language support.
- Selectable animated themes, including Aurora Horizon, Chromatic Glass, Monochrome Flow, Silver Dream, Voxel Terrain, Neon Typography, and Eclipse.
- Spotify connection, search, and interactive playback controls.
- Independent theme and lighting selection for connected displays.
- Snake Sync and White Snake Sync perimeter lighting.
- Saved preferences and Velopack automatic updates for installed copies.

The new reference themes are an initial implementation. Visual effects, multi-monitor behavior, and performance are still being refined. Word timing is marked approximate when derived from line-level timestamps. Lyrics depend on source availability.

## Requirements

- A 64-bit Windows 10 or Windows 11 PC. The app targets Windows 10 build 19041 or later.
- A supported Windows media session, such as Spotify, for playback information.
- Internet access for lyric lookup, Spotify connection, and update downloads.
- Windows audio capture access for music-reactive effects; ambient animation remains available when capture is unavailable.

RTX 4050 / 144 Hz performance has not been verified.

## Getting started

1. Install AURA using the Setup executable from the latest release.
2. Start music playback.
3. Use AURA's tray menu to select a theme, lighting, or display configuration.
4. Connect Spotify from the tray menu to use Spotify search and playback features.

## Updates

Installed copies check for updates at startup and periodically while running. To check immediately, choose **Check for updates** from the tray menu and restart when prompted.

## Keyboard controls

| Key | Action |
| --- | --- |
| T | Next theme |
| Y | Next lighting mode |
| F11 | Switch fullscreen / desktop wallpaper mode |
| Space | Play / pause |
| Left / Right | Previous / next track |
| R | Retry lyric lookup |
| L | Load a local LRC lyric file |

## Troubleshooting and feedback

- If lyrics are unavailable, try **Retry lyrics** or load a local LRC file. AURA does not generate missing song lyrics.
- If Spotify features are unavailable, use **Connect Spotify** from the tray menu.
- If desktop attachment fails, fullscreen mode remains available.
- Startup diagnostics are stored in `%LOCALAPPDATA%\AURA\startup-error.log`.

[Report a problem](https://github.com/lk64665/aura-releases/issues/new). Include the AURA version, Windows version, theme, display setup, and steps to reproduce. Screenshots or a short recording help with visual issues. Before posting publicly, redact account identifiers, access tokens, private file paths, and any sensitive information from screenshots or diagnostic logs. Do not upload Spotify credentials.

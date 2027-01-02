# Solare-Lobby

Standalone desktop app and live OBS overlay for streamers hosting custom **Arena of Solare** 3v3 lobbies in *Black Desert Online*.

## Download (Windows)

- **Latest Installer:** [Solare Lobby v1.1.0 Release](https://github.com/NotRhythmia/Solare-Lobby/releases/tag/v1.1.0) — download `Solare.Lobby.Setup.1.1.0.exe` under **Assets**.
- Run the installer and launch **Solare Lobby Manager**. Updating from `v1.0.0`? You can run the `v1.1.0` installer directly without uninstalling first.

## Key Features

- **Practice Mode & Custom Lobbies:** Opens in Practice Mode (Party of 3) by default, with support for automated Twitch chat sign-ups (`!join <FamilyName>` and `!leave`), full-lobby rejection, duplicate blocking, and chat replies.
- **Multilingual Family Name Support:** Accepts Thai, Japanese, Korean, Chinese, Russian and other languages.
- **Streamer Controls:** Manually add or remove players, swap teams, clear slots, randomize teams with a no-repeat guard, and copy exact Family Names in one click.
- **Live OBS Overlay:** Real-time browser source stream overlay.
- **Persistent Local State:** Stores lobby state and Twitch auth locally under your app data directory (`%APPDATA%` on Windows).
- **Quick Twitch Setup:** One-click Twitch login, connect your channel with OAuth (no manual token juggling).

## OBS Overlay Setup

1. In OBS, add a **Browser** source.
2. Set the URL to `http://localhost:3000/overlay` (adjust the port if you changed `PORT`).
3. Match the width/height to your scene layout, enable **Shutdown source when not visible** only if you want it paused off-scene, and test with a `!join <FamilyName>` / `!leave` command.

## Support Me

YouTube: <https://www.youtube.com/@Rhythmia>

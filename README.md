# Solare-Lobby

Standalone Windows desktop app and live OBS overlay for streamers hosting custom **Arena of Solare** 3v3 lobbies in *Black Desert Online*.

## Download (Windows)

- **Latest Installer:** [Solare Lobby v1.0.0 Release](https://github.com/NotRhythmia/Solare-Lobby/releases/tag/v1.0.0) — download `Solare.Lobby.Setup.1.0.0.exe` under **Assets**.
- Run the installer and launch **Solare Lobby Manager**.

## Key Features

- **Automated Twitch Chat Sign-Ups:** Viewers use `!join <FamilyName>` and `!leave` to claim or release one of 6 slots (3v3), with full-lobby rejection, duplicate blocking, and chat replies.
- **Multilingual Family Name Support:** Accepts Thai (including combining marks), Japanese, Korean, Chinese, Cyrillic, Latin, numbers, `_`, and `-`.
- **Streamer Controls:** Manually add or remove players, swap teams, clear slots, randomize teams with a no-repeat guard, and copy exact Family Names in one click.
- **Live OBS Overlay:** Real-time browser source at `/overlay` with customizable title and Twitch handle visibility.
- **Persistent Local State:** Stores lobby state and Twitch auth locally under your app data directory (`%APPDATA%` on Windows).

## Quick Twitch Setup

1. Create a Twitch app in the [Twitch Developer Console](https://dev.twitch.tv/console) with OAuth redirect URL `http://localhost:3000/auth/callback`.
2. Configure `TWITCH_CLIENT_ID` in your app's `.env` file (and `TWITCH_REDIRECT_URI` if using a non-default port).
3. Open **Solare Lobby Manager** and complete the one-click Twitch login flow.
4. Confirm EventSub is connected and listening before opening sign-ups.

## OBS Overlay Setup

1. In OBS, add a **Browser** source.
2. Set the URL to `http://localhost:3000/overlay` (adjust the port if you changed `PORT`).
3. Match the width/height to your scene layout, enable **Shutdown source when not visible** only if you want it paused off-scene, and test with a `!join` / `!leave` command.

## Support

Support me on YouTube: <https://www.youtube.com/@Rhythmia_>

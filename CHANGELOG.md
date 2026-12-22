# Changelog

## 2026-07-11

- The launcher shows when the server is under maintenance.

## 2026-06-29

- A new one-use launch token and data key are requested at every game start.
- Fixed an intermittent crash during automatic login.
- Optional in-process automatic login (`InProcessAutoLogin`).
- The anti-tamper kick goes through `usp_RunCommand`.
- The sample delay before server selection is longer.

## 2026-06-24

- The launcher goes on only after the server list shows that the login was accepted.
- Website and server status indicator; Start Game is disabled while the server is offline.
- Tamper reports with kick, ban and hardware-ID blocking.
- Server selection is always shown; `SKIPSERVERSELECTION` is ignored.

## 2026-06-17

- `PatchMaker` reads the current keys from the server when it connects.

## 2026-06-08

- `Updater.exe` and `PatchMaker.exe` are single files.
- The launcher writes `data.safb` so the client can detect a changed `data.sah`.

## 2026-06-07

- Added `PatchMaker`, with settings window, patch verification and extraction, and SAH encryption.
- Separate key for patches, with a key rotation script.
- The launcher asks for a new login when the patch key has expired.
- Command-line mode for `sahcrypt.exe` with an explicit key.

## 2026-06-06

- New progress bar with download speed.
- Game settings panel in the launcher.

## 2026-06-03

- PBKDF2 password support and tokens for saved accounts.

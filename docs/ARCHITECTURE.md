# Architecture

## Parts

| Part | Runs on | Does |
| --- | --- | --- |
| `Updater/` | player's PC | logs in, patches, repairs, starts the game |
| `ServerSide/Updater/` | web server | PHP API, launcher settings, manifest, patch files |
| `ServerSide_SQL/`, `ServerSide/Updater/sql/` | SQL Server | tables and procedure |
| `PatchMaker/` | administrator's PC | builds and uploads patches |
| `SahCryptTool/` | administrator's PC or server | encrypts and decrypts `data.sah` |
| `ServerSide/Scripts/` | server | key rotation |

`PatchMaker` talks to the server over SSH and SFTP only. The launcher talks to the web server over HTTP or HTTPS.

## From login to game

1. `Updater/Auth/AuthClient.cs` sends the credentials to `api/auth/login.php` or `login-saved.php`.
2. The answer carries the password for the game, `sahKey`, `patchKey`, `launchToken` and `secToken` (`Updater/UpdaterManager.cs`).
3. `Updater/Updater.cs` downloads `manifest.json` and applies the missing patches.
4. At Start Game, `api/auth/launch-provision.php` checks `secToken` and returns a new `launchToken` and `sahKey`. The session lasts four hours and is extended at each start.
5. `Updater/MainWindow.xaml.cs` passes `SDEV_SAH_KEY`, `SDEV_AUTH_KEY` and `SDEV_SEC_TOKEN` to `game.exe` as environment variables, for `sdev-client.dll`.
6. It then fills in the login screen by writing into the game's memory and selects the server.

With `InProcessAutoLogin=true` in `[Game]`, `sdev-client.dll` does the login itself and receives `SDEV_LOGIN_USER` and `SDEV_LOGIN_PW`. The launcher still selects the server. Use it only with a DLL that supports it.

Before the start, the launcher compares `sdev.dll` with its SHA-256 in the manifest, if the file is listed there.

## Game memory offsets

The addresses are for the PT0182 client (`game-pt-ps0182.exe`):

- `Updater/Game/GameOffsets.cs`: login screen.
- `Updater/Game/GameServerSelectAutomation.cs`: server selection.

The main values, all defined in `GameOffsets.cs`:

| Name | Value |
| --- | --- |
| `LoginPointer` | `0x007C48FC` |
| `PatchLoginFlow1` | `0x004D4EBF` |
| `PatchLoginFlow2` | `0x004D1F5F` |
| `PatchLoginFlow3` (no longer applied) | `0x004D0DCD` |
| `SelectServerVTable` | `0x007519B4` |
| `SelectServerSelectedIndex1`, `SelectServerSelectedIndex2` | `+0x0BD8`, `+0x1E98` |
| `SelectServerGlobalStatePointer` | `0x022EED30` |
| `SelectServerListPointerOffset`, `SelectServerCountOffset` | `+0x0270`, `+0x0274` |
| `SelectServerUpdateInputBranch` | `0x0050CC01` |
| `SelectServerUpdateCallOnSelectBlock` | `0x0050CCCE` |

## Encrypted data

| File | Content |
| --- | --- |
| `data.sah` | ESAH: 64-byte header and AES-256-GCM ciphertext |
| `data.safb` | 48 bytes: `SAFB` mark, version, HMAC-SHA256 of the plain SAH, and its length |
| `update.sah` | inside a patch, encrypted with the separate patch key |

The code is in `Updater/Update/SahCrypt.cs`, `Updater/Update/SafbSidecar.cs` and `PatchMaker/Patch/`.

If the patch key has been rotated since login, the launcher asks the player to log in again.

## Logging

`Updater/Core/AppLogger.cs` writes detailed messages in Debug builds. Release builds keep only generic error entries with the exception type.

## Single-file programs

`Updater.exe` embeds `Ionic.Zip.dll`; `PatchMaker.exe` also embeds `Renci.SshNet.dll`. `Updater/App.cs` and `PatchMaker/App.xaml.cs` load them through `AssemblyResolve`.

To embed another DLL, add it to the project file and set its reference to `<Private>false</Private>`:

```xml
<EmbeddedResource Include="lib\NewLibrary.dll">
  <LogicalName>NewLibrary.dll</LogicalName>
</EmbeddedResource>
```

## Known limits

- `api/status.php` only reads the maintenance flag from a temporary file. The website's `modules/stats_logic.php`, which is not here, has to write it.
- The settings panel still offers "Skip Server Selection", but the launcher ignores `SKIPSERVERSELECTION`.
- `scripts/generate-sahcrypt-key.ps1` looks for a `kFixedKey` block that `SahCryptTool/main.cpp` no longer has, so it stops with an error.

## Where to start reading

1. `Updater/MainWindow.xaml.cs`, method `LaunchGameWorker`.
2. `ServerSide/Updater/api/common.php`, function `success_response`.
3. `PatchMaker/Patch/PatchBuilder.cs`.

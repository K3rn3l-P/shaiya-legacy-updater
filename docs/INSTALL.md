# Installation

Server setup for the launcher. Replace the test values listed in the [README](../README.md#before-you-use-it) first.

## Database scripts

Run them in this order. All of them work on `PS_UserData`.

| Order | Script | Creates |
| --- | --- | --- |
| 1 | `ServerSide_SQL/02_game_security_sessions.sql` | `GameSecuritySessions` (session tokens) |
| 2 | `ServerSide_SQL/create_gss.sql` | `DELETE` right on that table for `SecEventWriter` |
| 3 | `ServerSide_SQL/03_blocked_hwid.sql` | `BlockedHWID` and `sp_BanUser` |
| 4 | `ServerSide/Updater/sql/02_updater_login_token.sql` | `Updater_LoginToken` (the PHP API here does not read it) |
| 5 | `ServerSide/Updater/sql/03_launch_nonce.sql` | `GameLaunchNonces` (one-use launch tokens) |

The SQL user `SecEventWriter` must exist before step 2: steps 2 and 5 fail without it, and step 3 silently skips its permission. Step 4 grants rights to a SQL user of the author's: put your own there first.

`GameSecuritySessions` is required: without it the API issues no session token and the launcher refuses to start the game.

The API also uses objects that no script here creates:

- `Users_Master`, needed for every login.
- `CheckPw_Safe`, used when present; otherwise the API checks `Enpassword` itself.
- `Updater_SavedDeviceAccount` (`DeviceIdHash`, `UserUID`, `UserID`, `CreatedAt`, `LastUsedAt`, `LastIP`). Without it, accounts are not saved.
- `Users_Bann`, `Members` and `SecurityEvents`, used for bans and tamper reports.
- `PS_WebSite.dbo.Web_News` and `PS_WebSite.dbo.Web_Bosses`, used by the News and Boss tabs.

## Web server

1. Copy `ServerSide/Updater` to your web root, for example `C:\xampp\htdocs\Updater`.
2. Allow `.htaccess` files and enable `mod_rewrite`. The rules redirect HTTP to HTTPS, hide `.ini` files and serve `manifest.json` through `manifest.php`. IIS ignores them.
3. Copy `api/config.sample.php` to `api/config.php`.
4. Copy `launcher.sample.ini` to `launcher.ini` and set your URLs.

Sample XAMPP settings are in `ServerSide/1.xampp/`.

The News, Ranking and Boss tabs use `security_bootstrap.php` and `db_pdo.php` from the website's root folder, one level above `Updater`. Neither file is in this repository.

## API configuration

Set the database credentials in `config.php`, or in the `DB_USER` and `DB_PASSWORD` environment variables.

Fill in `token_secret`, or set the `TOKEN_SECRET` environment variable. The other entries are read by the code but missing from the sample file, so add the ones you need:

| Entry | Value | Without it |
| --- | --- | --- |
| `token_secret` | secret, same as `TokenSecret` | saved-account login fails |
| `sah_key_hex` | 64 hex characters | the launcher gets no `data.sah` key |
| `patch_key_hex` | 64 hex characters | encrypted patches cannot be opened |
| `client_secret` | same as `ClientSecret` | no time-based launch token at login |
| `hwid_sig_key` | 64 hex characters | the hardware ID is not signed |

The values must match `GMSecurity.ini`. The sample code does not read that file: make `config.php` read it, or update the values after every key rotation.

## GMSecurity.ini

Start from `ServerSide/Updater/GMSecurity-sample.ini`. The expected location is `C:\ShaiyaServer\PSM_Client\Bin\Data\GMSecurity.ini`.

- `[SETTINGS]` holds `SahKeyHex`, `PatchKeyHex`, `ClientSecret` and `TokenSecret`.
- For one-use launch tokens, the login server DLL expects `UseLaunchNonce=1` in `[SETTINGS]`. The sample file does not contain it.
- `[ANTI_TAMPER]`, also missing from the sample, controls what a tamper report does. Without it, or with `LogOnly=1`, reports are only logged.
- With `LogOnly=0`, set to `1` the actions you want: `KickOn...` and `BanOn...` for `Debugger`, `CheatProc`, `DllInject` and `MemPatch`.
- A ban lasts ten years, sets the account status to `-5` and also blocks the player's hardware ID, unless `BlockHwidOnBan=0`.

Kicking needs the [secure command channel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel).

## Launcher settings

The launcher downloads `launcher.ini` through `launcher.php`. See `launcher.sample.ini` for the keys and `Updater/Core/AppConfig.cs` for the defaults.

Encryption keys written in `launcher.ini` are ignored: the server sends them only to a player who has logged in.

The `[SahCrypt]` switches are all `true` by default:

| Key | When `true` |
| --- | --- |
| `Enabled` | the launcher handles encrypted SAH files |
| `UnlockPatchSah` | `update.sah` is decrypted with the patch key before it is merged |
| `ProtectDataSahAfterPatch` | `data.sah` is encrypted again after a patch |
| `ProtectDataSahAfterGameExit` | a plain `data.sah` is encrypted again when the game closes |

To make the launcher check the manifest, add an empty `ManifestSha256=` line under `[Launcher]`. `launcher.php` fills in the value; without the line there is no check.

## Patches and repair files

- Put `.patch` files in `Patches/`, named `0001_name.patch`, `0002_name.patch` and so on. A patch's version is its position in that order.
- A patch is a ZIP with any game files, optionally `update.sah` and `update.saf`, and `delete.lst` (one relative path per line).
- Put the files used by repair in `Files/`.

`manifest.php` lists both folders by itself.

## Key rotation

`ServerSide/Scripts/Rotate-ShaiyaKeys.ps1` replaces `ClientSecret`, `TokenSecret` and `PatchKeyHex`, re-encrypts `update.sah` inside each patch, ends all sessions and **restarts Windows**. `-SkipReboot` prevents the restart. `SahKeyHex` is not changed.

It needs `sahcrypt.exe` and `sqlcmd`. Check that `-CryptTool` and `-PatchDir` point to existing paths: the new keys are written even when re-encryption is skipped or fails.

Keep a copy of `Patches/` first. The script rebuilds each patch only from the files at its top level, so files in subfolders of a patch are lost. Patches made with `PatchMaker` have no subfolders.

Schedule it yourself; the repository does not register a task.

## First check

On the server itself, open these pages in the `Updater` folder over HTTPS, with `localhost` as the host name. They answer only to local requests.

- `test-env.php`
- `test-db.php`
- `test-config.php`

`test-db.php` should answer `Database connection OK.`. Then start the launcher and log in.

## Build notes

- `PatchMaker/PatchMaker.csproj` asks for signed ClickOnce manifests, but the certificate file is not in the repository. If the build stops there, turn signing off in the project properties.
- `SahCryptTool_Standalone.sln` builds only the encryption tool.

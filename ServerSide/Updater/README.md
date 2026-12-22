# ServerSide Updater Runtime

This folder contains the web runtime used by the launcher:

- launcher config endpoint (`launcher.php`)
- auth API (`api/*`)
- patch/repair manifest and tooling
- patch payload folders (`Patches`, `Files`)

## Security model (production)

By default, this repository is configured with these access rules:

- **Public**: runtime endpoints required by clients (`launcher.php`, `api/auth/*`, `manifest.json`, patch/file payload URLs).
- **Localhost only**: diagnostic endpoints (`test-env.php`, `test-db.php`, `test-config.php`) and `tools/*` hash generators.
- **Always blocked**: server config files (`*.ini`, `config.php`, `config.sample.php`) and hidden/private artifacts.

These rules are enforced by:

- `ServerSide/Updater/.htaccess`
- `ServerSide/Updater/tools/.htaccess`
- `ServerSide/Updater/local_only.php` (application-level localhost guard, effective also when `.htaccess` is ignored)

## Setup

See the [installation guide](../../docs/INSTALL.md).

## Runtime config source

`launcher.php` serves **only** `launcher.ini`.

`launcher.sample.ini` is documentation/example only and is not used at runtime.

## Sensitive files (do not commit)

- `api/config.php`
- `launcher.ini`
- any private deployment key material

## Where the SahCrypt key lives

The AES-256 key is no longer in `launcher.ini`, which is publicly accessible.

```txt
GMSecurity.ini [SETTINGS] SahKeyHex
    -> sah_key_hex in api/config.php
    -> get_sah_key_hex() and success_response() in api/common.php
    -> "sahKey" in the login answer, only after successful authentication
```

`config.sample.php` has no `sah_key_hex` entry: add it, as described in the [installation guide](../../docs/INSTALL.md#api-configuration).

| Component | Where the key comes from |
| --- | --- |
| Launcher | the login answer, and again `api/auth/launch-provision.php` at every game start |
| `sahcrypt.exe` | `sahcrypt.ini`, `patchmaker.ini` or `GMSecurity.ini` over SSH |
| `launcher.ini [SahCrypt]` | only the enable, unlock and protect flags, no key |

All copies must be the same 32 bytes, or the launcher cannot decrypt `data.sah`.

## Generate a secure SahCrypt key (KeyHex)

Use a 32-byte random key (64 hex chars).

PowerShell (recommended on Windows):

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
($bytes | ForEach-Object { $_.ToString('x2') }) -join ''
```

Paste the result into `GMSecurity.ini` under `[SETTINGS]`:

```ini
[SETTINGS]
SahKeyHex=<64-hex-chars>
```

Do NOT put the key in `launcher.ini` — it is publicly accessible.

## Baseline `launcher.ini` (`[Game]`)

```ini
Executable=game.exe
Arguments=start game
RequireOriginalClientFiles=false
BlockPatchWhenGameRunning=true

# The game ALWAYS goes through server selection now (SKIPSERVERSELECTION is no longer honored).
AutoSelectServer=true
AutoSelectServerDelayMs=2500
AutoSelectServerIndex=0
AutoSelectServerRetries=30
AutoSelectServerRetryDelayMs=500
AutoSelectRetryDelayMs=1200

# Authoritative login gate: wait until the login server populates the server list (proof the
# credentials were accepted) before advancing to server selection. Re-injects between attempts
# (server list often appears only after a re-injection). Worst-case wait ~ LoginVerifyTimeoutMs
# + LoginMaxRetries * LoginVerifyRetryTimeoutMs.
LoginVerifyTimeoutMs=3000
LoginVerifyRetryTimeoutMs=3000
LoginMaxRetries=8

LoginTcpPort=30800
GameTcpPort=30810
TcpPortTransitionDelayMs=2000
TcpPortTransitionTimeoutMs=30000

HideLoginScreens=true
LoginOverlayText=Connecting to the server...
LoginOverlaySubText=Preparing character selection. Please wait.
LoginOverlayRevealDelayMs=6000
LoginOverlayFallbackRevealDelayMs=1000
LoginFlowPatchRestoreDelayMs=2000

HideGameWindowUntilReady=true
GameWindowHideMode=Offscreen
GameWindowHideWaitMs=8000
GameWindowOffscreenX=-32000
GameWindowOffscreenY=-32000
```

## Diagnostics endpoints (localhost only)

Use these during setup from the server itself:

```txt
http://127.0.0.1/Updater/test-env.php
http://127.0.0.1/Updater/test-db.php
http://127.0.0.1/Updater/test-config.php
```

## Patch workflow

### With PatchMaker

Build and upload the patch with `PatchMaker`, as described in the [README](../../README.md#usage).

### Manual copy

**One step:** copy the `.patch` file into the `Patches/` folder with a numbered name.

```
Patches/
  0001_initial_client.patch
  0002_fix_login.patch
  0003_new_content.patch
```

The system automatically generates `patches[]` and `clientVersion` on every request. It also fills in `ManifestSha256`, if `launcher.ini` has a `ManifestSha256=` line under `[Launcher]`.
There is no need to modify `manifest.json` or call any additional tools.

### Naming convention (required)

```txt
NNNN_description.patch
```

- The zero-padded numeric prefix sets the order of application.
- The version number is the position in the natural sort of file names, starting at 1.
- No version skipping: the client looks for v1, v2, v3 and so on.

### `.patch` file format

A ZIP containing:

- optionally `update.sah` and `update.saf`, merged into the game's SAH archive
- optionally `delete.lst`, one relative path per line to delete
- any other file, copied into the game folder with automatic backup and rollback

### Code alignment

- The client applies versions from `Local_ClientVersion + 1` to `clientVersion` in order.
- `clientVersion` is the number of `.patch` files in `Patches/`.
- Download URL: `BaseUrl + "Patches/" + filename`.

## Repair workflow (step-by-step)

1. Put full repair payload files in:

```txt
ServerSide/Updater/Files
```

2. Nothing else is needed: `manifest.php` lists the folder on every request. A `files` array written by hand in `manifest.json` is ignored.

Code alignment:

- Repair verifies each file (`size` + `sha256` when provided).
- Missing/bad files are downloaded from `files[].file` and replaced transactionally.

## Manifest minimum shape

Current runtime expects:

```json
{
  "clientVersion": 0,
  "launcherVersion": 1,
  "minLauncherVersion": 1,
  "maintenance": false,
  "maintenanceMessage": "",
  "launcherFile": "",
  "patches": [],
  "files": [],
  "news": []
}
```

## Notes

- Keep `launcher.ini` and `api/config.php` server-local.
- Replace sample SAH/ESAH keys before production.
- The game always goes through server selection; `SKIPSERVERSELECTION` in client `CONFIG.INI` is ignored.
- If logins are slow to reach server selection, tune the login gate: shorter `LoginVerifyTimeoutMs`/`LoginVerifyRetryTimeoutMs` re-injects more often; raise `LoginMaxRetries` for a longer total budget.
- `Patches` and `Files` payloads are intentionally public for launcher clients; only tooling and diagnostics are localhost-only.

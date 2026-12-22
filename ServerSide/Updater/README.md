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

## Quick start (IIS)

Recommended path:

```txt
C:\inetpub\wwwroot\Updater
```

Steps:

1. Copy this folder to IIS web root.
2. Copy `api/config.sample.php` to `api/config.php`.
3. Fill SQL credentials in `api/config.php`.
4. Copy `launcher.sample.ini` to `launcher.ini`.
5. Edit `launcher.ini` values for your environment.

## Runtime config source

`launcher.php` serves **only** `launcher.ini`.

`launcher.sample.ini` is documentation/example only and is not used at runtime.

## Sensitive files (do not commit)

- `api/config.php`
- `launcher.ini`
- any private deployment key material

## SahCrypt key — dove si trova

The AES-256 key is NO LONGER in `launcher.ini` (removed for security — it was publicly accessible).

**Flusso attuale:**

```
GMSecurity.ini [SETTINGS] SahKeyHex=<64-hex>
    └─ api/config.php legge il valore
         └─ common.php get_sah_key_hex()
              └─ login.php success_response() → include "sahKey" nella risposta JSON
                   └─ client riceve la chiave solo dopo autenticazione riuscita
```

**Allineamento chiavi:**

| Componente | Dove si configura |
|---|---|
| Login server (risposta auth) | `GMSecurity.ini [SETTINGS] SahKeyHex=` |
| SahCryptTool (crea ESAH) | `SahCryptTool/main.cpp kFixedKey` |
| `launcher.ini [SahCrypt]` | Only Enable/Unlock/Protect flags — no key |

The three keys must represent the same 32 bytes. If they differ, `data.sah` created by `sahcrypt.exe` cannot be decrypted by the launcher.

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

Also compile the same key into `SahCryptTool/main.cpp` (`kFixedKey`).

Do NOT put the key in `launcher.ini` — it is publicly accessible.

## Baseline `launcher.ini` (`[Game]`)

```ini
Executable=game.exe
Arguments=start game
RequireOriginalClientFiles=false
BlockPatchWhenGameRunning=true

# The game ALWAYS goes through server selection now (SKIPSERVERSELECTION is no longer honored).
AutoSelectServer=true
AutoSelectServerDelayMs=800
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

## Patch workflow (automatico)

### Metodo raccomandato — Admin Panel web

The simplest way is to use the **Patch Manager** [Patch Manager] in the site's admin panel:

```
Sito admin → WEBSITE → Patch Manager
```

**Procedura:**

1. Edit the game files locally → put them in `data/` with the same path as the data.sah/saf
2. Esegui `SHAIYA_MAKE.exe` localmente → ottieni `Files/data.sah` + `Files/data.saf`
3. Rinomina: `data.sah → update.sah`, `data.saf → update.saf`
4. Apri admin panel → WEBSITE → Patch Manager
5. Tab "Crea da SAH/SAF": carica `update.sah` + `update.saf`, inserisci descrizione
6. Click "Crea e Carica Patch" [Create and Upload Patch] → done

Il server crea il ZIP, assegna la versione `NNNN`, aggiorna il manifest automaticamente.

**Alternative:** if you already have the `.patch` file ready (created with `crea_patch.bat`), use the tab "Upload .patch diretto" [Direct .patch upload].

### Metodo alternativo — Copia file manuale

**One step:** copy the `.patch` file into the `Patches/` folder with a numbered name.

```
Patches/
  0001_initial_client.patch
  0002_fix_login.patch
  0003_new_content.patch
```

The system automatically generates `patches[]`, `clientVersion` and `ManifestSha256` on every request.
There is no need to modify `manifest.json` or call any additional tools.

### Naming convention (obbligatoria)

```
NNNN_descrizione.patch
```

- Prefisso numerico zero-padded = ordine di applicazione
- Sort naturale del filename = ordine versioni = version number (1-based)
- No version skipping: the client looks for v1, v2, v3... sequentially

### Formato file `.patch`

ZIP contenente:
- (opzionale) `update.sah` + `update.saf` — merge nell'archivio SAH del gioco
- any other file — copied into the game directory with automatic backup/rollback

### Code alignment

- Client applica versioni da `Local_ClientVersion + 1` a `clientVersion` sequenzialmente.
- `clientVersion` = numero totale di `.patch` trovati in `Patches/` (auto).
- URL download: `BaseUrl + "Patches/" + filename`.
- See `tools/README.md` for full details and diagnostics.

## Repair workflow (step-by-step)

1. Put full repair payload files in:

```txt
ServerSide/Updater/Files
```

2. Generate repair entries (localhost only):

```txt
http://127.0.0.1/Updater/tools/file_hashes.php
```

3. Copy the generated `files` array into `manifest.json`.

4. Deploy updated `manifest.json`.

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

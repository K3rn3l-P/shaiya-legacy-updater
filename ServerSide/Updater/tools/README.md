# Updater Tools — Diagnostic Endpoints (localhost only)

These endpoints are accessible **only from localhost** (`127.0.0.1` / `::1`).
They are never part of the production workflow — they are only for inspection and debugging.

---

## Patch workflow (new — fully automatic)

### One step: drop the file

```
Patches/
  0001_initial_client.patch
  0002_fix_login.patch
  0003_new_content.patch
```

The system does everything else automatically:

| What | How |
|---|---|
| SHA256 + size | Calculated by `manifest_core.php` with mtime cache (like `Files/`) |
| `patches[]` in the manifest | Generated dynamically on every request |
| `clientVersion` | = total number of patches found |
| Hash del manifest in `launcher.ini` | Calcolato inline da `launcher.php` |

**No call to `patch_hashes.php`, no change to `manifest.json`.**

---

### Naming convention — MANDATORY

Files must have a zero-padded numeric prefix that determines the application order:

```
NNNN_descrizione.patch
```

Correct examples:
```
0001_initial_client.patch     ← versione 1
0002_fix_login_flow.patch     ← versione 2
0015_new_dungeon.patch        ← versione 15
```

**Rule**: natural filesystem sort = version order = version number (1-based).
The client applies patches from `Local_ClientVersion + 1` up to `clientVersion` **sequentially**.

---

### Critical constraint: no version skipping

The C# client looks for version 1, then 2, then 3... If version 2 is missing, it throws:

```
FileNotFoundException: Patch manifest entry missing for version 2.
```

This applies to the client, not the server. The server serves any file present.

**Do not delete old patches** until you are sure all clients have already passed that version.

---

### How it works internally

```
manifest.php (o launcher.php)
  └─ include manifest_core.php
       └─ generate_manifest_json()
            ├─ scan Patches/*.patch  →  sorted SORT_NATURAL
            │    per ogni file:
            │      legge Patches/.hashes/{name}.cache ({mtime}:{sha256})
            │      se stale (mtime cambiato) → ricalcola SHA256 e aggiorna cache
            │    ritorna patches[] con version=1,2,3...
            │    sets clientVersion = count(patches)
            └─ scan Files/  →  files[] (repair)
```

Download URL built by the client:

```
item.file = "Patches/0001_initial_client.patch"
→ URL: BaseUrl + "Patches/0001_initial_client.patch"
→ es.: https://duff.pinto-lime.ts.net/Updater/Patches/0001_initial_client.patch
```

---

### SHA256 cache

```
Patches/.hashes/0001_initial_client.patch.cache
  contenuto: "1748000000:a3f4c2..."
             └── mtime └── sha256hex
```

Recalculated automatically if the file is replaced (mtime changes).
**HTTP access blocked** by `Patches/.hashes/.htaccess`.

---

### Adding a patch — step by step

1. Create the `.patch` file (ZIP containing the files to update and/or `update.sah`+`update.saf`)
2. Rename it with the correct prefix:
   ```
   0004_fix_graphics.patch
   ```
3. Copialo in `Patches/`
4. Done. The manifest updates automatically on the next client request.

---

### Removing obsolete patches (safe only if all clients are up to date)

1. Verify that the minimum supported client has already applied that patch
2. Delete the file from `Patches/`
3. Delete the corresponding cache from `Patches/.hashes/` (optional, no harm if it remains)

⚠ Do not renumber the remaining files — the sort order would change, breaking clients mid-update.

---

## `patch_hashes.php` — diagnostic only

No longer part of the workflow. Use only to check what the system sees:

```
http://127.0.0.1/Updater/tools/patch_hashes.php
```

Returns the same `patches[]` array that the manifest will contain (useful for debugging).

---

## `file_hashes.php` — diagnostic only

```
http://127.0.0.1/Updater/tools/file_hashes.php
```

Shows the files in `Files/` (repair). These too are generated automatically — use only for verification.

---

## General diagnostic endpoints

```
http://127.0.0.1/Updater/test-env.php      — PHP version, extensions
http://127.0.0.1/Updater/test-db.php       — connessione DB
http://127.0.0.1/Updater/test-config.php   — valori config.php
```

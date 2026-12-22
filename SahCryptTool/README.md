# SahCryptTool

This folder contains the C++ ESAH helper tool source.

Format:

```txt
ESAH + AES-256-GCM
```

## Key source

No key is compiled into the tool. It must be the same 32-byte key that the server sends to the launcher at login. The tool looks for it in this order:

1. `SahKeyHex` in `sahcrypt.ini`, next to the program.
2. `SahKeyHex` in `patchmaker.ini`, next to the program.
3. `GMSecurity.ini` on the server, read over SSH.

A key found in 2 or 3 is saved as plain text in `sahcrypt.ini`, and used from there the next time.

`sahcrypt.ini` is created the first time the tool looks for a key. For SSH, set `SshHost`, `SshUser`, `SshRemotePath` and either `SshKeyPath` (uses `ssh.exe`) or `SshPassword` (needs PuTTY's `plink.exe`). See `sahcrypt-sample.ini`.

`scripts/generate-sahcrypt-key.ps1` belongs to the earlier compiled-in key and stops with an error on the current source.

## CLI usage

`SahCryptTool` supports interactive mode and CLI mode:

```txt
sahcrypt.exe encrypt <path-to-data.sah>
sahcrypt.exe decrypt <path-to-data.sah>
sahcrypt.exe encrypt <input> <output> <64-hex-key>
sahcrypt.exe decrypt <input> <output> <64-hex-key>
```

The first two commands replace the file itself and keep the old one next to it as `data.dec.sah` (after encrypting) or `data.enc.sah` (after decrypting). An older backup with that name is deleted. The last two write to `<output>`.

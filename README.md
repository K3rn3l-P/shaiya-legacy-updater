# Shaiya Legacy Updater

A Windows launcher and patcher for Shaiya private servers, with its PHP and SQL Server back end, for people who run such a server.

Fork of [elessarshaiya/shaiya-legacy-updater](https://github.com/elessarshaiya/shaiya-legacy-updater): this version adds a patch-making tool, a new launcher interface, per-session game credentials and key rotation.

## Contents

- [What this fork adds](#what-this-fork-adds)
- [From upstream](#from-upstream)
- [Requirements](#requirements)
- [Installation](#installation)
- [Before you use it](#before-you-use-it)
- [Usage](#usage)
- [Branches](#branches)
- [Works with](#works-with)
- [Documentation](#documentation)

## What this fork adds

- Build patches, encrypt them and upload them over SSH from a window in Italian or English: `PatchMaker/MainWindow.xaml.cs`.
- Verify or extract a `.patch`, and encrypt or decrypt `data.sah`: `PatchMaker/Patch/`.
- Redesigned launcher with News, Ranking and Boss respawn tabs: `Updater/mainwindow.xaml`.
- Edit the game's `CONFIG.INI` from a settings panel in the launcher: `Updater/MainWindow.xaml.cs`.
- Follow downloads with speed, size and patch number; patches can also delete files through `delete.lst`: `Updater/Updater.cs`.
- See whether the website and login server are online, or under maintenance: `Updater/Auth/ServerStatusClient.cs`.
- More reliable automatic login: the launcher waits for the server list, then for the connection to the game server: `Updater/MainWindow.xaml.cs`.
- Fresh credentials at every game start, and keys sent only after login: `ServerSide/Updater/api/auth/launch-provision.php`.
- Tamper reports from the game client can log, kick, ban and block hardware: `ServerSide/Updater/api/security_report.php`.
- Login with PBKDF2 passwords when `CheckPw_Safe` is missing, and hardware-ID blocking: `ServerSide/Updater/api/common.php`.
- A signature file `data.safb` lets the client detect a changed `data.sah`: `Updater/Update/SafbSidecar.cs`.
- Key rotation script that re-encrypts published patches and then restarts Windows; you schedule it yourself: `ServerSide/Scripts/Rotate-ShaiyaKeys.ps1`.
- `manifest.json` is completed automatically from the `Patches` and `Files` folders: `ServerSide/Updater/manifest_core.php`.
- `sahcrypt.exe` can fetch the key over SSH and be called by scripts: `SahCryptTool/main.cpp`.

## From upstream

The base launcher comes from the original project: WPF window, patching with backup and rollback, repair mode, saved accounts, ESAH handling and automatic server selection. See [elessarshaiya/shaiya-legacy-updater](https://github.com/elessarshaiya/shaiya-legacy-updater).

## Requirements

| Part | Needs |
| --- | --- |
| Launcher | Windows, .NET Framework 4.8, administrator rights, a PT0182 game client (`game.exe`) |
| Build | Visual Studio 2022 with C++ toolset `v143`, .NET Framework 4.8 Developer Pack |
| Web server | Apache (for example XAMPP), PHP 7.4 or later with `sqlsrv` |
| Database | Microsoft SQL Server 2016 SP1 or later, with an existing Shaiya database |

## Installation

1. Set your own address in `Updater/Core/AppConfig.cs` (see below).
2. Build the solution (`Release`, `x86`):

   ```bat
   build.bat
   ```

3. Set up the web server and database as described in [the installation guide](docs/INSTALL.md).

`build_updater_only.bat` builds just the launcher.

## Before you use it

The repository keeps values from the author's own test setup. Replace them with yours.

| File | What to replace |
| --- | --- |
| `Updater/Core/AppConfig.cs` | `BaseUrl`, `WebsiteUrl`, `RegisterUrl` (private host name) |
| `PatchMaker/Core/PatchMakerSettings.cs` | default `SshHost` (private network address), user and server paths |
| `SahCryptTool/main.cpp` | default `SshHost` (private network address) and the example key folder of a personal account |
| `ServerSide/Updater/sql/02_updater_login_token.sql` | the SQL user named in `GRANT` |
| `ServerSide/Scripts/Rotate-ShaiyaKeys.ps1` | the default server paths |
| `ServerSide/Updater/api/security_report.php` | the paths of the log folder and of `GMSecurity.ini` |

## Usage

To publish a patch:

1. Start `PatchMaker.exe`, fill in the SSH host, user and password, and connect. It reads the keys from the server's `GMSecurity.ini`.
2. Choose a workspace folder and put the changed game files under its `data` folder.
3. Write a description, leave the patch number on `auto`, and build. Stay connected: without a connection, `auto` always means number 1.
4. Upload. This publishes the patch at once, replacing a file of the same name on the server. Players get it at their next login.

`PatchMaker` saves the SSH password and the keys as plain text in `patchmaker.ini`, next to the program.

Players start the launcher, log in, wait for the update and press Start Game.

## Branches

| Branch | Content | Use |
| --- | --- | --- |
| `modifiche` | Current version (default) | This one |
| `main` | Differs only in `ServerSide/Updater/api/config.sample.php` | Not needed |
| `modifiche-2026-05-25` | Earlier versions of the launcher window, server selection and login API | History only |

## Works with

An arrow shows what one project gives to another. A dashed line means that both contain the same code.

```mermaid
flowchart TD
    r_PSM_Cmd_SecureCommandChannel["<b>PSM_Cmd-SecureCommandChannel</b><br/>server command channel"]
    r_Shaiya_Core["<b>Shaiya-Core</b><br/>game client and server DLLs"]
    r_shaiya_legacy_updater["<b>shaiya-legacy-updater</b><br/>launcher and patcher"]
    r_ShaiyaServerHub["<b>ShaiyaServerHub</b><br/>server administration app"]
    r_ShaiyaWebsite["<b>ShaiyaWebsite</b><br/>server website"]
    r_PSM_Cmd_SecureCommandChannel -->|"kick command"| r_shaiya_legacy_updater
    r_Shaiya_Core <-->|"client DLL, launcher"| r_shaiya_legacy_updater
    r_shaiya_legacy_updater -->|"crypt tool, ban tables"| r_ShaiyaServerHub
    r_shaiya_legacy_updater -.-|"same web API"| r_ShaiyaWebsite
    style r_shaiya_legacy_updater stroke-width:4px
```

The [complete system map](https://github.com/K3rn3l-P/ShaiyaServerHub/blob/HEAD/docs/SYSTEM-MAP.md) covers all the projects.

- [K3rn3l-P/Shaiya-Core](https://github.com/K3rn3l-P/Shaiya-Core): builds `sdev-client.dll`, which this launcher needs to run an encrypted `data.sah`, and `sdev-login.dll`, which checks the launch token.
- [K3rn3l-P/ShaiyaWebsite](https://github.com/K3rn3l-P/ShaiyaWebsite): contains much of the same updater web API code: login, manifest, news, rankings and boss timers.
- [K3rn3l-P/ShaiyaServerHub](https://github.com/K3rn3l-P/ShaiyaServerHub): uses `sahcrypt.exe` and the session and ban objects created here, and has the same key rotation script.
- [K3rn3l-P/PSM_Cmd-SecureCommandChannel](https://github.com/K3rn3l-P/PSM_Cmd-SecureCommandChannel): creates `usp_RunCommand`, which the tamper report uses to kick a player.

## Documentation

- [Installation guide](docs/INSTALL.md): database, web server, keys, patches, first check.
- [Architecture](docs/ARCHITECTURE.md): the parts, how they talk, where to start reading.
- [Changelog](CHANGELOG.md): changes by date.
- [Server-side runtime](ServerSide/Updater/README.md): access rules, patch and repair folders.
- [SahCryptTool](SahCryptTool/README.md): the encryption tool and its command line.

## Credits

- [elessarshaiya/shaiya-legacy-updater](https://github.com/elessarshaiya/shaiya-legacy-updater): the original launcher this fork is built on.
- [ashershaiya/ShaiyaWebsite](https://github.com/ashershaiya/ShaiyaWebsite): Vasil's website, where the gold theme colour comes from, by way of [K3rn3l-P/ShaiyaWebsite](https://github.com/K3rn3l-P/ShaiyaWebsite).
- DotNetZip (`Ionic.Zip`): reading and writing patch archives.
- SSH.NET (`Renci.SshNet`): SSH and SFTP in `PatchMaker`.

## License

All rights reserved: see [LICENSE.txt](LICENSE.txt).

# Ground Branch Dedicated Server

[![WindowsGSH](.github/assets/windowsgsh-badge.svg)](https://windowsgsh.com)
[![Status](https://img.shields.io/badge/status-needs_live_test-F59E0B)](#status)
[![Module version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.GroundBranch%2Fmain%2FGroundBranch.mod%2Fmodule.json&query=%24.version&prefix=v&label=module&color=0F766E)](GroundBranch.mod/module.json)
[![Requires WindowsGSH](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.GroundBranch%2Fmain%2FGroundBranch.mod%2Fmodule.json%3Fbadge%3Dminimum&query=%24.minimumWindowsGshVersion&prefix=v&label=requires%20WindowsGSH&color=2563EB)](GroundBranch.mod/module.json)
[![Licence](https://img.shields.io/badge/licence-MIT-64748B)](LICENSE.md)

This module installs, configures, starts, stops, monitors, imports, and backs up a Ground Branch dedicated server.

## Status

**NEEDS LIVE TEST.** The packaged executable, stable server INI keys, launch ports, log path, and imports are implemented. Current-build maps/missions, A2S, sockets, Workshop mods, and shutdown need live testing.

## Installation

WindowsGSH anonymously installs Steam app `476400` and launches `GroundBranch\Binaries\Win64\GroundBranchServer-Win64-Shipping.exe`. Import `GroundBranch.mod`, add a server, install, configure, and start it.

### Import an existing server

Import accepts a direct installation or WindowsGSM root containing `serverfiles`. Preview verifies the packaged executable and reads supported `GroundBranch\ServerConfig\Server.ini` settings. Copy/Adopt are explicit and preview does not modify the source.

## Configuration

WindowsGSH preservation-updates Server.ini name, MOTD, join password, and player limit; unknown settings/comments survive atomic writes. Bind, game/query ports, local log timestamps, and optional trusted Unreal map/mission asset are launch arguments. Leave startup map blank to use the game’s map list/default.

On first run, the game may generate `AdminSetupPassword.txt` under `GroundBranch\ServerConfig`. Protect it, use it once to establish an administrator, and redact it from diagnostics.

## Networking

| Purpose | Default | Protocol | Exposure |
| --- | ---: | --- | --- |
| Game | `7777` | UDP | Public; opt-in UPnP. |
| Steam query/browser | `27015` | UDP | Public; opt-in UPnP. |

Capture current sockets and prove remote joining before beta certification.

## Query, console, and administration

Status is process-based until current A2S/player counts are proven. Logs tail from `GroundBranch\Saved\Logs`; stdin command input and RCON are not claimed. Administration is performed through the game’s admin system and ServerConfig files.

## Files and backups

The packaged executable is under `GroundBranch\Binaries\Win64`. The complete `GroundBranch\ServerConfig` and `GroundBranch\Saved` trees are backup targets.

## Known limitations

- Startup map/mission assets can change between builds; blank uses game defaults.
- A2S, log discovery, graceful shutdown, and mod sync need live testing.
- Config secrets and generated admin setup data require filesystem protection.

## Beta verification checklist

- [ ] Fresh-install app `476400`; confirm executable, first-run config, and administrator setup.
- [ ] Test INI preservation, map list and explicit current map/mission launch.
- [ ] Capture UDP sockets; test browser/A2S, remote join, and UPnP.
- [ ] Test direct/WindowsGSM Copy and Adopt imports.
- [ ] Test logs, Stop, session ending, reattachment, mods, update, Verify Files, backup, and restore.

## Support

Report issues at <https://github.com/WindowsGSH/WindowsGSH.GroundBranch> with redacted diagnostics.

## Support development

If you like the work I do and would like to support continued WindowsGSH and module development, you can contribute here:

- [Ko-fi](https://ko-fi.com/shenniko)
- [PayPal](https://paypal.me/shenniko)

## Trust and source

Modules run with WindowsGSH's permissions. Review the manifest, C# source, [SECURITY.md](SECURITY.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

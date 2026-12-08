# Tester kit

`scripts/tester_kit.py` assembles a local kit, verifies its manifest, and can install it into a local Sandboxie box for a host-side check. The README in `tools/tester_kit/` explicitly says this directory is not itself a public player distribution.

## CLI

```powershell
python scripts/tester_kit.py build --help
python scripts/tester_kit.py build --no-fork
python scripts/tester_kit.py build --fork-builder
python scripts/tester_kit.py verify
python scripts/tester_kit.py check
python scripts/tester_kit.py list
```

`build` accepts `--no-mod-build`, `--no-publish`, `--no-fork`, `--fork-builder`, `--launcher <path>`, `--include-launcher`, `--no-launcher`, `--no-launcher-build`, `--include-server`, `--no-server`, `--no-loader`, `--simlink <path>`, and `--loader <path>`. `install-box` requires `--box` and optionally accepts `--kit`, `--template`, `--player`, `--sim`, and `--server`. Use `python scripts/tester_kit.py --help` for the current full argument spelling.

## Cleanroom `--no-fork` beta kit

`python scripts/tester_kit.py build --no-fork` builds a self-contained cleanroom friend kit with **zero EA binaries, gameplay assemblies, or EA-derived fork packages**:

- `sims3online_launcher.exe` — local browser UI (`http://127.0.0.1:38420`) and CLI for preflight checks, hosting, joining, and Milestone 1 join-token management.
- `client/` — self-contained `SimsOnline.Client.exe`.
- `server/` — self-contained `SimsOnline.DedicatedServer.exe`.
- `mods/Packages/SimsOnlineServerHostMod.package`, `mods/Packages/zz-SimsOnlineNoIntro.package`, `mods/Resource.cfg`, and `game-bin/SimLink.asi` (plus optional `game-bin/wininet.dll`).
- `BETA-README.md` — generated Milestone 1 quickstart covering hosting and joining with `SIMSONLINE_JOIN_TOKEN` / `--tokens-file`, refusal codes, cleartext post-handshake security scope, and `uninstall.ps1` rollback.

Whenever `--no-fork` or `--fork-builder` omits the fork package, `build` automatically runs `ea_check` before zipping and aborts if any `ea-derived` entry, game assembly, extra DBPF package, or proprietary guard violation is present.

## Provenance and verification

A kit manifest records a hash and byte size for each file, together with provenance information (`ours`, `generated`, `third-party`, or `ea-derived`). `verify` detects missing, changed, and extra files. `check` additionally runs `ea_check` to verify the kit holds no EA-derived files, game script assemblies, stray DBPF packages, or leaked secrets. These checks do not establish redistribution permission for third-party software or game-reference material.

The default build (without `--no-fork` or `--fork-builder`) includes the host's gameplay fork package, which is game-derived and for local host proof only. `--no-fork` ships only cleanroom components; `--fork-builder` substitutes a local builder path instead, requiring the recipient to use their own legally acquired Sims 3 game inputs. Do not distribute a kit until the legal and third-party dependency review is complete.

## Host-side proof

`install-box` is a Windows/Sandboxie validation step; it needs a prepared box and profile. It does not create that isolated environment automatically. The installer checks the kit manifest before copying files. Use the same `verify`/`check` commands again after any packaging change.

## Recovery and compatibility limits

The shipped player instructions (`tools/tester_kit/README.md`) cover the required game
hash, private-network-only join, explicit wire selection, recovery and diagnostic review.
The installer and local fork builder share `install-record.ps1`: original files are kept
beside their targets as `*.simsonline-backup`, and `installed.json` is atomically replaced
before each live file copy. Recovery scripts are installed before the first game/profile
change. Updates retain the first original, including when a previously identical file is
replaced by a newer build. Uninstall preflights every required backup before changing files
and journals completed recovery so it can be retried after a failure.

These are per-file recovery guarantees, not a transaction over the entire installation
or protection against concurrent installers, manual profile edits, power loss or disk failure.
Use one installer at a time and preserve the record and backups if it stops.
`uninstall.ps1 -KeepInstall` retains the controller and logs for inspection; saves and
set-aside script caches remain in the game profile.

The optional `-Wire line` path checks public-protocol/environment declarations, not the
complete mod/SimLink/fork build set. The default JSON path has no early build-set handshake.
Match the kit manifest to the running host manually before a selected private test; neither
connection success nor passing packaging tests establishes second-machine acceptance.
The join script does not persist wire mode, so pass `-Wire line` for every line-mode join.

Run the isolated packaging/recovery and line-decoder checks with:

```powershell
python -m unittest scripts.tester_kit_test tools.tester_kit.wire_test
```

Recovery cases exercise Windows PowerShell 5.1 and PowerShell 7 when installed, using
temporary fake game/profile files only. They do not launch the game, build a fork or
prove a real installation or network join.

## Safety boundaries

- Do not use a valuable personal save or profile as the test target.
- Do not include game files, saves, join tokens, credentials, or telemetry DSNs.
- Keep bridge-admin endpoints local to the host; a remote player uses the client session endpoint only.
- Keep the installed package and generated archive outside Git unless release authorization and provenance are clear.

## Related pages

[Private testing](private-beta.md) | [Release packaging](release-packaging.md) | [Prerequisites](prerequisites.md)

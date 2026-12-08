# Security

Sims3Online is experimental development software. Use it only on systems and networks you trust.

## Network limitations

The public client/server protocol supports opt-in **Milestone 1 join-token authentication**
(HMAC-SHA-256 challenge-response, handshake timeouts, per-IP rate limits, pending-connection caps,
and IP/CIDR allowlists and denylists). The raw join token is never transmitted over the network,
and the launcher forwards it to child processes strictly via `SIMSONLINE_JOIN_TOKEN`.

**Post-handshake gameplay traffic is still cleartext TCP** (no transport encryption yet; TLS 1.3
or Noise transport encryption is planned for Milestone 2 in
[protocol authentication and encryption](design/protocol-auth-and-encryption.md)). By default the
host controller listens on loopback without authentication enabled. For non-loopback play, enable
join-token authentication and run over a private VPN (such as Tailscale) or trusted LAN; do not
forward unencrypted ports to the open internet or accept connections from untrusted networks.

Local game-controller interfaces (the host bridge, SimLink rings, and loopback admin/bridge-control
listeners) are intended for local host use only and must never be exposed outside the host machine.
Do not use Sims3Online with saves or data that must be protected from untrusted users.

## Operator join-token hygiene (Milestone 1)

- Generate at least 16 URL-safe random characters per invite (prefer 24–32 random characters from
  an OS CSPRNG). Never reuse personal passwords.
- Prefer `SIMSONLINE_JOIN_TOKEN`, `--join-token-file`, or `--join-tokens-file` over passing
  `--join-token` on a command line so tokens do not appear in shell history or process lists.
- Issue one token per invited player in a `--join-tokens-file` so you can rotate or revoke one
  friend's access by atomically replacing the file without restarting the server or kicking other
  players.
- Never paste tokens into issue trackers, chat logs, screenshots, or support archives.

## Game ownership and distribution

Users must obtain and install The Sims 3 themselves. Do not distribute game executables,
assemblies, saves, packages, decompiled game source, or other EA/Maxis content with Sims3Online.
The repository's own source is licensed under the
[MIT License](https://github.com/ObsidianNetwork/Sims3Online/blob/main/LICENSE).

## Reporting a vulnerability

Please do not post security vulnerabilities in public issues or discussions. Report them privately through a
[GitHub Security Advisory](https://github.com/ObsidianNetwork/Sims3Online/security/advisories/new)
or email [security@obsidiannetwork.au](mailto:security@obsidiannetwork.au), which is monitored.

Include the impact and enough information to reproduce the issue safely. Do not include game
files, saves, credentials, or personal data in a report.

Sims3Online is an independent project and is not affiliated with, endorsed by, or sponsored by
Electronic Arts or Maxis. The Sims and The Sims 3 are trademarks of Electronic Arts Inc.

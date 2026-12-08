# Design proposal: protocol authentication and encryption

**Status: Milestone 1 implemented; Milestone 2 remains a proposal.** Milestone 1 join-token
authentication, pre-auth bounds, CIDR allow/deny filtering, closed refusal tokens, launcher/client/server
env-var wiring, and `--no-fork` cleanroom friend-kit verification are implemented behind opt-in server
settings (off by default on loopback so local development flows stay byte-identical). Post-handshake
traffic remains **cleartext TCP** until Milestone 2 lands ([security](../security.md)). This page
documents both the implemented Milestone 1 contract and the Milestone 2 design for hardened open
public servers.

Scope: the **public client-to-server channel** only (line-v1 over TCP; the JSON oracle is a
development tool and stays loopback-only). The controller-to-game bridge, the SimLink rings and
the admin/bridge-control listeners are local interfaces and are out of scope; they must stay on
loopback in every milestone. See [decision-transport](decision-transport.md) for why networking
lives outside the game process and [wire formats](../protocol-reference/wire-formats.md) for the
channel map.

## What exists today

| Fact | Where it is documented |
|---|---|
| Every line-v1 connection starts with `HELLO|<version>|<caps>`; the server accepts versions from `PUBLIC_PROTOCOL_MIN_VERSION` to `PUBLIC_PROTOCOL_VERSION` and replies `WELCOME` or `ERR|0|hello_rejected|HELLO|<hex detail>` and closes | [handshake and resume](../protocol-reference/handshake-and-resume.md), `SimsOnline.Protocol/PublicLineCodecV1.cs` |
| `caps` is an ordered `key=value` list (`ring`, `wfs`, `role`, `resume`, `resume_token`) | same |
| A reconnect lease is a 128-bit random `resume_token` sent in `HELLO` in the clear | same |
| Commands carry a `playerId`; a mismatch with the joined connection is `WrongPlayer`, and a newer connection for the same player is `Superseded` | [errors and refusals](../protocol-reference/errors-and-refusals.md) |
| Line content is capped at 4 MiB; an assembled bulk at 256 MiB; the replay ring at 64 MiB per client | [transport limits](../protocol-reference/transport-limits.md) |
| The server re-validates a client's captured intent and never trusts the client-side filter | [capture input pipeline](../presentation/capture-input-pipeline.md) |

The existing `resume_token` shows the shape of a bearer secret on this protocol, and also its
weakness: anyone who reads one `HELLO` from the wire can take over that lease.

## Threat model

| # | Adversary | Capability | Milestone that addresses it |
|---|---|---|---|
| T1 | Drive-by scanner | Connects to an exposed port, sends junk or oversized lines, holds sockets open | 1 |
| T2 | Unauthorized player | Connects with a valid-looking client but no invitation | 1 |
| T3 | Version-skewed client | Honest client of another build; must be refused clearly, not crash the session | 1 |
| T4 | Passive network observer | Reads traffic on the path; replays a captured handshake or steals a token or resume token | 1 (handshake replay), 2 (everything else) |
| T5 | Active man in the middle | Modifies or injects frames, hijacks an established session | 2 |
| T6 | Authenticated malicious client | Valid credentials, hand-crafted commands, exhaustion attempts, impersonating another player's Sim | 1 (basic), 2 (full) |
| T7 | Malicious or compromised relay or directory | Reads or alters relayed traffic, lies about a server's identity | 2 |

Non-goals for both milestones: protecting the game's simulation from cheats beyond what server
authority already provides (the client is a display, see [principles](principles.md)); DRM or
proof that a client owns a copy of the game; anonymity from the server operator; hiding that a
server exists.

## Milestone 1: public `--no-fork` beta

The beta runs the stock-game configuration (the mod plus SimLink, without the gameplay fork), for
players the operator knows. The goal is **access control and a clean failure surface**, not
confidentiality. Milestone 1 is honest about this: the stream after the handshake is still
cleartext, so it is safe on a private network, a VPN or a tunnel the operator provides, and
acceptable for a small invite-only beta on the open internet only because no secret crosses the
wire (below). It is not safe for secrets or for players who must not be impersonated by an active
attacker on the path.

### 1. Join-token authentication

An operator issues one **join token** per invited player: 128 bits from the operating system's
random source, shown to the operator once. The server never stores the token itself, only a
derived verification key and the token's policy record:

| Field | Meaning |
|---|---|
| `token_id` | Public random 64-bit handle the client sends so the server finds the record without scanning |
| `verify_key` | `HKDF-SHA-256(token, "verify")`. The token is high-entropy, so no slow password hash is needed. A stolen file lets an attacker impersonate that token's holder, so the file is as sensitive as the tokens. |
| `player_slot` | The player id this token may join as. **The server takes identity from this record, never from the `playerId` in a command.** |
| `roles` | Subset of `client`, `client2`, `client3` that the token may request |
| `expires_utc`, `max_sessions` | Optional expiry and concurrent-session cap |
| `label` | Operator note for logs; never sent to clients |

Tokens live in a file the server reloads by atomic replacement (the same editing model as the
sync policy (`rust/simlink_headless_server/SYNC_POLICY.md`)), so revoking a token needs no
restart. Plaintext tokens never appear in logs, state files, bridge recordings or error replies.

**Handshake.** The token is not sent. The client proves knowledge of it with a server-chosen
challenge, so a captured handshake cannot be replayed and a passive observer never sees the
secret:

```text
C> HELLO|2|ring=1,wfs=1,role=client,auth=hmac1
S> CHALLENGE|2|<32 hex-encoded random bytes>
C> AUTH|<token id>|<hex HMAC-SHA-256(token, "simsonline-auth-v1" | nonce | version | caps)>
S> WELCOME|2|<epoch>|<server caps>        (or ERR|0|hello_rejected|HELLO|<hex detail>)
```

- `CHALLENGE` and `AUTH` are two new pre-`WELCOME` frames. A server that requires auth sends
  `CHALLENGE` to any `HELLO` that offers `auth=hmac1`, and refuses `HELLO` without it with
  `auth_required`. A server with auth disabled keeps today's behaviour byte for byte.
- The HMAC key is `verify_key`, which the client derives from its token with the same HKDF
  call, so the server never holds the raw token.
- The HMAC covers the HELLO version and caps, so an attacker cannot downgrade the role or version
  after the fact. It does **not** bind later frames; that is milestone 2.
- Comparison is constant time. Unknown token id, wrong HMAC, expired token and revoked token all
  produce the same `auth_failed` reply after the same delay, so a scanner cannot enumerate valid
  ids.
- A `resume_token` is a second bearer secret in `HELLO`. In milestone 1 a resume attempt must also
  complete the `AUTH` step for the same token record that created the lease; a lease is never
  resumable by a different token.

### 2. Rate limits, allowlist and pre-authentication bounds

A scanner must not be able to cost the server more than a few bytes of memory per connection.
All numbers below are starting proposals to be tuned from measurement; each must be a named,
operator-visible setting rather than a hidden constant.

| Control | Proposal |
|---|---|
| Pre-auth line cap | 4 KiB for `HELLO`, `AUTH` (the 4 MiB cap applies only after `WELCOME`) |
| Handshake deadline | 5 s from accept to `WELCOME`; the socket is closed silently on expiry |
| Pending (unauthenticated) connections | Global cap (for example 64) and per-address cap (for example 4); excess accepts are closed without a reply |
| Per-address attempt rate | Token bucket on failed handshakes with exponential backoff per address; a bounded table with eviction so the limiter itself cannot be exhausted |
| Address allowlist / denylist | CIDR lists, checked at accept before any bytes are read; empty allowlist means "any" |
| Connected clients | Hard cap; the first refused client over the cap gets `server_full` |
| Post-auth command rate | Per-connection token bucket per verb class (motion, interaction, bulk, other); sustained overrun closes the connection with a refusal, not silently |
| Write stall | A client that does not drain its outbound queue within a deadline is disconnected; one slow client never blocks a broadcast |

Rate-limit state is per address, so shared NAT addresses need an operator override. Address-based
controls are a convenience layer; the token is the authority.

### 3. Protocol version validation

The server already rejects versions outside `[MIN, CURRENT]`. Milestone 1 makes the result usable:

- Refuse before authentication when the version is out of range, so an old client learns the
  reason without holding a token exchange open.
- Put the supported range in the rejection so the client can say what to do. The rejection
  `hexText` is a UTF-8 detail token today; allow an optional suffix of `key=value` pairs after
  the token (`version_unsupported;min=1;max=2`). Clients that do not know the suffix still read the
  leading token, so this is additive.
- Treat capabilities the same way: an unknown `caps` key from a newer client is ignored (as the
  server capability list is), but a **required** capability that is missing keeps its current
  refusal (`MissingSimlinkRing`, `MissingWorldFromServer`).
- The version and the auth scheme are independent. A new scheme name (`auth=hmac1`, later
  `auth=...`) is a new capability value, not a protocol-version bump, and the server lists the
  schemes it accepts in its refusal so a client can pick another.

### 4. Clean client rejection

Every refusal is one `ERR|0|hello_rejected|HELLO|<hex detail>` followed by a close, with a
closed set of detail tokens added to the existing five (`version_unsupported`, `json_hello`,
`legacy_sidecar_hello`, `MissingSimlinkRing`, `MissingWorldFromServer`):

| Detail token | Client message (proposed) | Notes |
|---|---|---|
| `auth_required` | "This server needs a join token." | Only sent when the HELLO did not offer auth |
| `auth_failed` | "The join token was not accepted." | One reply for every cause, including expiry and revocation |
| `not_allowed` | "This address may not join." | Allowlist or denylist match; sent after the accept check only if the address policy allows a reply, otherwise a silent close |
| `rate_limited` | "Too many attempts. Try again later." | Carries `retry_after_s` |
| `server_full` | "The server is full." | |
| `version_unsupported` | "Update your client (server accepts versions A to B)." | Carries `min` and `max` |
| `session_in_use` | "This player is already connected." | Token's `max_sessions` reached; distinct from the existing `Superseded` lease takeover, which stays for the same-token reconnect |

Rules: a client never shows raw detail text from the server unmodified in a dialog it cannot
localise; it maps the token to its own message and falls back to a generic one for an unknown
token. A refusal never reveals which part of the credential was wrong. Operators see the precise
cause (token label, address, rule) in a server log line.

### Milestone 1 implementation and operator runbook

Implemented across `SimsOnline.Protocol/JoinTokenAuth.cs`, `DedicatedServer/` (`SessionConfig.cs`,
`Network/ClientListenerServer.cs`, `Network/ConnectionAccessGuard.cs`), `SimsOnline.Client/Program.cs`,
`rust/sims3online_launcher/`, and `scripts/tester_kit.py`:

- **Token derivation and wire handshake:** `HELLO|<version>|...,auth=hmac1` -> `CHALLENGE|<version>|<64-hex-nonce>` -> `AUTH|<16-hex-token-id>|<64-hex-hmac>` -> `WELCOME|<version>|<epoch>|<caps>` (or closed `ERR|0|hello_rejected|HELLO|<hex detail>`). Raw invite tokens never traverse the wire, command-line arguments from the launcher, UI config JSON, or logs; the launcher passes secrets strictly via `SIMSONLINE_JOIN_TOKEN`.
- **Issuing a token:** generate 16–128 URL-safe random characters (`A–Z`, `a–z`, `0–9`, `.`, `_`, `-`, `~`) from an OS CSPRNG. Single-token hosts set `SIMSONLINE_JOIN_TOKEN`; multi-friend hosts store one invite (or pre-derived `token_id:verify_key` verifier line) per line in a file passed via `--join-tokens-file` / `SIMSONLINE_JOIN_TOKENS_FILE` (or launcher `--tokens-file`).
- **Rotating or revoking a token:** write the updated tokens file to a temporary path in the same directory and atomically replace the live `--join-tokens-file`. New connections immediately authenticate against the updated file without restarting the server; revoked tokens fail uniformly with `auth_failed`.
- **Cleanroom beta distribution:** `python scripts/tester_kit.py build --no-fork` bundles `sims3online_launcher.exe`, `client/`, `server/`, the cleanroom host mod, and `BETA-README.md` with zero EA assemblies and enforces `ea_check` automatically.
- **Security boundary reminder:** Milestone 1 protects admission and prevents passive replay of handshakes, **not** post-handshake confidentiality or active MITM tampering. Keep beta play on a private VPN (such as Tailscale) or trusted LAN until Milestone 2 encrypted transport lands ([security](../security.md)).

### Milestone 1 acceptance criteria

- A server with auth disabled is byte-identical to today on the wire; the existing handshake and
  `PublicLineCodecTests` pass unchanged.
- Negative tests: no `AUTH`, wrong HMAC, replayed `AUTH` against a new nonce, expired and revoked
  token, token for another slot trying to claim a different `playerId`, oversized pre-auth line,
  slowloris (byte per second) handshake, more than the pending cap, and a resume with a
  different token.
- A fuzz target over `HELLO`, `CHALLENGE` and `AUTH` decoding that never panics or allocates more
  than the pre-auth cap.
- A documented operator procedure for issuing, rotating and revoking a token, and a warning in
  [security](../security.md) that milestone 1 is not encrypted.

## Milestone 2: hardened open public servers

Goal: a server that anyone can find and join over the internet, with confidentiality,
integrity, server identity and a defensible input boundary. Everything in milestone 1 stays; its
rate limits and pre-auth bounds become the front line.

### 1. Encrypted transport

| Option | For | Against |
|---|---|---|
| **TLS 1.3 over TCP** (recommended first) | Mature libraries in the Rust front door and in .NET; standard tooling; exporters for channel binding; the existing line framing is unchanged inside the stream | Needs a server identity story for operators without a domain name |
| Noise (for example a pattern with a static server key and an authenticated client key) over TCP | Small, no certificate authority, natural pinned-key identity, simple to audit | Less tooling and fewer maintained libraries; more of the protocol is ours to get right |
| QUIC (TLS 1.3 built in) | Stream multiplexing, no head-of-line blocking between bulk and motion, connection migration | The current protocol is a single ordered stream with bulk chunks; gains need a framing change; UDP reachability and library maturity on the client runtime |

**Recommendation:** TLS 1.3 only (no earlier versions, no renegotiation, no compression), carrying
line-v1 unchanged inside the stream, so the handshake, resume, replay ring and refusal vocabulary
stay valid. Re-evaluate QUIC after measuring whether bulk transfer and motion contend on one TCP
stream. Before committing to TLS on the client side, confirm the client runtime's TLS 1.3 support
and its certificate-validation callbacks; if it falls short, Noise is the fallback and the rest
of this design is unaffected.

**Server identity.** Hobbyist operators will often have no domain name, so identity is a
**pinned public-key hash** (SPKI SHA-256) that the client learns from an invite link or the server
browser listing and compares on every connection. An operator with a real certificate may use the
normal chain instead. A key change is a loud client error, never a silent accept (no
trust-on-first-use dialog that users click through).

**Client identity.** The join token remains for invite-only servers. For open servers each client
holds a locally generated signing key; the server records its public key on first join and uses
it as the stable account (no password, nothing for the server to leak). The `AUTH` frame keeps its
shape but its proof is bound to the TLS session through the exporter value, so a proof captured in
one session cannot be used in another and a relay that terminates TLS is detected (T5, T7).

**Resume.** `resume_token` moves inside TLS and is additionally bound to the client key, so a
leaked token alone cannot take over a lease.

### 2. Server browser and relay

Three roles, each with the least authority it needs:

| Role | Does | Must never |
|---|---|---|
| **Directory** | Stores signed listings (name, endpoint, accepted version range, player count, key fingerprint, flags such as "invite only") and serves a list to clients | Hold tokens, see gameplay traffic, or vouch for a server's key without that server's signature |
| **Server** | Signs its own listing with its identity key and sends a heartbeat; opens the real session endpoint | Trust the directory's claims about a client |
| **Relay** (optional, for servers behind NAT) | Accepts an outbound connection from the server, accepts client connections to a rendezvous id, forwards bytes | Terminate or inspect the session TLS; the stream is end to end between client and server |

- A listing is a statement signed by the server's identity key with a short expiry; a directory
  that is compromised can hide or drop servers, but cannot redirect a client to an attacker, since
  the client checks the pinned key hash in the listing against the key presented in the session.
- Listing abuse controls: per-key and per-address registration limits, a proof that the endpoint
  is reachable (the directory connects back and completes the handshake), expiry on missed
  heartbeats, and operator-requested delisting.
- The relay is a byte forwarder with per-connection and per-server bandwidth caps, a cap on
  concurrent rendezvous per server, and the same pre-auth bounds as a server. Because the session
  is end-to-end encrypted, relay compromise is a denial-of-service and metadata risk, not a
  content risk (T7).
- The directory and relay are separate services from the game server and share no code path with
  the simulation or the bridge. They are not required for a LAN or direct-address server, which
  keeps working from an address and key fingerprint alone.

### 3. Zero-trust input checks

Once strangers can connect, **every field of every client message is attacker-controlled**.
Authentication says who sent it, not that it is sane. The rules below are enforced at the front
door (decode and bounds) and at the session (ownership and state), both before the host bridge is
called, and each needs a negative test.

| Layer | Rule |
|---|---|
| Identity | The player id comes from the authenticated session. A `playerId` in a command is a cross-check only; any mismatch is `WrongPlayer` and counts toward the abuse budget. |
| Ownership | A command naming a Sim, object or lot is valid only if the session's claim covers it. Ids are never trusted to exist; resolve them in server state and refuse unknown ones with the same reply as unowned ones, so ids cannot be probed. |
| Scope | A client may name only objects inside the scope the server publishes to it (see [scope and interest](../architecture-deep-dive/scope-interest-lod-dormancy.md)). |
| Numbers | Reject non-finite floats, out-of-range coordinates (inside the lot or world bounds), negative or oversized counts, and ids that do not fit the type. No arithmetic on a client number before a bound check. |
| Strings | Strict UTF-8, per-field length caps, and normalisation for display names (no control characters, bidirectional overrides or look-alike whitespace); no client string reaches a file path, a log format string or the game's script layer. |
| Interactions | Only interaction keys on an explicit allowlist, each with a typed parameter record and server-side reconstruction; never a display string or reflection output ([capture input pipeline](../presentation/capture-input-pipeline.md)). |
| Bulk | Client-to-server bulk is off by default and, where a feature needs it, capped per feature (a few KiB to MiB), not by the receiver's 256 MiB default; in-flight bulks and pending events keep their small per-connection caps. |
| Rates and budgets | Per-verb token buckets; queue-depth caps per player; a per-connection error budget (repeated refusals disconnect); cost-weighted limits for expensive verbs (world requests, snapshots). |
| Replay and duplicates | Command-id window per connection (exists); a duplicate returns the cached reply and never repeats the effect. |
| Memory | A server-wide ceiling on replay-ring bytes across all clients (the per-client cap multiplied by many clients is not a bound); a stalled client is dropped before it can pin the ring. |
| Decoding | The positional line codec stays strict: reject on first malformed field, never best-effort parse; keep a fuzz corpus per message kind and run it in CI. |
| Outputs | Errors to clients are fixed tokens, never exception text, paths or object dumps. |

### 4. Operations

- Key and token lifecycle: rotation, revocation list distribution, and what a client does when a
  pinned key changes legitimately (the operator publishes a signed key-rollover statement that
  chains the old key to the new one).
- Logging: connection, handshake outcome and refusal reasons with address and token label,
  rate-limit hits, and ownership refusals, never secrets or full payloads. Bridge recordings and
  state files must stay out of public reach because they can contain game state.
- Admin and bridge-control listeners: loopback only, enforced in code, not by documentation.
- Dependency posture: pin and audit the TLS library; subscribe to its advisories; test against a
  malformed-handshake corpus.

### Milestone 2 acceptance

- A passive capture of a full session contains no readable gameplay, no token and no resume token.
- An active attacker that alters or injects a frame ends the session; a proof captured from one
  session fails in another.
- A client refuses a server whose key differs from the listing, with a distinct error.
- The negative test list in the zero-trust table passes, including fuzzing of every client
  message kind with a bounded memory and time budget.
- A directory outage does not stop direct-address joins, and a relay that is made hostile in a
  test cannot read or alter session contents.

## Sequencing and open questions

1. Milestone 1 first, behind a server setting that is off by default so the existing development
   flows are unchanged. Land the rejection vocabulary and pre-auth bounds before the HMAC step;
   they are useful alone.
2. Pick the transport (TLS 1.3 recommended) after checking client-runtime support, then land
   server identity and `AUTH` channel binding together; do not ship encryption with the
   milestone 1 bearer-token scheme as the only proof.
3. Directory and relay are independent services and can follow once direct encrypted joins work.

Open questions: whether the beta needs per-token role limits beyond `client`, `client2`,
`client3`; whether the open-server account key should be optional (anonymous guests with tighter
limits) or required; the right default caps once connection and memory costs are measured; and
whether QUIC is worth the framing change.

Related pages: [handshake and resume](../protocol-reference/handshake-and-resume.md),
[errors and refusals](../protocol-reference/errors-and-refusals.md),
[transport limits](../protocol-reference/transport-limits.md),
[security](../security.md), [decision-transport](decision-transport.md),
[headless camera disconnect](headless-camera-disconnect.md).

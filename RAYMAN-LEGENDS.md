# Rayman Legends (Wii U)

Online backend: **Quazal RendezVous 2.5, PRUDP v0**, with a **numeric-id RMC**
layer on top (unlike Watch Dogs' QRV, which uses named/string protocols).
Same SDK family as other Quazal/NEX titles in this wiki, but its own PRUDP
dialect and its own set of RMC protocols.

Two separate PRUDP servers exist for this title:
- the **game** itself, on its own UDP port (default `30201`)
- the **Uplay app** (`UplayBrowser`, title id `0005000010 11b700`), a
  *separate* executable with its *own* RendezVous endpoint (default UDP
  port `29601`) - same account/Privileges/UplayWin handlers as the game,
  plus a couple of app-specific ones (its SDK numbers locale lookup as
  proto 39 method 2 where the game uses proto 35 method 1)

## Transport: PRUDP v0 (Quazal dialect)

Packet layout:
```
src u8 | dst u8 | type+flags | session u8 | signature u32 | seq u16
  | connsig u32 (SYN/CONNECT only)
  | fragment u8 (DATA only)
  | size u16 (only if HAS_SIZE flag set)
  | payload
  | checksum (1 or 4 bytes)
```

- **type/flags byte width** and **checksum size** are not fixed by any
  spec - they're *detected from the console's own first packets* and then
  mirrored for the rest of the connection. Observed on real hardware (Wii
  U, 2026-09-24): 1-byte type/flags, 4-byte checksum, checksum seed
  `0xd1b310ee` for stream 3.
- **Checksum (4-byte form)**: `seed + sum of little-endian u32 words (+
  tail bytes shifted)`, the seed itself solved from the very first SYN the
  console sends and then reused.
- **Checksum (1-byte form, fallback/other dialects)**: a keyed byte-sum or
  word-sum; several known keys are tried (`wmG82823Ek9f`, `CD&ML`, empty)
  and whichever stays consistent across packets wins.
- Types: `SYN`(0) / `CONNECT`(1) / `DATA`(2) / `DISCONNECT`(3) / `PING`(4).
  Flags: `ACK`(1) / `RELIABLE`(2) / `NEED_ACK`(4) / `HAS_SIZE`(8).
- Cemu opens several logical connections from the same UDP port; they're
  told apart by the server-assigned connection **signature**, not just the
  socket address.
- Reliable DATA packets are reordered/reassembled by sequence number;
  unreliable ones are delivered immediately.

### DATA payload decoding

The actual RMC bytes inside a DATA packet can be wrapped in up to two
extra layers, and which combination applies is **auto-detected per
message** (not fixed for the whole connection):

1. **RC4**, re-keyed fresh with the literal key `"CD&ML"` for *every
   individual message* - not a continuing stream cipher across the
   connection. (Confirmed on hardware: a persistent per-connection RC4
   state decoded the very first message fine but turned every later one
   to noise.)
2. **zlib compression**, prefixed by a single ratio byte (`0` = not
   compressed, read a byte further on; non-zero = `zlib.inflate` the
   rest). Small messages often skip this even when the connection's first
   (large) message used it.
3. A **u32 size prefix** per RMC message - one PRUDP payload can carry
   several size-prefixed RMC calls back to back (the game batches calls).

A multi-fragment message (seen from Rayman Legends itself) is special:
each *fragment* is independently `[compression byte][zlib]`-wrapped and
RC4-keyed on its own, then the decoded fragments are concatenated - not
one RC4/zlib pass over the whole reassembled message.

## RMC (Remote Method Call) format

```
request  = u8 (protocol id | 0x80) | u32 callId | u32 methodId | params
response = u8 protocol id | u8 1 | u32 callId | u32 (methodId | 0x8000) | outputs
         | outputs start with the qresult (u32 0x00010001 = OK, 0x80010002 = NOT_IMPLEMENTED)
error    = u8 protocol id | u8 0 | u32 errorCode | u32 callId
extended = protocol id byte is 0x7f, real (u16) protocol id follows before callId/methodId
```

The exact response header shape is apparently not fully pinned down -
the reference implementation cycles through **5 header variants** per
response (and an environment override to pin one) while watching what the
client does next, which is itself evidence that the *request* side of the
protocol (and most method layouts) come straight from the game's own DDL
metadata blob embedded in the RPX, but the *response envelope* needed
live experimentation against real hardware to nail down.

Known hard requirement: the `RVConnectionData.url` the login response
hands back for the *secure* connection must be **byte-identical** to the
URL the client would have built for itself (`prudp:/address=...;port=...;
stream=3;sid=1;type=2`, in that exact field order) - otherwise the
client's `ProcessLoginResult` treats the mismatch as a redirect and
reconnects-and-relogs forever instead of proceeding.

## Protocols / services

| id | name | status |
|---|---|---|
| 0x10 (16) | TicketGrantingProtocol | login, registration |
| 29 | UbiAccountManagement | account profile |
| 35 | Privileges | content-unlock grants |
| 36 | Tracking | telemetry, ack-only |
| 49 | UplayWin | Uplay actions/rewards/points |
| 200 (0xc8, extended id) | OLSStorage | the actual Challenges/leaderboard backend |
| 72 | *unidentified* | guessed friends-list related |
| 39 | *(Uplay app only)* | locale-dependent entry point, mirrors proto 35 method 1 |

### TicketGrantingProtocol (16)

- **method 8 `LoginWithTokenCafe(strNintendoToken)`** - the actual login
  call. Output layout (from the RPX's own DDL): `qresult, pidPrincipal
  u32, RVConnectionData{url, list<u8>, url}, strReturnMsg`. The exact
  byte-for-byte shape of that output is still being brute-forced across 5
  candidate variants (see above) - what's fixed is that `pidPrincipal`
  comes from a stable **Protarium Uplay account** (see below), not a
  value invented per login.
- **method 6 `Register(vecMyURLs: list<StationURL>)`** - the client's own
  post-login URL registration; the server just acks with a fabricated
  connection id and echoes the first URL back.
- **method 4** - a second, per-service login path (`serviceName, key`
  params) that reuses the same output shape as `LoginWithTokenCafe`.

### Tracking (36)

Pure telemetry sink - methods 1-8 are all acknowledged with `OK`, method
4 (`GetConfiguration`) additionally returns an empty `list<string>`.
Nothing here affects gameplay; it exists purely so the client stops
complaining.

### Privileges (35)

**method 1 `GetPrivileges(locale)`** returns a `map<u32 id, Privilege>` -
this is how the client's `UnlockModule` checks whether content (extra
costumes, etc.) is unlocked. The server currently just grants **every**
id from 1 to a configurable ceiling (`PRIV_MAX`, default 2500) as a brute
-force way to discover which ids actually correspond to real unlocks by
watching what changes in-game.

### UbiAccountManagement (29)

**method 3 `GetAccount`** returns a full `UbiAccount` structure (ubi
account id, username, password placeholder, status flags, email, date of
birth, gender/country/opt-in flags, first/last name, preferred language,
external accounts, `exists` bool) - field order taken directly from the
RPX's DDL. Backed by the same Protarium Uplay account as the login.

### UplayWin (49)

The Uplay achievements/points system, entirely backed by the **Protarium
Uplay account store** (see below), not Ubisoft's real service:

- methods 1/2 (`GetActions`/`GetActionsCompleted`) - paged lists of
  `UplayAction{code, name, description, value, gameCode, platforms}`
- methods 3/4 - just the counts for the same two lists
- methods 5/6 (`GetRewards`/`GetRewardsPurchased`) - still **stubbed
  empty**; the real `UplayRewardPlatform` output layout isn't confirmed,
  and costume unlocks are handled through Privileges instead
- method 7 `UplayWelcome(culture, platform, game)`
- method 8 `SetActionCompleted(code, culture, platform, game)` - awards
  the action's points exactly once per account
- method 9 `SetActionsCompleted(codes[], culture, platform, game)` - the
  batch form
- method 10 `GetUserToken`, method 11
  `GetVirtualCurrencyUserBalance(platform)` (returns the account's
  points), method 12 `GetSectionsByKey` (always empty)

The 4 action codes the game reports on its own (`"1"`-`"4"`) have an
**unknown real meaning** - they're stored with neutral placeholder names
(`uplay_actions.json`) until identified from in-game behaviour.

### OLSStorage (200 / 0xc8) - the real gameplay backend

This is where the actual Challenges feature lives: daily/weekly runs,
leaderboards, player profiles, medals. Method numbering and most output
field layouts come from the DDL blob embedded in the RPX:

1. `LoadVersion` - the client checks for version `0x5b` (91) specifically
2. `SaveLocale(locale, name)` - also used to capture/update the player's
   display name
3. `SaveProfile(...)` - persists level, currency, costume id, medal
   counts (bronze/silver/gold/diamond), total run distance, kills/jumps/
   deaths - everything `LoadIDCard` later reports back
4. `LoadIDCard(pid)` - returns a rich profile: name, country, costume,
   challenges played, all 4 medal counts, a **computed rank** (vs every
   other known profile) for medals/distance/currency/deaths/jumps/kills,
   plus 4 still-unconfirmed daily/weekly/expert stat slots
5. `QueryFriendProfiles`, 6 `QueryUbisoftProfiles`, 7 `CreateMessage`, 8
   `QueryMessage` - stubbed as empty lists/no-ops (layouts unknown)
9. `QueryLeaderboard(id)` - full row list for one leaderboard, sorted
   (ascending for the "time" boards, descending for score boards), plus
   graduation/envelope placeholders and a `unit` field
10. `QuerySmartSelection(id)` - ghost/tomb data for runs; stubbed empty
    (no ghost recording implemented)
11. `SaveScore(id, objective_reached, score, tomb xyz, costume)` - only
    overwrites the stored best when the new score is actually better
    (further for distance boards, shorter time for time boards); returns
    how many of the 4 medal thresholds were cleared
12. `SaveScoreInvasion`, 13 `SaveGhost` - accepted, not persisted
14. `QueryCompetitionsInfos` - the list that drives the hub's "N minutes
    left" banners for every active competition at once
15. `QueryCompetitionsHistory` - stubbed empty
16. `QueryCompetitionOfTheDay(id)` - full detail for one competition:
    message, seed (the client procedurally builds the actual track from
    this, since the server never ships real level/brick data), objective/
    limit/medal thresholds, remaining time, and a top-10 leaderboard slice
17. `SaveLevelProgression` - accepted, not parsed

**Daily/weekly competitions** are generated deterministically from a
seed derived from the current period (reset at midnight Europe/Paris) by
a separate `comp` module - ids `0`-`3` are daily / weekly / daily-expert /
weekly-expert, ids `>= 30000` are the free-fall weekly challenges (ranked
by time; everything else defaults to a configurable "unit" meant for the
4 fixed-distance medal-tier boards).

All of this is persisted to a flat JSON store (`ols_store.json`):
per-leaderboard scores keyed by player id, and per-player profiles.

### Protocol 72 - unidentified

The hub sends method 2 with a batch of ~100 id strings, and clicking a
leaderboard entry's profile sends method 3 with `[pid, 1]`. Real purpose
unknown (best guess: friends-list / profile-card related) - answered with
empty lists rather than `NOT_IMPLEMENTED`, since the latter was observed
to trigger a visible Ubisoft error popup in-game.

## Protarium Uplay accounts

Rayman Legends' Uplay identity is **not** Ubisoft's real service - it's a
small Protarium-side account system:

- One account per real Wii U user. The key is derived from the **first 4
  bytes of the login token** (an NNAS-style token whose signature is
  *not* verified here) - stable across repeated logins from the same
  console/user even though the rest of the token changes every time.
- An account tracks: a stable principal id (`pid`), a fabricated Ubisoft
  account id/username/email, lifetime points, and which action codes have
  already been completed (so repeating an action never double-awards
  points).
- Display name updates come from `OLSStorage.SaveLocale`, not from the
  Uplay/account protocols themselves.
- Persisted to `uplay_store.json`; the action catalogue itself lives in
  `uplay_actions.json` (seeded with 4 neutral placeholder entries on
  first run, meant to be hand-edited once the real codes are identified).

## Service discovery

An optional built-in HTTP endpoint can stand in for Ubisoft's
`OnlineConfigService`: given an `onlineConfigID` query parameter, it maps
the title's known config ids (Rayman Legends vs the Uplay app) to the
right UDP port and returns a `SandboxUrlWIIU` pointing the client at this
server's `prudp://` address. In production this role is normally played
by a reverse proxy (e.g. Caddy) in front of this port instead.

## Open / unconfirmed points

- The exact `LoginWithTokenCafe` response byte layout (5 candidate
  variants still being tried) and the exact response-header shape (5
  variants cycled per reply) are both still experimental, not settled.
- `Privileges.GetPrivileges`'s real id-to-content mapping is unknown -
  currently brute-forced by granting a wide id range and observing what
  unlocks in-game.
- The 4 Uplay action codes' real meaning is unknown.
- Several `OLSStorage` methods (`QueryFriendProfiles`, `QueryUbisoftProfiles`,
  `CreateMessage`, `QueryMessage`, `QuerySmartSelection`,
  `QueryCompetitionsHistory`) are stubbed empty - their real output
  layouts were never recovered.
- Protocol 72's real identity/purpose is unknown.

# Need for Speed: Most Wanted U

Need for Speed: Most Wanted U runs on EA's **Blaze** SDK (BlazeSDK 3.19.04.0, codename **Hawaii**, Wii U build `cafe01`) — the same server family used by FIFA 13 on Wii U, not Nintendo's NEX. This page describes the Protarium fork of the NFSMWU server, itself a Wii U port (by Charliebear31) of the PC "nfs13" community server by the sn0wd0wn team.

Unlike the retail PC client, the Wii U client is run through a **Cemu pack / Aroma plugin** that patches it to speak plain TCP with no `ProtoSSL`/stunnel layer. That one patch is what makes a community server possible at all: Redirector and the main Blaze server both listen directly on **TCP 42127**, with no certificate to fight.

## Services and ports

| Port | Protocol | Role |
|---|---|---|
| TCP 42127 | Blaze (TDF) | Redirector *and* main server — same socket serves both |
| TCP 44125 | HTTPS-shaped (plain HTTP) | legacy server-list XML endpoint, unused by the patched client |
| TCP 17501 | HTTP | **Autolog**: friend recommendations, speedwall, playlists, Wii U login HSM calls |
| TCP 17502 | HTTP | QoS coordinator (XML: `/qos/qos`, `/qos/firetype`, `/qos/firewall`) |
| UDP 17502 | raw | QoS bandwidth/latency probe echo |
| UDP 3660-3759 (configurable) | raw | Peer-to-peer race traffic **relay** (see below) |

Every address handed to a client is chosen per-connection (`host_for_peer`): loopback gets `127.0.0.1`, a private/LAN peer gets the server's LAN IP, and anyone else gets the public host/DNS name — so one server binary serves a solo Cemu install, a LAN party and a public community server without reconfiguration.

## Transport and encoding: Blaze TDF

Like FIFA 13, every Blaze message is a 12-byte header (length, component, command, error, message type, msg id) followed by a TDF ("Heat2"/tag-delimited) payload: 3-byte packed tag + 1-byte type, then a type-specific value (varint integer, length-prefixed string/blob, nested struct, typed list, typed map, tagged union, or a self-describing "variable" TDF carrying its own class id). The server's `tdf_dump()` helper decodes any payload generically for logging, which is how most of the undocumented fields below were recovered.

Several structural details are specific to *this* client build, confirmed by disassembling `NFS13.lab.exe` (cited addresses point into that binary):
- `NetworkAddress` lists (`HNET`) are declared as list\<Group\> but each element is actually prefixed with the tagged-union's own discriminator byte — a long-standing Heat encoder quirk the server's TDF skipper special-cases.
- `updateNetworkInfo` requests have no trailing struct terminator on their last field (`NQOS`), unlike every other Blaze message — the parser (`parse_network_info`) has to special-case that.
- Several "void" RPCs (`logout`, `acceptTos`/`acceptLegalDocs`) must get a truly zero-length response payload; a single `0x00` terminator byte is rejected by the client's decoder as a malformed non-empty struct.

## Login: wiiULogin, not the PC auth flow

The PC client table's `login`/`silentLogin`/`expressLogin`/`originLogin` commands exist and are handled, but the patched Wii U client actually calls an auth command **not present in the PC command table at all** — the server detects it by signature: whichever command id first arrives carrying a `TOKN` string field (and isn't a known PC command) is remembered as `wiiULogin` (`WIIU_LOGIN_COMMAND`) for the rest of that run.

`TOKN` carries one of:
- **A Protarium service token** (40+ hex characters, `TOKEN_RE`): the first 8 hex digits are the player id, looked up/created in `PlayerRegistry.get_for_token`, optionally given a friendly name from a local `names.txt` keyed by that id.
- **A Nintendo Network ID** (6-16 chars, `NNID_RE`): one stable profile per NNID (`get_for_token`'s sibling `get_for_nnid`), used when a client authenticates with its real NNID rather than a Protarium token.
- **Nothing usable** (Cemu, by default, returns no NNID at all): the server falls back to one profile per client IP, allocating a new per-IP profile (`ip#2`, `ip#3`, …) whenever an earlier one is still an active session — this is how two Cemu instances on one PC get distinct players.

The ticket itself is never validated — this is explicitly a private/community server, not a verifier of Nintendo's actual account system.

Response: a `ConsoleLoginResponse`-shaped payload (`AGUP`, `NTOS`, `SESS{BUID,FRST,KEY,LLOG,MAIL,PDTL,UID}`, `SPAM`), followed ~50ms later by a `UserSessions::UserAuthenticated` notification (component `0x7802`, notification `0x0008`) — the same two-step "respond, then notify" pattern FIFA 13's server uses, needed because the client's internal state machine processes the RPC callback and the notification in strict order and a tied race causes it to miss its own login.

`getAuthToken` (0x0024) returns that same session key as `AUTH` — the Wii U sends it back to Autolog as `?session=`, tying the HTTP side to the Blaze session.

## Components

| Component id | Name | Role |
|---|---|---|
| `0x0001` | Authentication | login variants, wiiULogin, entitlements, legal docs |
| `0x0004` | GameManager | game creation, matchmaking, rosters, host migration |
| `0x0005` | Redirector | tells the client where to connect (itself, port 42127) |
| `0x0007` | Stats | stat groups, license-plate persistence via the stats view |
| `0x0009` | Util | preAuth/postAuth, client config, QoS config, profanity filter |
| `0x0019` | AssociationLists | friends list (`friendList`) |
| `0x001C` | GameReporting | end-of-race report submission, result notifications |
| `0x7802` | UserSessions | user lookup, network info, extended session data |

### Util: preAuth / postAuth

`preAuth` advertises the component id list the client is allowed to call before login, plus a `QosConfigInfo` describing the local UDP QoS echo endpoint (`BWPS`/ping-site info, `LNP`, `LTPS` map, `SVID`).

`postAuth` is where the real session starts: the response's `PSS`/`TELE`/`TICK`/`UROP` groups disable EA's own telemetry/ticker servers (pointed at `127.0.0.1`, `ANON`/`NOOK` flags set) since there is nothing real to report to, followed immediately by two UserSessions notifications — `UserAdded` and `UserSessionExtendedDataUpdate` — and then `announce_friend_presence`, which cross-introduces the new player and every other already-online player to each other's `UserManager` (mutual `UserAdded` + a friend-list `UpdateListWithMembersRequest`).

### UserSessions: extended data, the Double SP flag and lookupUser

`UserSessionExtendedDataUpdate` carries a `DMAP` (data map) keyed `(statsComponent<<16)|statId`. A handful of ids gate specific client features and must be non-zero or the corresponding feature silently never becomes available:
- id `0x70005`, `0x70008`-`0x7000B`: Limited Edition "Double SP" unlock bits.
- id `0x70004`: **seconds remaining in the current Double SP window**, computed live by `double_sp_seconds_left()` from the server's own clock against a configurable weekly schedule (`NFSMWU_DOUBLE_SP`, default "Friday 18:00 → Monday 00:00"); a background task (`double_sp_watch`) pushes a fresh extended-data update to every online player the moment that window opens or closes.

`lookupUser` (component `0x7802`, command `0x000C`) answers `UserIdentification` queries by id or name. This call matters more than it looks: the Wii U host issues it for every player the server announces via friend/association updates, and an empty/malformed reply is dereferenced as a null user client-side and crashes the game — confirmed by testing with two simultaneous Cemu instances.

### AssociationLists: friends

`getLists` only serves one real list, `friendList` (type 1). The response must echo back the requested list's own `LID{LNM,TYPE}` and an object id (`BOID`) owned by the *authenticated local user* — reusing a hardcoded sample value from an older reference implementation (KME3) left the client waiting forever for a list it considered to belong to someone else. `MEML` (the member vector) must be present even when empty, or the client's `AssociationList` construction never finishes.

### GameManager: the biggest component by far

This is where most of the session-management logic lives — a fairly complete reimplementation of Blaze's GameManager, not just enough to boot into a menu:

- **createGame / joinGame / joinGameByGroup**: allocates a `GameRecord` with capacity, settings, version string, requested attributes, team setup and Xbox-Live-style `XNNC`/`XSES` nonce/session blobs (carried over from the PC game's cross-platform heritage, unused on Wii U but round-tripped faithfully).
- **startMatchmaking / cancelMatchmaking**: `find_matchmaking_game` matches an incoming player into any open matchmaking-flagged game with room; the first player creates the game and waits (`MatchmakingAsyncStatus` notification, event state 6) for a second.
- **NotifyGameSetup**: sent once a game is ready, built per-recipient (`make_game_setup_notification_payload`) so each client's own relay/network addresses are correct for that *specific* recipient (see the relay section below). `effective_topology()` forces full-mesh topology (`0x82`) whenever the client requests the dedicated-server-shaped topology `0x84`, because under `0x84` the host and first joiner are folded into the same ConnApi slot and the host gets rejected with error -3 — a bug discovered by testing, not documented anywhere.
- **Host migration**: `migrateGame` / automatic migration on host disconnect (`detach_session_from_game`) reassigns `host_id`, updates `admins`, and sends `NotifyHostMigrationStart`/`Finished` to the remaining roster — but only when the game's settings flag `0x10` (host-migratable) is set; otherwise the whole game is torn down with the host.
- **updateMeshConnection**: tracks each player pair's P2P connection establishment; once a joining player's mesh connection reaches state 2 ("connected"), the server fires `NotifyPlayerStateChange`(state 4, "active") and `NotifyGameJoinCompleted` to the whole roster.
- **Game browser / list subscriptions** (`getGameListSnapshot`/`getGameListSubscription`, ids `0x64`/`0x65`): clients that subscribe get an initial full snapshot (`GameListUpdate`, `DONE=1`) and then live deltas (`broadcast_game_list_update`) whenever any game's roster, name, settings, capacity or presence changes.
- Per-game fields like name, attributes, settings, team ids and capacity can all be changed live post-creation (`setGameSettings`, `setGameAttributes`, `updateGameName`, `changeGameTeamId`, `setPlayerCapacity`, …), each pushing the matching notification to every current member and to game-browser subscribers.

### GameReporting: end-of-race results

`submitGameReport` / `submitTrustedMidGameReport` / `submitTrustedEndGameReport` (and the "offline" variant used for the speedlist multiplayer event) are acknowledged immediately with an empty response, then followed by a `ResultNotification` (component `0x001C`, notification `0x0072`) broadcast to every member of the reporter's current game. The notification's `DATA` field is a **variable TDF**: it echoes back the request's own `RPRT.GAME` object (whatever class id and body the client itself submitted — e.g. `Online::MultiplayerReport`, class id `0xc4bd435a`), on the theory that the real EA server processed the same report into the same object type and the client decodes its own report shape regardless. This has **not been confirmed against a live capture** — it's inferred from how the client's job-completion flow is structured, not observed.

**License plates** are extracted independently from a `submitOfflineGameReport` whose game type is `"license_plate"` (`parse_license_plate_report`), persisted per-persona (`license_plates.json`), and later served back through `Stats::getStatsByGroupAsync`'s `license_plate` view — the only stat group this server actually stores anything for; every other stat group returns a structurally valid but empty view.

## UDP relay: peer-to-peer race traffic through NAT

Actual race traffic is UDP peer-to-peer on port 3659, which fails across most home NATs for a community server where players aren't all on the same LAN. Rather than requiring port-forwarding on every player's router, the server can relay this traffic itself (`NFSMWU_RELAY=on`, the default once a public host is configured):

For every ordered pair *(to, about)* the server opens one dedicated local UDP port whose job is "about's address, as told to *to*". A packet *to* sends to that port is forwarded on to *about* from the *(about, to)* port, so from *about*'s perspective the packet arrives from exactly the address it was given for *to* — and each side's NAT opens naturally because it already sent the first packet itself. Every `NetworkAddress`/`HNET` field the server ever emits is quietly rewritten to point at the right relay port for the *specific recipient* that message is being built for (`_RELAY_TO` contextvar, `relay_pair_body`), which is why `make_game_setup_notification_payload` builds its payload once per recipient instead of once per game.

## Autolog (HTTP, port 17501)

A large, mostly client-shape-driven mock of EA's Autolog service, serving the JSON models the generated client code expects for each Pagerunner "view model" component: friend recommendations (`autolog_recommends`, `friend_recommends`), the EasyDrive main-map recommendation flag, the Most Wanted leaderboard (`notificationcentre`), top-speedwall times per event id, community/vote speedlist playlists (`playlist`, drawn from a pool of real event ids recovered from the client's own event table and logged via a trace hook), and `onlineProgression` (DLC-vehicle unlock gating against a specific `GameChanger` id, `2115001`).

The Wii U path additionally serves two tiny login-HSM JSON replies (`TimeStampPostLogin`, `OnlinePassKillSwitch`) whose exact shape matters because the client reads them into a fixed 32-byte buffer and, in one case, dereferences a boolean field with no null check — a missing key crashes the client outright. `/rename` lets a player claim a display name for their IP-keyed profile (applied on next login, since the Wii U build has no NNID to key off reliably).

## QoS (HTTP + UDP, port 17502)

A minimal DirtySDK QoS coordinator: the HTTP side answers `/qos/qos`, `/qos/firetype`, `/qos/firewall` with small XML documents describing a single latency/bandwidth probe target; the UDP side (`QosUdpProtocol`) echoes DirtySDK's 20-byte probe header back with the caller's own observed IPv4/port appended, which is how the client learns its externally-visible address (NAT type detection) without any STUN-specific protocol.

## Open / unconfirmed points

This server was built primarily from disassembling `NFS13.lab.exe` and testing against real Cemu/console sessions, and the code itself documents several points as genuinely unresolved rather than papering over them:

- **GameReporting's `ResultNotification.DATA`** echoing the submitted report object verbatim is an inference about client behavior, not something confirmed from a live capture.
- **Most TDF field layouts** (login responses, `PostAuthResponse`, `UserSessionExtendedData`, `ReplicatedGamePlayer`, …) are reconstructed from the client binary's own symbol/field tables, cross-checked against working sessions, but not against an EA server capture — there is no real EA reference implementation available for this title the way there was for FIFA 13.
- **`AssociationLists.getLists`** only ever returns `friendList`; any other list type/name falls back to a generic empty `LMAP`, which has not been exercised by any known client request.
- **Whether the retail client ever requests other GameReporting report classes** beyond `Online::MultiplayerReport` (license plates, bounty, challenges, concours, road rules — all present in `TDF_CLASS_IDS`) through the online path, versus only offline/local scoring, is unconfirmed.

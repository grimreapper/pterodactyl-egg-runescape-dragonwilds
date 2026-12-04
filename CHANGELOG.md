# Changelog

All notable changes to this community egg are documented here.

## 1.2.0 - 2026-12-03

### Fixed

- Removed the obsolete second allocation, its `BEACON_PORT` variable, startup placeholder, validation, and launcher argument; the egg now requires only the primary UDP allocation documented by Jagex and used by the maintained Pelican egg
- Kept the reviewed upstream `RSDragonwildsServer.sh` launcher with an explicit `-Port`, `-log`, player-limit argument, fail-closed canonical port validation, pathname expansion disabled, and case-insensitive rejection of additional `-Port=` overrides
- Updated operator guidance for the single primary UDP allocation, default `7777`
- Corrected resource guidance to Jagex's current `2 GiB base + 1 GiB per player` formula
- Documented the scoped `BP_DragonImaru_Vines` missing/blank `SpudGuid` runtime-actor quirk without suppressing logs or treating it alone as broader save corruption

### Validation status

- Validated the maintenance change against public Steam build `26670300`; a current live server was healthy with one allocation and one real remote client session
- Retained prior EOS session, readiness, save/autosave, controlled restart, and persistence evidence as prior acceptance rather than representing it as a new end-to-end run
- Exact public-browser matching and reconnect remain unverified
- Reconfirmed the SteamCMD bootstrap archive pin at 2,428,561 bytes and SHA-256 `cebf0046bfd08cf45da6bc094ae47aa39ebf4155e5ede41373b579b8f1071e7c`; runtime and installer image pins are unchanged

## 1.1.0 - 2026-11-01

### Fixed

- Added the required second UDP beacon allocation (`BEACON_PORT`, default `8888`) with explicit fail-closed shell behavior, canonical `1024`–`65535` validation, and a numeric same-port guard
- Switched startup from the shipping binary to the upstream `RSDragonwildsServer.sh` launcher with explicit `-Port` and `-BeaconPort`
- Enforced ASCII-only 32-character owner/administrator IDs and single-line INI-bound names and passwords
- Restricted additional arguments with pathname expansion disabled
- Hardened installation with HTTPS-only transfer controls, exact SteamCMD archive size/SHA-256 verification, permission-safe extraction, a clean idempotent SteamCMD bootstrap, strict single-root app-manifest parsing, and launcher/binary checks
- Replaced inherited personal author metadata with a neutral non-identifying contact value while preserving upstream attribution
- Corrected the current first-party minimum memory to 4 GiB
- Added a canonical LF-only installer source and automated PTDL/config/script consistency tests
- Pinned the runtime and installer container images to the exact Linux/amd64 manifests used for live acceptance

### Validation status

- Local static, fail-closed, privacy, and proprietary-payload checks are automated
- Clean anonymous Wings installation of App `4019830` build `26161880`, native process survival, distinct game/beacon UDP listeners, EOS session creation, `ReadyToJoin=1`, recurring heartbeats, saves/autosaves, controlled Pterodactyl restart, readiness recovery, save persistence, and a five-minute post-restart soak passed
- Exact public-browser matching and a real client join/reconnect remain unverified client-side checks; they were not inferred from the server-side EOS markers

## 1.0.0 - 2026-08-22

### Added

- Anonymous SteamCMD installation for dedicated-server App ID `4019830`
- Native Linux dedicated-server runtime
- Forced Linux depot selection with `@sSteamCmdForcePlatformType linux`
- Fail-fast installation with `set -euo pipefail`
- Server-binary existence and executable checks
- Automatic SteamCMD update option
- Configurable owner ID, world name, server name, passwords, and player limit
- Blank-by-default administrator and world passwords
- Effective 16-character world-name validation
- One-allocation UDP startup
- Direct `exec` signal forwarding
- EOS session-based `START SESSION - Success` readiness marker
- Public-browser, owner/admin, persistence, update, and troubleshooting documentation
- Known-safe SPUD autosave warning documentation

### Tested

- PTDL v2 JSON validation
- Disposable Pterodactyl import/export round trip
- Anonymous native Linux installation
- Startup update check
- EOS session creation and recurring heartbeats
- `ReadyToJoin=1`
- UDP game-port binding
- Clean Pterodactyl stop/start
- World save creation and periodic autosaves
- Persistent world reload across restart
- Secret and private-infrastructure scan

### Known limitations

- Public browser visibility and end-to-end joining should always be confirmed with a real Dragonwilds client.
- Dragonwilds emits noisy `Chunk ID Players` serializer warnings during otherwise successful saves.
- There are no dedicated-server console commands known at the time of publication.

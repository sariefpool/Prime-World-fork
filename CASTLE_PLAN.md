# Plan: Full local Prime World (Castle + Battle)

Personal working notes for getting a complete local setup — Castle and Battle — running from this repository.

## TL;DR

| Piece | Where it comes from | Status |
|---|---|---|
| Battle client (`PW_Game.exe`) + editor | This repo (`pw_publish/branch/Client/PvP/Bin`) | Ready |
| Battle data | This repo (`pw/branches/r1117/Data`) | Ready (some LFS files missing, see step 0) |
| Battle servers (`UniServerApp.exe`) | This repo (`pw_publish/branch/Server/PvX/Bin`) | Compiled, Windows only |
| **Castle server** (original Nival, Python 2.7) | This repo (`pw_publish/branch/Server/Social`) | Present, needs old dependencies |
| **Castle client** | [Prime-World-Classic/launcher-pwc](https://github.com/Prime-World-Classic/launcher-pwc) (fan-made web/WebGL app) | Public, **no license** |
| Adapter between Classic client and Nival Castle server | **Does not exist — must be written** | To do |

The two Castle halves come from different systems:

- **Nival's Castle server** expects the original (unreleased) Unity client and talks HTTP with actions such as `building_place`, `buy_hero`, `add_talent`.
- **The Classic Castle client** talks over a WebSocket to the Classic team's own private backend (apparently Node.js), sending messages shaped like:
  ```json
  { "token": "...", "request": "<id>", "object": "user", "method": "authorization", "data": {...}, "version": "...", "line": "...", "game": 0 }
  ```

So an **adapter** is needed: a small WebSocket server that speaks the Classic client's protocol on one side and calls Nival's Castle server on the other.

---

## Background facts (verified)

- This repo is an exact copy of [nival/Prime-World](https://github.com/nival/Prime-World) (same HEAD `8de5df31f`). It is **not** a fork of the Classic team's repo.
- The Classic team's source fork is [Prime-World-Classic/prime-world-classic-tmp](https://github.com/Prime-World-Classic/prime-world-classic-tmp) (`Prime-World-Classic/Prime-World` points to the same commit). It contains build scripts (`BUILD_CLIENT_X64.md`, `BUILD_CLIENT_WINE.md`, `BUILD_LINUX.md`, `build_server.sh`) — useful reference, but **not** their Castle backend.
- The Classic team's game client has their server IP/API key compiled in (`server_ip.h`), so **use Nival's client from this repo**, not theirs.
- The original Castle client was Unity 3.3 talking to `pwcastle.nivalnetwork.com` (seen in `Social/doc/login_redirect.notes.txt`). It is not in any repo found.
- `launcher-pwc` has no license file (only MIT for an included third-party WebGL sample). Fine to study and use privately; **ask the Classic team before redistributing**. Their community: Discord / Telegram / VK (`vk.com/primeworldclassic`), linked from [SteamDB](https://steamdb.info/app/3684820/).

---

## Step 0 — Get all files

1. Install Git LFS, then in this repo:
   ```bash
   git lfs install
   ```
   ```bash
   git lfs pull
   ```
   21 files are LFS (music/voice `.fsb` in `Data/Audio`, `Vendor/CEF/libcef.dll`, `Tamarin.lib`, `FlashUI/*.fla`). Without them you get ~130-byte pointer files.
   Alternative for audio: the Classic team's [Audio release](https://github.com/Prime-World-Classic/Prime-World/releases/tag/Audio) → `pw/branches/r1117/Data/Audio`.
2. Clone the Castle client somewhere outside this repo:
   ```bash
   git clone https://github.com/Prime-World-Classic/launcher-pwc
   ```

## Step 1 — Battle working offline (sanity check)

Follow `README_English.md`:

1. Copy `pw_publish/branch/Client/PvP/Bin` into `pw/branches/r1117/` (replace files).
2. `pw/branches/r1117/Profiles/game.cfg`: `local_game 0` → `local_game 1`.
3. Run `pw/branches/r1117/Bin/PW_Game.exe` → lobby → pick map/hero → battle.
4. Logs: `pw/branches/r1117/Bin/logs`.

Don't continue until this works.

## Step 2 — Run Nival's Castle server (`pw_publish/branch/Server/Social`)

- Language: **Python 2.7** (Tornado-based, `pwserver.py` is the main server).
- Dependencies (from `doc/Deployment_Windows.txt`): MySQL 5.5, **PyMongo 2.x** (2.4.1 recommended; 3.x is incompatible), MongoDB, memcache, MySQL-python, pycurl, Thrift, setuptools, ujson 1.33, argparse, tornado-redis.
- Docs in `Social/doc/` (Russian, **cp1251 encoding** — open with that encoding or convert: `iconv -f cp1251 -t utf-8 file.txt`):
  - `Deployment_Windows.txt`, `Deployment_for_Amazon_Linux_(EC2).txt` — install steps
  - `SocServer_Config.confluence.txt` — configuration
  - `SocServer_request-reply_example.txt` — example requests
  - `MatchMaking_SocialServer2PvX_protocol.txt` — Castle ↔ Battle protocol
  - `MatchMaking_client_protocol.txt`, `PARTY_PROTOCOL.txt`
  - `CreateSQLBases.bat`, `tools/pw_12_full.sql` — database setup
- Castle game logic: `Social/logic/*.py` (one file per player action: `building_place.py`, `building_upgrade.py`, `buy_hero.py`, `add_talent.py`, `accept_quest.py`, `change_fraction.py`, ...).
- Player state model: `Social/modeldata/`. Static configs: `Social/config/`.

**Recommendation:** run it in Docker (e.g. a `python:2.7` image + `mongo:2.6`/`3.0` + `mysql:5.5` + `memcached`) so the ancient dependencies don't pollute your machine.

**Milestone:** server starts, you can create an account and call one action (e.g. place a building) by hand using the request format from `SocServer_request-reply_example.txt`.

## Step 3 — Run the Battle servers (`pw_publish/branch/Server/PvX/Bin`)

- `UniServerApp.exe` with numbered start scripts: `00…coordinator`, `01…usermanager`, `02…relay`, `03…chat`, `04…livemm`, `05…lobby`, `05…social_lobby`, `06…gamesvc`, `07…gamebalancer`, `08…gateway`, `12…roll`, `13…rollbalancer`, `14…clientctrl`, `20…newlogin`, plus `run.cmd` / `stopcluster.cmd`.
- Configs: `pw/branches/r1117/Profiles/pvx_srv_*.cfg` (and `pvx_srv_custom_*.cfg` for overrides).
- Windows only. For Linux, see Classic's `build_server.sh` / `BUILD_LINUX.md`.

## Step 4 — Connect Castle server ↔ Battle servers

- **Castle → Battle:** Castle server POSTs JSON to the HTTP gateway (`http_gateway_base_port 34000`, see `Profiles/pvx_srv_custom_gateway.cfg`). Handler: `Src/Game/PF/Server/HttpGateway/GatewayJSonHandler.cpp`.
  - Matchmaking request fields: `zz_uid`, `zz_login`, `fraction`, `original_fraction`, `mmid`, `game_type` (map), `hero`, `sex`, `client_revn`, `lord_status`, `guard_rating`, `lord_rating`, `hero_rating`, `force`, `lord_wins`, ...
  - Actions: `add`, `accept`, `cancel`, `close`, `leave`, `reconnect`, `ping`, `party_cancel`, `change_hero`, `ready`.
  - Player data on accept (`ParsePlayerData`): `hid`, `energy`, `locale`, `lord_status`, `friends`, `inventory`, talents in `ts` (slot → talent).
  - Server checks client version — mismatch returns `"Version mismatch"`.
- **Battle → Castle (results/rewards):** Roll service sends results to `roll_se_url` (default `http://localhost:80/`), see `Src/Game/PF/Server/Roll/RollConfig.cpp`.
- Lobby side: `Src/Game/PF/Server/LobbySocial/` (`ISocialLobby.h`, `SocialLobbyTypes.h` — `SMatchmakingRequest`, `PlayerDetails`).
- Player data struct sent into battle: `NCore::PlayerInfo` in `Src/Core/GameTypes.h` (talents, hero stats, skin, ratings, ...).

**Milestone:** trigger a matchmaking request from the Castle server by hand → a battle session is created → `PW_Game.exe` connects → result comes back to Castle server.

## Step 5 — Write the adapter (Classic client ↔ Nival Castle server)

1. **Inventory the Classic client's messages.** In `launcher-pwc`, every request goes through `modules/api.js` → `say(request, object, method, data)`. Grep all calls to list every `object`/`method` pair and the `data` they send, plus every message the client expects back.
2. **Map each one** to a Nival action in `Social/logic/*.py` (or mark as "no equivalent / stub it").
3. **Build the adapter:** WebSocket server (Node.js or Python 3) that:
   - accepts Classic client connections,
   - handles auth (`user.authorization`, `user.registration`) → Nival login,
   - translates each `object.method` into the matching Nival HTTP request,
   - converts Nival responses/model data back into what the Classic UI expects,
   - forwards battle start/end events.
4. Point `launcher-pwc` at `ws://localhost:<port>` (look for the host list passed to the `api.js` constructor).
5. Start small: login → show heroes → show talents → start a battle. Buildings/quests/shop later.

## Step 6 — Launch battles from the Castle

- When a match is ready, the client must start `PW_Game.exe` connected to your local battle servers (not the Classic team's servers).
- PvP launch per README: `game.cfg` → `local_game 0`, add `login_adress <server address>`, run with `-dev_login MyNickname`.
- Check how `launcher-pwc` launches the game (look for `game`/`launch`/`spawn` in `modules/`) and redirect it to Nival's client + your configs.

---

## Order of work (suggested)

1. Step 0 + Step 1 (battle offline works)
2. Step 2 (Castle server alive) **and** Step 5.1 (message inventory) — these two decide whether the plan is realistic
3. Step 3 + Step 4 (Castle server can start battles)
4. Step 5 (adapter, minimal flow)
5. Step 6 (one-click battle from the Castle)

## Shortcut worth trying first

Ask the Classic team (Discord/Telegram/VK) whether they would share their Castle backend or a local/dev mode for `launcher-pwc`. If yes, steps 2, 4 and 5 mostly disappear.

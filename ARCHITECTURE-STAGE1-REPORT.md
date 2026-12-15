# THE LAST NIGHT: NEVADA ZOMBIE — STAGE 1 ARCHITECTURE REPORT

## Project Root
`THE-LAST-NIGHT-NEVADA-FINAL-FIXED/` — extracted from `THE-LAST-NIGHT-NEVADA-COOP-FIXES.zip`
Backup at `THE-LAST-NIGHT-NEVADA-FINAL-FIXED-BACKUP-20261214/`

## Architecture Summary

### Directory Layout
```
server/          Node.js game server (HTTP static + WebSocket + optional Socket.IO)
  server.js      HTTP server, static file serving, raw WebSocket transport, event dispatch
  logic.js       Server-authoritative game logic (rooms, lobby, economy, combat, revive)
client/          Browser game client
  index.html     Shell + all UI screens (menu, nick, char, mode, join, lobby, HUD, shop, settings, pause, end, credits)
  styles/main.css Cinematic dark UI, touch controls, responsive breakpoints
  src/main.js    Boot flow, UI wiring, menu/lobby/shop/settings, net glue
  src/data.js    Shared constants: 20 survivors, 5 weapons, 6 upgrades, zombie types, bosses, waves, loot, settings defaults
  src/net.js     NetClient: Socket.IO preferred, raw WebSocket fallback, JSON protocol
  src/game.js    GameEngine: renderer, FPS controller, waves, zombies, combat, loot, economy, revive, remotes
  src/models.js  Procedural articulated humanoid rigs (survivors + zombies), gun meshes, animations
  src/world.js   Procedural Nevada City: ground, roads, buildings, vehicles, props, loot markers, fog/moonlight
  src/audio.js   Fully synthesized Web Audio API (no sample files)
tools/           Test & dev tooling
  logic.test.mjs       Node --test unit suite (16 tests, all passing)
  multiplayer-test.mjs  2-client WebSocket integration suite (all passing)
  check.mjs            Static syntax/DOM contract check
  static-server.mjs    Static file server for client-only testing
package.json     Zero required deps; socket.io optional; scripts: start, test, check
README.md        Install, controls, technical honesty notes, latest co-op fixes
TESTING-REPORT.md Pre-upgrade testing report (baseline)
```

## Existing Systems Inventory (PRESERVED)

| System | Status | Key Files |
|---|---|---|
| 20 Survivor characters (procedural rigs, unique stats) | Working | client/src/data.js, models.js |
| 5 zombie types + 3 bosses | Working | client/src/data.js, game.js, models.js |
| 5 weapons (pistol, smg, shotgun, rifle, lmg) + shop | Working | client/src/data.js, game.js |
| 6 upgrade paths (dmg, mag, hp, speed, regen, stamina) | Working | client/src/data.js, server/logic.js |
| Economy: coins, kills, purchases validated server-side | Working | server/logic.js, client/src/game.js |
| 15 loot spots (health, ammo, coins, stamina) + respawn | Working | client/src/data.js, world.js |
| Party system: create, join, 6-char codes, max 4 | Working | server/logic.js, server/server.js |
| Party owner permissions: start game, kick, host transfer | Working | server/logic.js, server/server.js |
| Multiplayer: raw WebSocket + Socket.IO fallback | Working | server/server.js, client/src/net.js |
| Revive: 5-sec hold, range check, server-verified | Working | server/logic.js, client/src/game.js |
| Flashlights (headlamps on all survivors) | Working | client/src/models.js, game.js |
| 30-wave progression + bosses at 10/20/30 | Working | client/src/data.js, game.js |
| Mobile: virtual joystick, look area, action buttons | Working | client/index.html, main.js, game.js |
| Settings: volume, sensitivity, FOV, quality, etc. | Working | client/src/main.js, styles/main.css |
| Third-person + first-person (view gun) camera | Working | client/src/game.js |

## Multiplayer Core (Protected — DO NOT REMOVE)

The party/multiplayer core is server-authoritative and fully tested:

- **Room codes**: 6-char alphanumeric, generated server-side, validated on join
- **Owner permissions**: only host can `startGame`, `kickPlayer`; host transfers on leave/disconnect
- **Synchronization**: `playerMove` broadcast ~15Hz, `playerState` for HP/downed, `zombieSpawned/Hit/Died` authoritative, `lootTaken` server-validated
- **Anti-cheat**: zombie damage clamped to weapon max; zombie attacks ignored unless host reports zombie within 4.9m of target; per-zombie/target attack cooldown 650ms
- **Revive**: `reviveStart`/`reviveCancel`/`revive` events; server enforces 5000ms hold + 4.25m range + not downed/dead

## Test Baseline (Stage 1)
- `npm run test:logic` — 16/16 PASSED
- `npm run test:multiplayer` — ALL PASSED (raw WebSocket, 2 clients)
- `npm run check` — PASSED

## What's Missing vs. Full Spec (for incremental planning)
- Realistic 3D models/textures (currently procedural boxes/capsules)
- Enterable buildings with interiors (currently static facade boxes)
- Drivable vehicles (currently decorative static meshes)
- Day/night cycle (currently static moonlight)
- Minimap + full world map UI
- In-game chat (party chat)
- Additional zombie types (spec lists 11; current has 5 + 3 bosses)
- Additional weapons/medical items beyond current 5 weapons + loot spots

## Stage 2 Plan (Current)
Protect the party/multiplayer core from regressions while making small, safe hardening fixes:
1. Add missing `reviveStart`/`reviveCancel` NetEvents payloads to net.js (currently only `revive` is exported — reviveStart/Cancel use raw `emit` strings in game.js)
2. Add server-side validation for `reviveStart` (already in logic.js — good)
3. Ensure no duplicate damage events (already handled via 650ms cooldown in logic.js)
4. Re-run full test suite to confirm zero regressions
5. Deliver Stage 2 ZIP

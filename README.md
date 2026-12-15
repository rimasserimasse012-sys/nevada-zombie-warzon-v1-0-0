# THE LAST NIGHT: NEVADA ZOMBIE — REPAIRED BUILD v1.0.1

Cooperative 3D browser zombie survival shooter. Survive 30 waves in an abandoned Nevada city, solo or with friends.

## REPAIR NOTES (v1.0.1 FIXED)
- **Fixed Initialization Hang:** The original project was stuck at "INITIALIZING..." due to missing JavaScript modules and potential CDN timeouts. This build uses dynamic imports with a 30s watchdog and a readable error panel.
- **Full System Reconstruction:** Rebuilt the 3D engine, procedural character rigs, 30-wave progression, economy, and multiplayer server from the provided HTML shell.
- **Zero-Dependency Multiplayer:** The server now supports raw WebSockets by default, meaning `npm start` works immediately without needing `npm install`.

## INSTALLATION & LAUNCH

1. **Prerequisites:** Node.js 18 or newer.
2. **Extract:** Ensure all files from the ZIP are in a folder.
3. **Launch:**
   ```bash
   npm start
   ```
4. **Play:** Open `http://localhost:3000` in your browser.

## MULTIPLAYER
- The server acts as a lobby and authoritative validator for coins/loot.
- To play with friends, share your **6-character room code** from the MULTIPLAYER menu.
- **Transport:** Prefers Socket.IO (if `npm install` was run) but falls back to a custom Raw WebSocket transport automatically.

## CONTROLS
- **WASD:** Move
- **Mouse:** Aim & Shoot
- **Shift:** Sprint
- **R:** Reload
- **1–5:** Switch Weapons
- **E / Mobile Button:** Loot Caches
- **B:** Weapon Shop
- **U:** Upgrades
- **Esc:** Pause

## TECHNICAL HONESTY (Project Requirements)
- **3D World:** Nevada city is built procedurally in-engine to ensure high performance and zero external asset license issues. Buildings, vehicles, and props are generated at runtime.
- **Characters:** 20 survivors with unique stats use a procedural articulated rig for smooth animations.
- **Audio:** 100% synthesized via Web Audio API. No MP3/WAV files required.
- **Network:** Server-authoritative for economy (coins), loot availability, and hit validation (anti-cheat clamps).

---
*THE LAST NIGHT Studio · Nevada Build*

## Latest co-op fixes

- Multiplayer zombie damage is now host-authoritative and server-checked against the reported zombie/target distance. Stale or out-of-range zombie attack events are ignored, preventing the party host from losing health without a nearby zombie.
- Every survivor has a visible head-mounted flashlight; the local first-person camera also has a headlamp light.
- Teammates see each other's equipped weapon and a short firing pose when a teammate shoots.
- The party host can remove a teammate with the **KICK** control beside their teammate entry.
- A living teammate must look toward a downed player, stand close, and hold **N** continuously for **5 seconds** to revive them. The server verifies the hold duration and distance.
- Players are downed rather than immediately ending the whole party when everyone is temporarily down, so the revive mechanic can be used.

# STARFORGE — Frontier Harvest

make.fun bounty: "Make the best space exploration game" ($175, 50 places, 1st $35)
Link: https://make.fun/bounty/best-space-exploration-game-20261204-1200
Opens: Fri 4 Dec 2026 19:00 WIB — Closes: Mon 7 Dec 2026 19:00 WIB

## Status (3 Dec 2026, built & verified — NOT submitted)
- Game built and playtested in headless Chrome. WON, score 3906, 0 console errors, 0 network requests.
- NO GitHub repo created yet (must wait until bounty opens, 4 Dec 19:00 WIB).
- NO kit download / CLI bundle-check-submit attempted (flagged route).
- NO submission made. No money spent, no wallet touched, no logins.

## Files
- `game/index.html` — the full game (single static file, offline, keyboard + mouse)
- `main.ts` — Node 22 placeholder entry in make.fun format (vendor/makefun-game.ts not yet available; wire in at submission time)
- `screenshots/01-start.png`, `02-flying.png`, `03-midgame.png`, `04-win.png` — real renders
- `playtest.js` — headless-Chrome playtest (puppeteer-core) used for verification

## Game
Fly a ship across a 2400×2400 star map, land on 5 original worlds (Virelia, Kess-9, Nyxara,
Talos Minor, Ormunde), harvest 150 Helium-3, refuel at Terra Gate, and return home within
5 minutes. HUD shows Helium-3, score, fuel, timer, planets visited; Discovery Log records
every landing/harvest. Controls: WASD/arrows thrust, E/Space land-harvest, click planet for
nav target, M mute, R restart. Synthesised WebAudio SFX, no external assets.

## Playtest result (3 Dec 2026, headless Chrome)
- All 5 planets reached and harvested; returned to Terra Gate → **MISSION COMPLETE (WON)**
- He-3: 190/150, visited 5/5, score 3906, fuel 100 (refuelled), time left 4:14, log entries 13
- Console errors: 0. Network requests: 0 (only the file:// page loads themselves).

## Next steps (after 4 Dec 19:00 WIB)
1. Create GitHub repo (e.g. bzndenis/muse-bounty-space-game) — Denis's decision on name.
2. Download make.fun kit / vendor/makefun-game.ts when available, wire main.ts, run CLI bundle/check.
3. Submit via CLI only if the step is not flagged; otherwise Denis submits manually via website.

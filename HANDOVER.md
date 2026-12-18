# Ji Ti Hei (集体 黑) — handover

Written 19 December 2026 for whoever takes this codebase over. Everything here was read out of the code that is live at https://ji-ti-hei.anyinkling.com, and spot-checked against a running copy of the same build.

If you read only one thing: this game has **no source tree**. `main.js` is one generated file that contains the engine, the story shell and about sixty patch layers stacked on top of each other. That shapes everything below.

---

## 0. How to read this document, and how to find any number in it

**The build this describes**

| | |
|---|---|
| URL | https://ji-ti-hei.anyinkling.com |
| Build tag (shown in the fight HUD, bottom left) | `ramphs44-8` |
| `main.js` size | 9,510,453 bytes, 599 lines |
| `main.js` sha256 | `2bbbe2a6631dada97b2e50fd32f1b08fa5d68e1d21d78f5d77e73f39c403d24f` |
| Service worker cache | `jth-shell-v166-music1` |
| `index.html` | 2,293 bytes, loads `/main.js?v=53` plus the auxiliary scripts |

The 17 December backup in Drive documents a different hash (`861798ab…`, 9,509,195 bytes) for build `32d27679`. The live file has changed since that backup was taken. Check `curl -sS https://ji-ti-hei.anyinkling.com/main.js | sha256sum` before trusting anything below.

**Locators.** `main.js` is 599 lines, but most of it is a handful of enormous concatenated lines: line 4 is the React shell bundle, line 99 is the three.js engine and the arena code, line 269 the arena patch, line 280 the story layer, line 281 boss and girl models, line 407 the map and venue patch, line 411 the React story UI. Line numbers are therefore useless for finding anything, and every reference in this document is by **symbol name** instead. That is deliberate: every number below is one `grep` away in the file you have.

Quick index (all verified present in this build):

| Looking for | Grep for |
|---|---|
| Movement, gravity, jump, eye height | `var MOVE=` |
| Duel rules, pickup timing, ammo caps | `var RULES=` |
| Base weapon table | `var WEAPONS=` |
| Story damage, armour pierce, falloff, magazines | `var BALANCE=` |
| Difficulty curve and per-level bans | `var LEVELS=` then `const LVL=` |
| The Sunset Strip arena, its spawns and pickups | `var ARENA4=` |
| The player and enemy body class | `var Duelist=` |
| The AI | `var DuelBot=` |
| Magazine, reload, vest and damage maths | `function installCombatBalance` |
| Boss second chance, damage cap, telegraph | `function installBossFairness` |
| Hit-zone multipliers | `JTH_ZONE_MUL`, `JTH_BOSS_ZONE_MUL` |
| Boss per-hit cap and final-boss health | `JTH_BOSS_MAX_HIT`, `JTH_BOSS_HP_MULT` |
| Year scaling | `YEAR_HP=`, `YEAR_DMG=`, `YEAR_AIM=`, `YEAR_GOONS=` |
| Night to fight-level mapping | `var NM=` |
| Per-level enemy speed | `SPEEDM=` |
| Weapon models and view-model offsets | `var GUNS=`, `const VIEW=` |
| Pickup construction and pickup rules | `function createPickups` |
| Night colour grade | `function applyNightLook` |
| Fight boot and query string | `async function injectDuel`, `DUEL_HTML_GZ_B64` |
| Story text, six nights, endings | `var story_v9_default=` |
| Story view list and transitions | `const CV=` |
| Kit and loadout effects | `const STATK=`, `STLINES` |
| Win and loss | `function startMatchWin`, `function endMatch`, `sunset-battle-result` |
| Scoped slowdown | `__slowFactor` |
| Scripted playtest harness | `runQA` |

**If you have one hour, do this:** read §1 and §2 to know the loop and the rules; read §3.3 and §3.4 to know what the numbers are; read §5.6 to know which AI code is actually live in story mode; then open the live game with the console probe in §9.5 and change one number, e.g. `BALANCE.smg.dmg`, and watch it land.

**What "the game" actually is, mechanically.** `index.html` loads `main.js`. `main.js` builds a React story shell (title, story cards, menus) and, when a fight starts, decodes an embedded gzipped HTML document (`DUEL_HTML_GZ_B64`, in main.js) into the same page and boots the three.js engine against a query string (`injectDuel`, in main.js). So the fight is not an iframe and not a separate route: it is the same page with `?arena=sunset&mode=story&encounter=swarm&level=1&year=1&round=…`, and the shell and the fight talk over `window.postMessage` with the message type `sunset-battle-result` (in main.js).

---

## 1. What the game is, and the loop from launch to a finished run

**In one paragraph.** Ji Ti Hei is a first-person, browser, phone-first shooter built on a Quake-style arena engine, wrapped in a comic-card story. You are a stranger who walks into Hana's Sunset Motel on the Sunset Strip. The gang Ji Ti Hei, run by San, owns the street and wants the motel. San offers a public deal: beat his five numbered leaders, one a night, then beat him, and the motel stays Hana's. Each night is a wave of the leader's crew followed by the leader himself. Six nights make a year; finishing the year rolls into the next one with everything harder. The shooting is short, close and lethal: pistol at spawn, five or six guns lying around the courtyard, armour that soaks a few rounds, headshots that end fights.

**The loop, in order** (the view list is `CV=`, the transitions are in `nextCard`):

1. **Title.** Name field, "Start year N", Watch the intro, What's new, Chill Room, Credits, Settings (in main.js).
2. **Setup cards** (`setup`). Two comic cards per year, each a left/right choice.
3. **Year open** (`yearopen`). Only after year 1; a title card for the new year.
4. **Meet** (`meet`). One of the six women asks for help. This is the night's premise.
5. **Kit** (`kit`) and **Loadout** (`loadout`). More left/right cards that claim to build your stats (see §10: they do not, yet).
6. **Crew card** (`crewcard`). Kenny announces the night. Next press starts the **swarm** fight.
7. **Swarm.** `encounter=swarm`. Clear every enemy. Your health, armour, guns and magazines carry into the boss.
8. **Boss card** (`bosscard`). Kenny announces the leader. Next press starts the **boss** fight.
9. **Boss.** `encounter=boss`, one enemy. Kill him.
10. **After** (`after`). The woman's closing line. Then `level+1`, back to **meet**.
11. After night 6: **ending** → **film** (the ending film) → **ending2** → `year+1`, `level` back to 0, all cards cleared, **yearopen**.
12. **stillopen** is the "the Sunset stays open" card reachable from the ending.
13. A loss goes to **lose**, not to a retry screen. There is a rollback path (`window.__jthNightRollback`) that re-enters the swarm with the health and armour you had when the night started, and the score restored (in main.js).

**Quick Battle** (`qb`) is a separate mode inside the same shell: six rounds, no story, `encounter=gauntlet`, cycle counter that feeds `year` (in main.js).

**Chill Room** is `?mode=chill`: the same courtyard, no fight framing, no countdown, ambient lines every 19 to 35 seconds (`chill-lofi.js`). The garden girls live there.

---

## 2. The rules

### 2.1 What the player can do
- Move (walk, crouch, jump, no sprint key), look, fire, reload, switch weapon, pick up weapons and ammo, use cover, crouch-walk through the crawl zone.
- Start every fight with the pistol only (`main.js`: `start()` sets `weapons={pst:true}`, `cur="pst"`).
- Fall back to the pistol forever: if the pistol magazine and reserve are both empty, the reserve refills to 12 (in main.js). You can never be weaponless.
- Crouch: lower eye height, smaller hitbox, slower. Crawl zones force a crouch.

### 2.2 What ends a run
- **Swarm:** ends when every enemy is dead (win) or you die (loss). Win is held for 3 seconds before the result posts (`__winPending.t>=3`, in main.js); death likewise (in main.js).
- **Boss:** same, one enemy.
- In a boss fight you get **one free death**. On a lethal hit from the boss, the armour charge is spent instead: you stay alive at 30% of your start health, the HUD shows `ARMOUR BROKEN / NEXT KILLING SHOT FINISHES YOU`, and the next lethal hit really kills you (in main.js). This is the single biggest reason boss fights feel survivable.
- Death is permanent within a fight. There is no respawn in story mode; `RULES.respawnDelay` and `fragTarget` are duel-mode leftovers.

### 2.3 What a round is
"Round" in this game means one fight: swarm or boss. Kenny counts them, the announcer calls them, and the round art is `2*(night+1) - (swarm?1:0)` (in main.js). Two rounds per night, twelve per year.

### 2.4 What a boss is
A boss is the same `Duelist` and the same `DuelBot` as a goon with five changes:
1. Health 100 base (vs 40 for goons), scaled by year and, at the top level, by 1.9.
2. Armour 100 (goons have 0), which soaks damage.
3. One weapon, fixed by night, with a deep reserve.
4. Damage to the player is capped per hit and softened by its own zone table.
5. It gets the aimed-shot bonus and the sniper telegraph.

### 2.5 Progression between rounds and years
- Swarm → boss carries your **health, armour, guns, current weapon and magazines** (in main.js). Magazines are refilled to full capacity for the carried guns unless `window.__jthCarryAmmo === "asleft"` (in main.js).
- Boss → next night resets everything (fresh spawn, pistol, 100 health).
- Night index 0 to 5, then year +1 (in main.js). `LOOP_YEAR` is clamped to 1 to 6 and `LOOP_LEVEL` to 1 to 8 (in main.js).
- Night → fight level uses `NM = [1,2,3,4,5,8]` (in main.js), so night 6 runs at level 8. Levels 6 and 7 are never used by the story.

---

## 3. Balance: every tunable, its value, what it controls

Values are the ones in force in **story mode**, which is what the live game plays. Where the base engine and the story layer disagree, the story value is listed and the base value is named underneath. Story overrides are applied at `main.js` (`WEAPONS[id].dmg = BALANCE[id].dmg`, plus `pellets` and `rate`).

### 3.1 Movement (`main.js`, `var MOVE`)

| Constant | Value | Controls | If it moves |
|---|---|---|---|
| `run` | 6.2 m/s | Top ground speed | Above ~7 the courtyard feels arcade-slippery and the bots never catch you in the open |
| `crouch` | 2.6 m/s | Crouch-walk speed | Also the threshold for footstep audio (`speed > crouch + 0.5`) |
| `accel` | 55 m/s² | How fast you reach top speed; applied as `accel * (onGround ? 1 : airControl) * dt` | Below ~35 turns feel mushy and strafing duels get sloppy; above ~80 it reads as teleporting |
| `airControl` | 0.3 | Fraction of `accel` while airborne | Raising it enables Quake-style air strafing and breaks the level's cover assumptions |
| `gravity` | 22 m/s² | Fall rate | Tied to `jump`; change both or jumps change height |
| `jump` | 7.4, then **× √1.6 = 9.36 m/s** at `main.js` | Jump take-off speed | 9.36 m/s gives a ~2.0 m apex at g=22. This line is the "jump twice as powerful" tweak; removing it shortens every jump and makes two ledges unreachable |
| `eye` | 1.62 m | Camera height standing | Also the head hit-zone height |
| `eyeCrouch` | 1.15 m | Camera height crouched | Head zone scales by 0.78 when crouched |
| `radius` | 0.4 m | Capsule radius | Doors and the crawl zone are cut to this |
| `height` / `heightCrouch` | 1.8 / 1.3 m | Capsule height | Ceiling clearance uses it |
| `step` | 0.48 m | Max step-up height | Lower it and the deck planks and kerbs stop being walkable |

Chill mode overrides: `jump 4.6`, `gravity 11` for the player (in main.js).

### 3.2 Health, armour and damage (`main.js` `RULES`, `main.js` zones, `main.js` `BALANCE`)

| Constant | Value | Controls | If it moves |
|---|---|---|---|
| `RULES.spawnHealth` | 100 | Player and boss base health | The whole damage table is calibrated to 100 |
| Player armour (`vest`) | 100 | Soak pool, set at fight start (in main.js) | See the block formula below |
| Boss armour (`vest`) | 100 | Same, for the boss | Boss fights are balanced around the boss surviving roughly two extra body hits |
| Goon armour | 0 | Swarm enemies have none | Giving them any makes the wave a slog |
| Boss armour charge (`player.armour`) | 1 | One free death per boss fight, returns you at 30% health (`main.js`, in main.js) | 0 makes boss fights brutal; 2 makes them trivial |
| `JTH_BOSS_MAX_HIT` | 90 | Hard cap on one boss hit to the player, divided by the year factor (in main.js) | This is the anti-one-shot rule; raise it and the sniper boss one-shots you through armour |
| `JTH_ZONE_MUL` | head 4, chest 1, gut 1.25, legs 0.55 | The **player's** damage multipliers by hit zone (boss fights) | Head 4 is why a scoped rifle headshot ends a boss |
| `JTH_BOSS_ZONE_MUL` | head 1.05, chest 0.48, gut 0.78, legs 0.30 | The **boss's** damage multipliers when it shoots you | This is the boss softening; remove it and the sniper boss kills in one body shot |
| Zone geometry | head y+1.62 r 0.24, chest y+1.22 r 0.30, gut y+0.86 r 0.30, legs y+0.40 r 0.26 (in main.js) | Where the zones are on a standing body | Crouch scales the heights by 0.78 |
| `YEAR_HP` | `min(2.5, 1 + 0.5*(year-1))` → 1, 1.5, 2.0, 2.5, 2.5, 2.5 | Enemy health by year (in main.js) | Applied to every non-player at fight start |
| `YEAR_DMG` | `min(1.75, 1 + 0.25*(year-1))` → 1 … 1.75 | Damage the player takes, by year | Applied in `Duelist.damage` for the player only (in main.js) |
| `YEAR_AIM` | `max(0.6, 1 - 0.1*(year-1))` → 1 … 0.6 | Multiplies enemy aim error, so later years aim tighter | Below 0.5 the bots become laser-accurate |
| `YEAR_GOONS` | `min(3, year-1)` → 0, 1, 2, 3, 3, 3 | Extra enemies per swarm | See the enemy-count formula |
| `JTH_BOSS_HP_MULT` | 1.9, applied only at `level >= 8` (in main.js) | Night 6 boss health: 190 | This is the only per-night boss health step |

**Damage formula** (`main.js` and, for boss fights, the later override at `main.js`):

```
raw     = dmg * retain ^ (max(0, distance - 2) / (range || 20))
if zoomed (AR or sniper, scoped/aimed): raw *= 1.3
raw    *= zoneMultiplier
blocked = (zone === head) ? 0 : min(raw * (1 - ap), vest * 2)
vest   = max(0, vest - blocked / 2)
dealt   = raw - blocked
```

Two consequences worth keeping: **headshots ignore armour entirely**, and armour is worth twice its remaining points, so 100 armour soaks about 200 damage before it is spent.

### 3.3 Weapons in force in story mode

`WEAPONS` base table is `main.js`; the GTA profile rewrites it at `main.js`; `BALANCE` overrides damage, pellets and rate at `main.js`.

| Gun | `dmg` | Pellets | Rate (s between shots) | Spread | Mag | Reload (s) | Armour pierce `ap` | Falloff `retain` | Ammo pool | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| `pst` Pistol | 28 | 1 | 0.30 | 0.012 | 12 | 1.5 | 0.50 | 0.85 | none (mag only) | Spawn gun. Reserve refills to 12 when fully dry |
| `sg` Shotgun | 24 | 8 | 0.90 | 0.075 | 6 | 2.8 | 0.65 | 0.50 over 8 m | shells | 192 damage point blank, half that by 8 m |
| `smg` SMG | 16 | 1 | 0.07 | 0.035 | 30 | 2.2 | 0.55 | 0.80 | nails | Fastest body shredder at close range |
| `ar` Assault rifle | 34 | 1 | 0.11 | 0.018 | 30 | 2.5 | 0.75 | 0.97 | nails | The all-rounder; scoped it does +30% |
| `snp` Sniper | 100 | 1 | 1.10 | 0.002 | 5 | 3.0 | 0.80 | 0.99 | cells | Pierces; scoped +30% and halves your move speed |
| `rl` Rockets | **0** direct | 1 | 1.20 | n/a | 1 | 1.75 | 0 | 1.0 | rockets | `splash 440`, `radius 6`. Story sets direct damage to 0, so rockets hurt by splash only. Present on night 3 only |

`zoom` is +30% and applies to `ar` and `snp` only. For the player it requires `isScoped()`; for the boss it requires `aimed` (1.2 s of continuous sight, in main.js).

Weapon switch takes **0.35 s** and adds at least 0.1 s to the fire cooldown (in main.js). Switching cancels a reload.

**If a value moves:** the shotgun and the sniper are the two that change the game's character. Raising shotgun pellets or lowering its rate turns every room into a one-tap. Lowering `snp.dmg` below about 90 breaks the "one clean scoped headshot" promise the boss fights are built on. `retain` is per metre beyond 2 m, so halving it halves effective range, which is a bigger change than it looks.

### 3.4 Enemy difficulty curve (in main.js)

Per level `r` (1 to 8), with `t = (r-1)/7`, the curve interpolates between two endpoints and rounds `sight` to an integer and the rest to 3 decimals.

| Setting | Easy | Normal | Hard |
|---|---|---|---|
| `react` (s before it may fire after engaging) | 1.6 → 0.9 | 0.85 → 0.35 | 0.35 → 0.15 |
| `aimErr` (radians of jitter on yaw and pitch) | 0.38 → 0.22 | 0.14 → 0.06 | 0.06 → 0.02 |
| `sight` (metres it can notice you) | 12 → 17 | 18 → 26 | 24 → 32 |
| `dmg` | 0.4 → 0.65 | 0.6 → 0.9 | 0.8 → 1.0 |
| `slow` | 0.6 → 0.3 | 0.2 → 0 | 0.1 → 0 |
| Banned guns | levels 1-4 ban rl/snp/ar/smg; 5-7 ban rl/snp; 8 bans snp | levels 1-6 ban snp | none |

Normal, computed per level (this is what the live game uses):

| Level | react | aimErr | sight | dmg |
|---|---|---|---|---|
| 1 | 0.850 | 0.140 | 18 | 0.600 |
| 2 | 0.779 | 0.129 | 19 | 0.643 |
| 3 | 0.707 | 0.117 | 20 | 0.686 |
| 4 | 0.636 | 0.106 | 21 | 0.729 |
| 5 | 0.564 | 0.094 | 23 | 0.771 |
| 6 | 0.493 | 0.083 | 24 | 0.814 |
| 7 | 0.421 | 0.071 | 25 | 0.857 |
| 8 | 0.350 | 0.060 | 26 | 0.900 |

Then the year scales the result: `dmg *= YEAR_DMG`, `aimErr *= YEAR_AIM` (in main.js).

**Story mode always runs `normal`.** `game.difficulty` is initialised to `"normal"` (in main.js) and the shell never passes a difficulty into the fight. The only difficulty UI is in the duel menu (in main.js), which story mode does not reach.

**A caution about `dmg`:** in story mode the curve's `dmg` multiplier is computed and then never used. The story branch of `Duelist.damage` returns before the code that applies it (`Duelist.prototype.damage`, in main.js). Only `YEAR_DMG` reaches the player. If you want the curve's damage scaling to matter, you have to move that multiplication above the early return.

### 3.5 Level and year scaling (in main.js)

| Quantity | Formula | Values |
|---|---|---|
| `LOOP_LEVEL` | clamp 1..8 from `?level=` | story passes `NM[night]` = 1,2,3,4,5,8 |
| `LOOP_YEAR` | clamp 1..6 from `?year=` | 1 to 6 |
| Enemy move speed multiplier `SPEEDM` | `[.75,.8,.85,.9,.95,1,1,1][level-1]` (in main.js) | Level 1 goons move at 75% of your speed |
| Swarm enemy count | `LOOP_LEVEL + YEAR_GOONS` extras, plus 1 rival = `LOOP_LEVEL + 1 + YEAR_GOONS` | Night 1 year 1: 2. Night 3 year 1: 4. Night 6 year 3: 8 + 1 + 2 = 11 |
| Boss count | 1 | — |
| Gauntlet (Quick Battle) | bosses 2..level as extras, `NM2 = [1,2,3,4,5,8]` | 6 rounds |

`SPEEDM` is applied to the bot's own body only (in main.js), so enemies are slower early and reach parity at level 6. The player's speed is never scaled by level.

### 3.6 Pickups and timing (`main.js`, in main.js)

| Constant | Value | Controls |
|---|---|---|
| `pickupRespawn` | 30 s | How long a taken weapon or ammo box stays gone |
| `pickupRadius` | 0.9 m | Horizontal reach to pick up |
| Vertical reach | ±1.2 m (in main.js) | You cannot grab a gun from a balcony above it |
| Ammo box in story | +1 full magazine (`cap`) of reserve per matching gun (in main.js) | One box per gun that shares the ammo type |
| `AMMO_BOX` base amounts | shells 10, nails 25, rockets 6, cells 15; GTA profile 8/30/8/4 | Only used outside story mode |
| `RULES.ammoMax` | shells 100, nails 100, rockets 50, cells 100 | Cap per pool |
| Countdown `LOCK_S` | **2.7 s** (`const LOCK_S=2.7`), with a `go` flash after it | Movement is allowed, firing is not, until the lock clears |
| Result hold | 3 s (`__winPending`, `__dying`) | Time before the result posts to the shell |
| Hitstop | 0.05 s player death, 0.09 s normal kill, 0.14 s boss kill (`main.js`, in main.js) | Freeze frames on impact |
| Boss kill slow motion | 1.7 s at 0.35× speed (in main.js) | The boss death beat |

---

## 4. Movement and combat feel

Everything here was tuned deliberately. The comments and the odd constants are the record of that tuning; treat them as load-bearing.

**Camera.** `PerspectiveCamera(78, aspect, 0.05, 100)` (in main.js), rotation order `YXZ`. FOV 78 is wide on purpose: it makes the courtyard read as a room you can cross quickly, and it is what the bots' sight ranges were tuned against.

**Look.** Per look delta:

```
sens    = 0.0022 * (window.__lookMul || 1) * (scoped ? (scopeStage === 2 ? 0.3 : 0.6) : 1)
yaw    -= lookDX * sens
pitch   = clamp(pitch - lookDY * sens, -1.45, 1.45)
```

(`main.js`.) So the sniper's first scope stage is 60% sensitivity and the second is 30%. `__lookMul` is the "VIEW: 1ST" multiplier button, persisted as `localStorage.jth_look`. Pitch is clamped to ±1.45 rad (±83°), so you cannot look past vertical.

**Scope slows you.** With the sniper scoped, `game.__slowFactor()` returns **0.5**, which halves the whole simulation step for you (`main.js`, applied at `main.js`). It returns 1 when the fight is not playing, you are dying, or the win is pending, so the slowdown never leaks into menus or the death beat. With the rocket launcher out your move speed is **0.7×** (in main.js).

**Acceleration, not velocity.** Movement approaches the target velocity at `accel * dt` (55 m/s² ground, 16.5 in air). That is why strafing feels crisp but not instant, and why air control exists at all: it is a deliberate 30% of ground authority.

**Jump.** 9.36 m/s take-off, 22 m/s² gravity, ~2.0 m apex. It is a big jump: the upper platforms are at y = 2.9 and the rocket launcher sits at y = 5.8, reachable only by stacking jumps.

**Recoil is view-model only.** Firing calls `game.viewKick(w)` with strength 1.6 for rockets and grenades, 0.4 for any weapon faster than 0.2 s between shots, 1 otherwise (in main.js). The view model takes `recoil = min(0.6, recoil + 0.25*strength)`, decays as `exp(-9*dt)`, and offsets the rig by `recoil*0.05` on Z and `recoil*0.07` on X (in main.js). **The camera does not kick.** That was a deliberate choice: on a phone, camera recoil fights your thumb and makes the aim feel broken.

**Footsteps** fire every 2.3 m of ground travel, and only above crouch speed plus 0.5 (in main.js). Crouching is therefore genuinely silent.

**Hit reaction.** Damage sets `hurtT = 0.25`; the HUD flashes red while `hurtT > 0.2`. Explosions pass a `kick` vector that adds velocity and lifts you off the ground. Bullets do not push you.

**Hitstop and slow motion** (in main.js): 0.09 s freeze on an ordinary kill, 0.14 s on a boss kill, then 1.7 s of 0.35× slow motion for the boss. Player death freezes 0.05 s. These are the "it feels like it connected" beats; removing them makes kills read as texture pops.

**Death choreography.** Each death picks `fling`, `crumple` or `boss`, then steers the body away from the attacker, refusing directions that would put it through a wall, off a ledge, or on top of a pickup, trying up to six 15° alternatives before falling back to `crumple` (in main.js). Blood pool and scream are per-body.

**Anti-fall guard.** If a body ends up outside the arena bounds or below y = -1, it is teleported back to its last safe grounded position (in main.js). This exists because a ragdoll or a jump near the front wall could otherwise drop you out of the level. Do not remove it without replacing it.

**Water.** The pool slows to 0.6× (`slowAt`, in main.js). The lightning gun is barred while a bot is in water (in main.js), a Quake rule kept because a beam through a pool reads as cheating.

---

## 5. The AI

One class, `DuelBot` (in main.js), drives every enemy: goons, bosses, and Quick Battle opponents. There is no separate boss brain. The boss is a `DuelBot` with different numbers and one extra patch, `installBossFairness` (in main.js), installed only for `encounter=boss` (in main.js).

### 5.1 The loop
`tick(dt)` runs every frame. Thinking is throttled: `thinkT` counts down and `think()` runs every **0.25 s** (in main.js). Everything else (aim, fire, move) is per frame.

State on the bot: `goal`, `path`, `pathI`, `thinkT`, `seenT`, `lastSeen`, `strafeDir`, `strafeT`, `fireAt`, `frozen`, plus `stuckT/stuckP/stuckQ/stuckAcc/stuckI`, `stuckJump`, `detourT/detourX/detourZ`, `engageT`, `lastSwitch`, `wasFight`.

### 5.2 Seeing you
Once per think, if you are alive and within `sight` metres (18 to 26 on normal), it raycasts eye to eye against the arena's collision boxes plus its `sightBoxes`. A clear line sets `seenT = game.time` and records your position. Everything downstream keys off `seenT`:

- **In combat** if `game.time - seenT < 2.5 s`.
- The boss's `aimed` state needs `seenT` within 0.25 s (in main.js).
- The sniper telegraph needs `seenT` within 0.35 s (in main.js).

So losing line of sight for 2.5 s is what makes it go back to hunting, and breaking sight for a quarter second is what stops the boss's aimed shot.

### 5.3 Pathing
There is a hand-authored nav graph per arena: `nodes` and `edges`, 159 nodes on the Sunset Strip (`window.__duel.arena.nav`). `findPath` is plain BFS over edges (in main.js). `nearestNode` matches within 2.6 m vertically so a bot on a balcony does not try to walk to a ground node.

When not in combat it picks a goal in this order (in main.js): the nearest un-taken weapon it wants, else the nearest ammo box it wants, else a node near your position with ±2 m of jitter, else any node. In story mode the first two are disabled (see 5.6), so it always comes to you.

Path following: advance the node index when within 0.5 m horizontally and 1.4 m vertically; crouch on edges flagged `crouch`; jump on edges flagged `hop` when within 1.6 m of the node.

### 5.4 Combat movement
`combatMove` (in main.js) does this:

- Strafe perpendicular to you, flipping direction every **0.5 to 1.2 s**, with a **25%** chance of a jump on each flip.
- Hold a preferred distance of **7 m** (1.2 m if it is holding the axe). Close if further than `want + 3`, back off if nearer than `want - 3`.
- Face you with `__faceYaw`, and aim at `__faceYaw + rand(-aimErr, aimErr)` with pitch `atan2(dy, dist) + rand(-aimErr, aimErr)`, clamped to ±1.2 rad.

**Body yaw is rate-limited to 9 rad/s** (`main.js`: `_mx = 9*dt`), and aim pitch eases at `dt*10` (in main.js). This is the fix for the enemy "shiver" that was the top-priority bug in December: shot aim error used to be added straight onto body yaw every tick, so enemies vibrated. The rate cap and the separate `__faceYaw` / `__aimYaw` split are what make them turn smoothly. Do not write aim error onto `yaw` directly.

### 5.5 Firing
It only fires when `game.time - engageT > react` (0.35 to 0.85 s on normal), i.e. after a visible reaction delay from the moment combat started. It switches weapon if the wrong one is out and it has not switched in the last **3 s**, then calls `game.arsenal.fire(a)`. For rockets and grenades it re-aims pitch at your feet plus 0.15 m first, so it lobs rather than firing flat.

Weapon choice (in main.js): rockets beyond 5 m, sniper beyond 16 m, shotgun under 7 m, SMG under 9 m, else rifle, else SMG, else shotgun, else pistol.

### 5.6 What is switched off in story mode
`installCombatBalance` (in main.js) does this for every bot when the encounter is not a swarm, and the story layer does it for all bots (in main.js):

- `wantWeapon`, `wantAmmo` return null and `chooseWeapon` returns the current gun.

So in story mode **no enemy ever picks anything up or changes weapon**. Combined with the pickup rule that only the player may take items in story mode (in main.js), every goon stays on the pistol it spawned with (12 loaded, 120 reserve) and every boss stays on its assigned gun. The weapon-priority logic above is live only in duel and Quick Battle modes.

### 5.7 Where difficulty actually comes from

In story mode, in order of effect:

1. **Enemy count.** `LOOP_LEVEL + 1 + YEAR_GOONS`, from 2 on night 1 to 11 on night 6 of year 3 or later.
2. **Boss health and armour**, plus `YEAR_HP` up to 2.5× and the 1.9× at level 8.
3. **Reaction time** `react`, 0.85 s down to 0.35 s, which is the difference between a goon that watches you cross the courtyard and one that shoots on sight.
4. **Aim error** `aimErr`, 0.14 down to 0.06 rad, times `YEAR_AIM`.
5. **Sight range** 18 to 26 m, which decides whether you can flank at all.
6. **Enemy move speed** 0.75× to 1.0× of yours.
7. **Damage taken** from `YEAR_DMG`, up to 1.75×.

Not from: the curve's `dmg` (dead in story, see §3.4), the swarm `×0.15` softening and the `×2` multiplier in `Duelist.damage` (both unreachable in story, see §10), or enemy weapon variety (story enemies never switch).

### 5.8 The boss-specific layer
`installBossFairness` adds four things:

- **Second chance.** One armour charge. A lethal boss hit spends it, sets health to 30% of the fight's start health, and shows `ARMOUR BROKEN`. The next lethal hit kills (in main.js).
- **Damage cap.** No single boss hit to you exceeds `90 / yearFactor` (in main.js).
- **Softer boss zones.** The boss's damage uses `JTH_BOSS_ZONE_MUL` (chest 0.48, legs 0.30) while yours uses `JTH_ZONE_MUL` (head 4, chest 1) (in main.js). This asymmetry is the whole boss balance.
- **Sniper telegraph.** While the boss sees you and its fire cooldown or weapon switch is within **0.85 s**, a red screen edge and a `SNIPER ON YOU / MOVE OR GET BEHIND COVER` bar fill up (`main.js`, in main.js). It is the only warning the game gives.

Boss health also gets `×1.9` at level 8 (in main.js), which is night 6.

---

## 6. Weapons: numbers, where they are, and the placement rules

### 6.1 What each gun is for

| Gun | Role | Why it exists |
|---|---|---|
| Pistol | Always there, never runs dry | Guarantees a fight can always be finished. 28 damage, 12 rounds, 1.5 s reload |
| Shotgun | Room-clearing at contact range | 8 pellets × 24, falls off hard (retain 0.5 over 8 m). Rewards closing distance |
| SMG | Sustained close pressure | 16 at 0.07 s, 30 rounds. The goon-killer |
| Assault rifle | The default answer | 34 at 0.11 s, 30 rounds, retain 0.97, scoped +30%. The best all-round pick on every night |
| Sniper | The duel-winner | 100, pierce, scoped +30%, but 1.1 s between shots and half speed while scoped |
| Rockets | The night-3 treat | Splash 440 in a 6 m radius, direct damage 0. One tube, one round, 1.75 s reload. Removed from every other night |

### 6.2 Placement on the Sunset Strip (`var ARENA4`, in main.js)

Coordinates are world metres: X runs -5 to 31, Z runs 0 to 32, Y is up.

| Item | x | y | z | Where that is | Why there |
|---|---|---|---|---|---|
| Rocket launcher | -2.7 | 5.8 | 5.4 | Top of the west rooftop | The highest, most exposed pickup in the map. You have to climb and stand still |
| Sniper | 13 | 2.9 | 4.9 | Upper platform, centre front | Long sightline down the courtyard, but you are silhouetted |
| Assault rifle | 3.6 | 2.9 | 4.9 | Upper platform, west | The safe, early gun. Reachable in one jump from the west spawn |
| SMG (west) | 2.6 | 0 | 13.5 | Ground, west side | Near the west spawn, so a rush gets a close-range gun |
| SMG (east) | 23.4 | 0 | 13.5 | Ground, east side | Mirrors the west SMG so neither side is favoured |
| Shotgun | 13 | 0 | 15.2 | Ground, centre, near the gate | The contested centre pickup |
| Rocket ammo ×2 | 9 / 17 | 2.9 | 4.9 | Upper platform, both sides | Feeds the launcher without putting ammo on the rooftop |
| Nails ×2 | 7.5 / 18.5 | 0 | 12.6 | Ground, mid | Feeds SMG and rifle |
| Cells ×2 | 4.4 / 21.6 | 0 | 6.1 | Ground, front corners | Feeds the sniper, far from it |
| Shells ×2 | 10.6 / 15.4 | 0 | 13.4 | Ground, centre | Feeds the shotgun next to it |
| Shells | 13 | 0 | 29.9 | Back street, past the gate | A reason to leave the courtyard |
| Nails | 24.5 | 0 | 26.8 | Back street, east | Same |

### 6.3 The placement rules

1. **One of each gun, two SMGs.** Duplicates only where symmetry matters.
2. **Ammo never sits on the gun it feeds.** Every ammo box is at least a few metres from its weapon, so picking up a gun is a two-step commitment.
3. **Height equals risk.** The two best guns (sniper, rockets) are the two you must climb to, and the climb is in the open.
4. **Both spawns get an equal first gun.** West spawn has the SMG at 2.6, east spawn the SMG at 23.4, mirrored.
5. **The centre is contested.** Shotgun at 13, 15.2, shells at 10.6 and 15.4.
6. **Two boxes outside the courtyard.** The back street boxes are the only reason to walk through the gate, which is where a boss will follow you.
7. **Respawn is 30 s** (`RULES.pickupRespawn`), so gun control matters but never locks anyone out.
8. **Only the player picks up in story mode.** Bots are excluded from pickups entirely (in main.js).
9. **Rockets are a night-3 privilege.** `installCombatBalance` deletes every `rl` and `rockets` pickup unless `loopEncounter.level === 3` (in main.js). Verified at runtime: level 1 has no `rl` item, level 3 has `rl` plus two rocket boxes.
10. **Pickups are visually telegraphed.** Each weapon sits on a station crate with a floating label (`PISTOL`, `SMG`, `RIFLE`, `SNIPER`, `SHOTGUN`, `ROCKETS`) that scales with camera distance, and a torus halo for ammo (in main.js).

---

## 7. Level structure

### 7.1 There is one level

This is the most important structural fact for a new developer: **all six nights and all six years are fought in the same arena.** There is no procedural generation and no per-night map. What changes per night is difficulty numbers, the enemy count, which guns exist, the lighting grade and the dark ladder. The other three arenas in the code (`childs`, `cove`, `fort`) are duel/Quick Battle leftovers and are not reachable from the story.

### 7.2 The arena's modules

`buildArena4` (in main.js), plus the venue patch on `main.js`:

| Module | Extent | Function |
|---|---|---|
| Courtyard deck | x -5..31, z 0..21; deck plane 26 × 14.7 at z 7.35 | The main fighting floor. Tiled |
| Pool | x 8.6..17.4, z 7.6..11.8 | Slows movement to 0.6×, splits the floor in two |
| Upper platforms | y 2.9, along z 4.9 | Sniper and rifle, jump-reachable |
| Rooftop | y 5.8, west | Rocket launcher |
| Front wall and gate | z 21, wall segments at x 0..8, 12..14, 18..31 | Two gaps (8..12 and 14..18) are the ways through |
| Back street and garden | z 21..32, outer wall at z 32 | Palms, hedge, deck planks, two ammo boxes |
| Ceiling | y 8.5 | Caps the rocket jump and the rooftop |
| Walls | height 7 | The arena reads as a walled compound, never an invisible boundary |

The arena reports `w: 26, d: 16` (`ARENA4`), 159 nav nodes, and its collision boxes carry a `noShot` flag on the perimeter so shots cannot leave the map.

### 7.3 How a fight is composed

`game.start()` (in main.js) does the composition, in this order:

1. Reset arsenal and every pickup to un-taken.
2. Place the player and the rival on two distant spawn points from the arena's spawn pool, avoiding points used in the previous round.
3. In story mode, place every extra enemy on a nav node at ground level at least **8 m** from the player, spread evenly by index with a per-round rotation (in main.js).
4. Set the rival frag counter to `1 + extras.length`, which is how the HUD shows how many enemies are left.
5. Unlock the fight and start the lock countdown.

### 7.4 How difficulty scales across the level

Per night (`level` 1, 2, 3, 4, 5, 8):

| Night | Fight level | Enemies (year 1) | Enemies (year 3+) | Boss gun | Boss health (year 1) |
|---|---|---|---|---|---|
| 1 | 1 | 2 | 5 | pistol | 100 |
| 2 | 2 | 3 | 6 | pistol | 100 |
| 3 | 3 | 4 | 7 | SMG | 100 (plus rockets in the map) |
| 4 | 4 | 5 | 8 | shotgun | 100 |
| 5 | 5 | 6 | 9 | rifle | 100 |
| 6 | 8 | 9 | 11 | sniper | 190 |

Boss guns come from `["pst","pst","smg","sg","ar","ar","ar","snp"][level-1]` (in main.js), so level 8 is the sniper, which is the only boss that can punish you at range.

### 7.5 Night look and the dark ladder

- `applyNightLook` (in main.js) grades the scene per night: `T = 0.05 + 0.45 * ((level-1)/5)`, mixing every light and material towards a cool night palette as T rises. It also shows a `Night falling...` cover until the vegetation pack has loaded, and re-applies itself once when it has (polling for up to 40 s).
- `lighting.js` owns light **intensity**. Its ladder is **2 to 6 only** (2 lightest, 6 darkest) with factors `{2: 0.72, 3: 0.56, 4: 0.40, 5: 0.20, 6: 0.06}`. A match starts at 2 and steps one darker as rounds accumulate: rounds 1-2 are 2, round 3 is 3, round 4 is 4, round 5 is 5, round 6 and later are 6. A manual slider in the pause card overrides the step for the rest of the match; a fresh match resets it.
- The file's own comment says `applyNightLook` no longer writes intensity at all and that lighting.js is the single owner. If you add lighting, add it there.

---

## 8. The small decisions that make it play well (do not undo these by accident)

These are the ones you cannot infer from a value, only from why the value is there.

1. **Aim error goes on the aim, never on the body yaw.** `__faceYaw` turns the body at a capped 9 rad/s; `__aimYaw` and `__aimPitch` carry the jitter. Writing jitter onto `yaw` is the bug that made every enemy shiver, and it was the top-priority defect in December. Keep the split.
2. **The pistol can never be fully dry.** At zero loaded and zero reserve the reserve refills to 12. It is what stops a fight becoming unwinnable after a bad ammo run.
3. **Armour is worth twice its number.** `blocked = min(raw*(1-ap), vest*2)`, then `vest -= blocked/2`. 100 armour absorbs about 200 damage.
4. **Headshots ignore armour completely.** The only exception is the boss's own zone table, where head is 1.05 rather than 4.
5. **Bosses get a free death, players get a warning.** The armour charge and the `SNIPER ON YOU` bar exist so that a boss can be lethal without being unfair. Both are deliberate.
6. **The boss's damage cap (90 / year) is what stops one-shot deaths** as the year multiplier climbs. `YEAR_DMG` and the cap work as a pair.
7. **Rockets are removed on every night except 3.** This is not an oversight; it is the reason night 3 has its own identity.
8. **Enemies do not pick up guns in story mode.** Goons stay on the pistol so the wave is a shooting problem, not a scavenging race.
9. **The result card waits for the win/lose art to load** before it arms its 2 s timer (in main.js). That is why a fight never ends on a blank frame on a slow phone.
10. **The fight is frozen by whoever holds the pause lock, and only released when every holder lets go.** Menu, feedback panel, portrait gate and the game's own pause overlay all share it (`menu-pause.js`). Closing the menu last never leaves a frozen fight.
11. **Portrait is blocked, not letterboxed.** On a taller-than-wide screen the fight pauses and a card asks you to turn the phone (`portrait-gate.js`). The margin is 1.02 so a two-pixel resize cannot flip it.
12. **Full screen is taken on the first gesture and exit is suppressed.** Every pointer, touch and mouse-down tries `requestFullscreen({navigationUI:'hide'})`; `document.exitFullscreen` is wrapped so the game cannot be dropped out of it by accident (`fullscreen-shell.js`). Browsers require the gesture, which is why the title screen has a tap target.
13. **The dark ladder steps with rounds and yields to the player.** If you take the slider, the automatic stepping stops for that match (`lighting.js`).
14. **Cards advance on swipe, click, arrow keys, Enter and Space, with a 300 ms debounce** and a guard that ignores input if the view changed underneath (in main.js). That guard is what stops a double tap skipping two cards.
15. **Audio is unlocked on the first pointer event** (in main.js), because browsers block autoplay. Nothing plays before a gesture, and music off is the default in Settings.
16. **The night look is applied twice**: once at fight start and once after the vegetation pack finishes loading, with a `Night falling...` cover in between (in main.js). Without the second pass the courtyard is lit wrong on a slow connection.
17. **Anti-fall guard.** Any body outside the bounds or below y = -1 is returned to its last grounded safe spot. Ragdolls and jump-heavy play need it.
18. **Spawn fairness.** Enemies spawn at least 8 m from the player, and the player and boss spawn on points unused in the previous round.
19. **The HUD's enemy counter is set to `1 + extras.length`**, so "how many left" is always one counter, not a separate boss indicator.
20. **Story cards never show numbers for the choice.** The kit text names the effect in words; the exact figures appear in a strip only after you choose.

---

## 9. The engineering map

### 9.1 Files on the host

| File | Size | What it owns |
|---|---|---|
| `index.html` | 2,293 B | The shell document. Loads everything, in order: `main.css`, `meshopt_decoder.js`, `main.js?v=53`, `chill-lofi.js`, `lighting.js?v=53`, `portrait-gate.js?v=53`, `menu-pause.js?v=53`, `venue-textures.js`, `fullscreen-shell.js?v=53`, `install.js?v=2`, `poster.js?v=4` |
| `main.js` | 9,510,453 B | The entire game: React story shell, embedded fight document, three.js engine, arena, AI, combat, story layer, patches |
| `main.css` | 1,208 B | Shell and poster styles |
| `lighting.js` | 4,615 B | Owns light intensity. The dark ladder 2-6, the pause-card slider |
| `menu-pause.js` | 5,153 B | Holds the fight while the hamburger menu is open; shares the pause lock |
| `portrait-gate.js` | 3,760 B | Blocks the fight in portrait |
| `fullscreen-shell.js` | 3,709 B | Fullscreen on gesture, blocks exit, relayout |
| `chill-lofi.js` | 3,461 B | Chill Room: hides the countdown, ambient lines |
| `venue-textures.js` | 9,922 B | Venue texture set |
| `poster.js` | 4,709 B | Title poster |
| `install.js` | 6,260 B | PWA install prompt |
| `meshopt_decoder.js` | (vendored) | GLTF mesh decompression |
| `sw.js` | — | Service worker, cache `jth-shell-v166-music1`, precaches the shell |
| `manifest.json`, icons | — | Installable app |
| `art/` | 76 files | 56 webp, 18 mp3, 2 fonts |
| `round1`…`round12`, `card-woman-1`…`8` (clue/intro/react), boss portraits, `hero`, `kenny` | — | Card art |
| `*.mp3` at root | 25 + 18 in `art/` | Soundtrack, announcer (r1-r12, fight, win, lose), fight SFX |
| `jth-intro-v5h.mp4`, `ji-ti-hei-ending-b-v4a.mp4`, `mei-meet-demo-*.mp4` | — | Films |
| `girls/`, `images/` | empty in the 17 Dec backup | Model and image folders kept for compatibility |

### 9.2 How `main.js` is laid out

It is a concatenation, not a build. Regions, by line:

| Lines | Contents |
|---|---|
| 1-3 | Fade helper, intro overlay, audio autoplay gate |
| 4 | React 18.3.1 + scheduler + jsx-runtime, esbuild output |
| 5-22 | Zone tables, boss fairness patch |
| 23-92 | Small combat patches (slow factor, hit handling) |
| 93-98 | `runEngine(query)`, the boot that builds the three.js scene |
| 99 | The engine: `MOVE`, `RULES`, `WEAPONS`, `SLOT_ORDER`, `AMMO_BOX`, `BLAST`, `ARENA`, `ARENA2/3/4`, `LIB`, `PROPS`, `POOL`, `Duelist`, `DuelBot`, `LEVELS`, `GUNS`, `VIEW`, pickups, HUD, arsenal, audio, FX |
| 100-268 | More engine and patch blocks (spawn logic, HUD, death FX) |
| 269 | Arena-4 patch: crawl zones, pool, in-water test |
| 280 | Story layer: level curve, story `WEAPONS`, `DuelBot` overrides, `GUNS` mesh data, `VIEW` offsets, GLTF loader |
| 281 | Boss looks, skins, heads, girls list and aliases |
| 283-342 | Gameplay patches (AI, spawn, end conditions, HUD) |
| 343 | Shader injections (posterisation, leaves) |
| 363 | Water, foam, lanterns, ambient animation |
| 364 | `applyLook()`: sensitivity, scope stages, view model |
| 407 | Map and venue patch: garden, palms, deck planks, gate, night ramp |
| 411 | React story UI: title, cards, kit, ending, credits |
| 412-599 | Final patches: story constants, art and music maps, story text, shell wiring |

This is why line numbers are a coarse locator: a single line can hold 5 MB of code and embedded assets. **Grep by constant name, not by line.**

### 9.3 Build and deploy

- **There is no build step.** The tree that is served is the source. Edits are made to `main.js` (or an auxiliary script) directly, the `?v=` query in `index.html` is bumped so phones pick it up, and the tree is uploaded.
- Hosting is **Cloudflare Pages** (response headers are Cloudflare, `cache-control: public, max-age=0, must-revalidate`). Production is `https://ji-ti-hei.anyinkling.com`; preview builds have gone to `https://<name>.jth-candidates.pages.dev` (`ramphs-21`, `ramphs-22`, `garden-girlsfix-1` and so on). The Pages project name and the exact upload command are **not verifiable from the build itself**; ask before assuming.
- Because there is no build, **the served tree is the only copy of the source**. A backup must include `main.js` itself, not a manifest.
- The service worker precaches the shell; when you ship, the cache name in `sw.js` must change (`jth-shell-v166-music1` today) or returning players keep the old bundle.

### 9.4 Where the code is kept (verified 19 December 2026)

| Place | What is there | Matches live? |
|---|---|---|
| Live host `ji-ti-hei.anyinkling.com` | The whole game, 170 files, `main.js` 9,510,453 B, tag `ramphs44-8` | This is the truth |
| Public repo `github.com/friedbeef1/ji-ti-hei` | Default branch `main`, 81 entries, last push 2 December 2026 03:41 UTC, `main.js` 19,314,815 B, `README.md` present, **no `HANDOVER.md`** | **No.** It is an older build, roughly twice the size, from before the tree was split into `main.js` plus auxiliary scripts |
| Drive backup `Ji Ti Hei build backup - 17 December 2026` | Build `32d27679`, `main.js` 9,509,195 B, hash `861798ab…` | Close, but not the live file |

So there are three copies and none of them agree. The live host is the only one that plays the game as it is today. **If you push this document to the repo, commit a fresh copy of the live tree in the same commit**, or the next person will read a document that describes a build the repo does not contain.

### 9.5 Testing a change before shipping

1. **Hash and tag.** `curl -sS https://ji-ti-hei.anyinkling.com/main.js | sha256sum`, and check the HUD's build tag (`ramphs44-8`) in a fight. Both tell you which build you are looking at.
2. **Boot a fight directly, without playing the story.** In the browser console on the live page:

```js
const host = document.createElement('div');
host.style.cssText = 'position:fixed;inset:0;z-index:9999;background:#000';
document.body.appendChild(host);
await window.__injectDuel(host, {arena:'sunset', manga:'1', mode:'story',
  encounter:'swarm', level:'1', year:'1', parentOrigin:'*'});
const d = window.__duel;
d.start();
// then inspect:
({state: d.state, hp: d.player.hp, vest: d.player.vest, cur: d.player.cur,
  mag: d.player.magazines[d.player.cur], enemies: d.duelists.length - 1,
  enemyHp: d.duelists.filter(x => !x.isPlayer).map(x => x.hp),
  pickups: d.pickups.items.map(i => i.kind + ':' + i.id),
  navNodes: Object.keys(d.arena.nav.nodes).length});
```

Swap `encounter:'boss'`, `level:'8'` for the sniper boss, `level:'3'` for rockets.
3. **The built-in QA harness.** Set `document.documentElement.dataset.jthQa = "1"` before a fight and it runs `runQA()` (in main.js), which scripted-kills enemies and writes a report into `#jth-qa-out`. Extra switches: `jthQaSkipSwarm="1"`, `jthQaLow="1"`, `jthQaFinish="1"`, `jthQaStartLevel`, `jthQaCredits="1"`. `window.__qaNight(n)` jumps the shell to a night; `window.__qaFreeze` freezes the sim.
4. **Phone checks that code cannot cover:** landscape lock, fullscreen entry on first tap, the pause menu, the portrait gate, the dark slider, and whether the sniper telegraph is readable at arm's length. These were repeatedly the things that broke.
5. **Do not ship a visual change without a screenshot at phone aspect.** The HUD, the telegraph box and the cards are all sized in `clamp()` against the viewport.

---

## 10. Known defects and open questions

Each item says what is understood. None of these are guesses dressed as facts: where I could not verify, it says so.

### 10.1 Where the code and the game disagree

| What the game appears to do | What the code does | Where |
|---|---|---|
| The kit and loadout cards build your character (armour +25, speed +6%, damage +10%) | The choice is stored in `picks.current` and used only to compose display text. Nothing is passed into the fight; the fight URL carries no kit parameter. **The bonuses are not applied.** | `main.js`, `main.js` |
| Rockets do heavy damage | Direct damage is set to 0 in story mode by `BALANCE.rl.dmg = 0`. Only the 440 splash hurts. | `main.js`, `main.js` |

Written 19 December 2026 for whoever takes this codebase over. Everything here was read out of the code that is live at https://ji-ti-hei.anyinkling.com, and spot-checked against a running copy of the same build.

If you read only one thing: this game has **no source tree**. `main.js` is one generated file that contains the engine, the story shell and about sixty patch layers stacked on top of each other. That shapes everything below.

---

## 0. How to read this document, and how to find any number in it

**The build this describes**

| | |
|---|---|
| URL | https://ji-ti-hei.anyinkling.com |
| Build tag (shown in the fight HUD, bottom left) | `ramphs44-8` |
| `main.js` size | 9,510,453 bytes, 599 lines |
| `main.js` sha256 | `2bbbe2a6631dada97b2e50fd32f1b08fa5d68e1d21d78f5d77e73f39c403d24f` |
| Service worker cache | `jth-shell-v166-music1` |
| `index.html` | 2,293 bytes, loads `/main.js?v=53` plus the auxiliary scripts |

The 17 December backup in Drive documents a different hash (`861798ab…`, 9,509,195 bytes) for build `32d27679`. The live file has changed since that backup was taken. Check `curl -sS https://ji-ti-hei.anyinkling.com/main.js | sha256sum` before trusting anything below.

**Locators.** `main.js` is 599 lines, but most of it is a handful of enormous concatenated lines: line 4 is the React shell bundle, line 99 is the three.js engine and the arena code, line 269 the arena patch, line 280 the story layer, line 281 boss and girl models, line 407 the map and venue patch, line 411 the React story UI. Line numbers are therefore useless for finding anything, and every reference in this document is by **symbol name** instead. That is deliberate: every number below is one `grep` away in the file you have.

Quick index (all verified present in this build):

| Looking for | Grep for |
|---|---|
| Movement, gravity, jump, eye height | `var MOVE=` |
| Duel rules, pickup timing, ammo caps | `var RULES=` |
| Base weapon table | `var WEAPONS=` |
| Story damage, armour pierce, falloff, magazines | `var BALANCE=` |
| Difficulty curve and per-level bans | `var LEVELS=` then `const LVL=` |
| The Sunset Strip arena, its spawns and pickups | `var ARENA4=` |
| The player and enemy body class | `var Duelist=` |
| The AI | `var DuelBot=` |
| Magazine, reload, vest and damage maths | `function installCombatBalance` |
| Boss second chance, damage cap, telegraph | `function installBossFairness` |
| Hit-zone multipliers | `JTH_ZONE_MUL`, `JTH_BOSS_ZONE_MUL` |
| Boss per-hit cap and final-boss health | `JTH_BOSS_MAX_HIT`, `JTH_BOSS_HP_MULT` |
| Year scaling | `YEAR_HP=`, `YEAR_DMG=`, `YEAR_AIM=`, `YEAR_GOONS=` |
| Night to fight-level mapping | `var NM=` |
| Per-level enemy speed | `SPEEDM=` |
| Weapon models and view-model offsets | `var GUNS=`, `const VIEW=` |
| Pickup construction and pickup rules | `function createPickups` |
| Night colour grade | `function applyNightLook` |
| Fight boot and query string | `async function injectDuel`, `DUEL_HTML_GZ_B64` |
| Story text, six nights, endings | `var story_v9_default=` |
| Story view list and transitions | `const CV=` |
| Kit and loadout effects | `const STATK=`, `STLINES` |
| Win and loss | `function startMatchWin`, `function endMatch`, `sunset-battle-result` |
| Scoped slowdown | `__slowFactor` |
| Scripted playtest harness | `runQA` |

**If you have one hour, do this:** read §1 and §2 to know the loop and the rules; read §3.3 and §3.4 to know what the numbers are; read §5.6 to know which AI code is actually live in story mode; then open the live game with the console probe in §9.5 and change one number, e.g. `BALANCE.smg.dmg`, and watch it land.

**What "the game" actually is, mechanically.** `index.html` loads `main.js`. `main.js` builds a React story shell (title, story cards, menus) and, when a fight starts, decodes an embedded gzipped HTML document (`DUEL_HTML_GZ_B64`, in main.js) into the same page and boots the three.js engine against a query string (`injectDuel`, in main.js). So the fight is not an iframe and not a separate route: it is the same page with `?arena=sunset&mode=story&encounter=swarm&level=1&year=1&round=…`, and the shell and the fight talk over `window.postMessage` with the message type `sunset-battle-result` (in main.js).

---

## 1. What the game is, and the loop from launch to a finished run

**In one paragraph.** Ji Ti Hei is a first-person, browser, phone-first shooter built on a Quake-style arena engine, wrapped in a comic-card story. You are a stranger who walks into Hana's Sunset Motel on the Sunset Strip. The gang Ji Ti Hei, run by San, owns the street and wants the motel. San offers a public deal: beat his five numbered leaders, one a night, then beat him, and the motel stays Hana's. Each night is a wave of the leader's crew followed by the leader himself. Six nights make a year; finishing the year rolls into the next one with everything harder. The shooting is short, close and lethal: pistol at spawn, five or six guns lying around the courtyard, armour that soaks a few rounds, headshots that end fights.

**The loop, in order** (the view list is `CV=`, the transitions are in `nextCard`):

1. **Title.** Name field, "Start year N", Watch the intro, What's new, Chill Room, Credits, Settings (in main.js).
2. **Setup cards** (`setup`). Two comic cards per year, each a left/right choice.
3. **Year open** (`yearopen`). Only after year 1; a title card for the new year.
4. **Meet** (`meet`). One of the six women asks for help. This is the night's premise.
5. **Kit** (`kit`) and **Loadout** (`loadout`). More left/right cards that claim to build your stats (see §10: they do not, yet).
6. **Crew card** (`crewcard`). Kenny announces the night. Next press starts the **swarm** fight.
7. **Swarm.** `encounter=swarm`. Clear every enemy. Your health, armour, guns and magazines carry into the boss.
8. **Boss card** (`bosscard`). Kenny announces the leader. Next press starts the **boss** fight.
9. **Boss.** `encounter=boss`, one enemy. Kill him.
10. **After** (`after`). The woman's closing line. Then `level+1`, back to **meet**.
11. After night 6: **ending** → **film** (the ending film) → **ending2** → `year+1`, `level` back to 0, all cards cleared, **yearopen**.
12. **stillopen** is the "the Sunset stays open" card reachable from the ending.
13. A loss goes to **lose**, not to a retry screen. There is a rollback path (`window.__jthNightRollback`) that re-enters the swarm with the health and armour you had when the night started, and the score restored (in main.js).

**Quick Battle** (`qb`) is a separate mode inside the same shell: six rounds, no story, `encounter=gauntlet`, cycle counter that feeds `year` (in main.js).

**Chill Room** is `?mode=chill`: the same courtyard, no fight framing, no countdown, ambient lines every 19 to 35 seconds (`chill-lofi.js`). The garden girls live there.

---

## 2. The rules

### 2.1 What the player can do
- Move (walk, crouch, jump, no sprint key), look, fire, reload, switch weapon, pick up weapons and ammo, use cover, crouch-walk through the crawl zone.
- Start every fight with the pistol only (`main.js`: `start()` sets `weapons={pst:true}`, `cur="pst"`).
- Fall back to the pistol forever: if the pistol magazine and reserve are both empty, the reserve refills to 12 (in main.js). You can never be weaponless.
- Crouch: lower eye height, smaller hitbox, slower. Crawl zones force a crouch.

### 2.2 What ends a run
- **Swarm:** ends when every enemy is dead (win) or you die (loss). Win is held for 3 seconds before the result posts (`__winPending.t>=3`, in main.js); death likewise (in main.js).
- **Boss:** same, one enemy.
- In a boss fight you get **one free death**. On a lethal hit from the boss, the armour charge is spent instead: you stay alive at 30% of your start health, the HUD shows `ARMOUR BROKEN / NEXT KILLING SHOT FINISHES YOU`, and the next lethal hit really kills you (in main.js). This is the single biggest reason boss fights feel survivable.
- Death is permanent within a fight. There is no respawn in story mode; `RULES.respawnDelay` and `fragTarget` are duel-mode leftovers.

### 2.3 What a round is
"Round" in this game means one fight: swarm or boss. Kenny counts them, the announcer calls them, and the round art is `2*(night+1) - (swarm?1:0)` (in main.js). Two rounds per night, twelve per year.

### 2.4 What a boss is
A boss is the same `Duelist` and the same `DuelBot` as a goon with five changes:
1. Health 100 base (vs 40 for goons), scaled by year and, at the top level, by 1.9.
2. Armour 100 (goons have 0), which soaks damage.
3. One weapon, fixed by night, with a deep reserve.
4. Damage to the player is capped per hit and softened by its own zone table.
5. It gets the aimed-shot bonus and the sniper telegraph.

### 2.5 Progression between rounds and years
- Swarm → boss carries your **health, armour, guns, current weapon and magazines** (in main.js). Magazines are refilled to full capacity for the carried guns unless `window.__jthCarryAmmo === "asleft"` (in main.js).
- Boss → next night resets everything (fresh spawn, pistol, 100 health).
- Night index 0 to 5, then year +1 (in main.js). `LOOP_YEAR` is clamped to 1 to 6 and `LOOP_LEVEL` to 1 to 8 (in main.js).
- Night → fight level uses `NM = [1,2,3,4,5,8]` (in main.js), so night 6 runs at level 8. Levels 6 and 7 are never used by the story.

---

## 3. Balance: every tunable, its value, what it controls

Values are the ones in force in **story mode**, which is what the live game plays. Where the base engine and the story layer disagree, the story value is listed and the base value is named underneath. Story overrides are applied at `main.js` (`WEAPONS[id].dmg = BALANCE[id].dmg`, plus `pellets` and `rate`).

### 3.1 Movement (`main.js`, `var MOVE`)

| Constant | Value | Controls | If it moves |
|---|---|---|---|
| `run` | 6.2 m/s | Top ground speed | Above ~7 the courtyard feels arcade-slippery and the bots never catch you in the open |
| `crouch` | 2.6 m/s | Crouch-walk speed | Also the threshold for footstep audio (`speed > crouch + 0.5`) |
| `accel` | 55 m/s² | How fast you reach top speed; applied as `accel * (onGround ? 1 : airControl) * dt` | Below ~35 turns feel mushy and strafing duels get sloppy; above ~80 it reads as teleporting |
| `airControl` | 0.3 | Fraction of `accel` while airborne | Raising it enables Quake-style air strafing and breaks the level's cover assumptions |
| `gravity` | 22 m/s² | Fall rate | Tied to `jump`; change both or jumps change height |
| `jump` | 7.4, then **× √1.6 = 9.36 m/s** at `main.js` | Jump take-off speed | 9.36 m/s gives a ~2.0 m apex at g=22. This line is the "jump twice as powerful" tweak; removing it shortens every jump and makes two ledges unreachable |
| `eye` | 1.62 m | Camera height standing | Also the head hit-zone height |
| `eyeCrouch` | 1.15 m | Camera height crouched | Head zone scales by 0.78 when crouched |
| `radius` | 0.4 m | Capsule radius | Doors and the crawl zone are cut to this |
| `height` / `heightCrouch` | 1.8 / 1.3 m | Capsule height | Ceiling clearance uses it |
| `step` | 0.48 m | Max step-up height | Lower it and the deck planks and kerbs stop being walkable |

Chill mode overrides: `jump 4.6`, `gravity 11` for the player (in main.js).

### 3.2 Health, armour and damage (`RULES`, hit zones, `BALANCE`)

| Constant | Value | Controls | If it moves |
|---|---|---|---|
| `RULES.spawnHealth` | 100 | Player and boss base health | The whole damage table is calibrated to 100 |
| Player armour (`vest`) | 100 | Soak pool, set at fight start (in main.js) | See the block formula below |
| Boss armour (`vest`) | 100 | Same, for the boss | Boss fights are balanced around the boss surviving roughly two extra body hits |
| Goon armour | 0 | Swarm enemies have none | Giving them any makes the wave a slog |
| Boss armour charge (`player.armour`) | 1 | One free death per boss fight, returns you at 30% health (`main.js`, in main.js) | 0 makes boss fights brutal; 2 makes them trivial |
| `JTH_BOSS_MAX_HIT` | 90 | Hard cap on one boss hit to the player, divided by the year factor (in main.js) | This is the anti-one-shot rule; raise it and the sniper boss one-shots you through armour |
| `JTH_ZONE_MUL` | head 4, chest 1, gut 1.25, legs 0.55 | The **player's** damage multipliers by hit zone (boss fights) | Head 4 is why a scoped rifle headshot ends a boss |
| `JTH_BOSS_ZONE_MUL` | head 1.05, chest 0.48, gut 0.78, legs 0.30 | The **boss's** damage multipliers when it shoots you | This is the boss softening; remove it and the sniper boss kills in one body shot |
| Zone geometry | head y+1.62 r 0.24, chest y+1.22 r 0.30, gut y+0.86 r 0.30, legs y+0.40 r 0.26 (in main.js) | Where the zones are on a standing body | Crouch scales the heights by 0.78 |
| `YEAR_HP` | `min(2.5, 1 + 0.5*(year-1))` → 1, 1.5, 2.0, 2.5, 2.5, 2.5 | Enemy health by year (in main.js) | Applied to every non-player at fight start |
| `YEAR_DMG` | `min(1.75, 1 + 0.25*(year-1))` → 1 … 1.75 | Damage the player takes, by year | Applied in `Duelist.damage` for the player only (in main.js) |
| `YEAR_AIM` | `max(0.6, 1 - 0.1*(year-1))` → 1 … 0.6 | Multiplies enemy aim error, so later years aim tighter | Below 0.5 the bots become laser-accurate |
| `YEAR_GOONS` | `min(3, year-1)` → 0, 1, 2, 3, 3, 3 | Extra enemies per swarm | See the enemy-count formula |
| `JTH_BOSS_HP_MULT` | 1.9, applied only at `level >= 8` (in main.js) | Night 6 boss health: 190 | This is the only per-night boss health step |

**Damage formula** (`main.js` and, for boss fights, the later override at `main.js`):

```
raw     = dmg * retain ^ (max(0, distance - 2) / (range || 20))
if zoomed (AR or sniper, scoped/aimed): raw *= 1.3
raw    *= zoneMultiplier
blocked = (zone === head) ? 0 : min(raw * (1 - ap), vest * 2)
vest   = max(0, vest - blocked / 2)
dealt   = raw - blocked
```

Two consequences worth keeping: **headshots ignore armour entirely**, and armour is worth twice its remaining points, so 100 armour soaks about 200 damage before it is spent.

### 3.3 Weapons in force in story mode

`WEAPONS` base table is `main.js`; the GTA profile rewrites it at `main.js`; `BALANCE` overrides damage, pellets and rate at `main.js`.

| Gun | `dmg` | Pellets | Rate (s between shots) | Spread | Mag | Reload (s) | Armour pierce `ap` | Falloff `retain` | Ammo pool | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| `pst` Pistol | 28 | 1 | 0.30 | 0.012 | 12 | 1.5 | 0.50 | 0.85 | none (mag only) | Spawn gun. Reserve refills to 12 when fully dry |
| `sg` Shotgun | 24 | 8 | 0.90 | 0.075 | 6 | 2.8 | 0.65 | 0.50 over 8 m | shells | 192 damage point blank, half that by 8 m |
| `smg` SMG | 16 | 1 | 0.07 | 0.035 | 30 | 2.2 | 0.55 | 0.80 | nails | Fastest body shredder at close range |
| `ar` Assault rifle | 34 | 1 | 0.11 | 0.018 | 30 | 2.5 | 0.75 | 0.97 | nails | The all-rounder; scoped it does +30% |
| `snp` Sniper | 100 | 1 | 1.10 | 0.002 | 5 | 3.0 | 0.80 | 0.99 | cells | Pierces; scoped +30% and halves your move speed |
| `rl` Rockets | **0** direct | 1 | 1.20 | n/a | 1 | 1.75 | 0 | 1.0 | rockets | `splash 440`, `radius 6`. Story sets direct damage to 0, so rockets hurt by splash only. Present on night 3 only |

`zoom` is +30% and applies to `ar` and `snp` only. For the player it requires `isScoped()`; for the boss it requires `aimed` (1.2 s of continuous sight, in main.js).

Weapon switch takes **0.35 s** and adds at least 0.1 s to the fire cooldown (in main.js). Switching cancels a reload.

**If a value moves:** the shotgun and the sniper are the two that change the game's character. Raising shotgun pellets or lowering its rate turns every room into a one-tap. Lowering `snp.dmg` below about 90 breaks the "one clean scoped headshot" promise the boss fights are built on. `retain` is per metre beyond 2 m, so halving it halves effective range, which is a bigger change than it looks.

### 3.4 Enemy difficulty curve (in main.js)

Per level `r` (1 to 8), with `t = (r-1)/7`, the curve interpolates between two endpoints and rounds `sight` to an integer and the rest to 3 decimals.

| Setting | Easy | Normal | Hard |
|---|---|---|---|
| `react` (s before it may fire after engaging) | 1.6 → 0.9 | 0.85 → 0.35 | 0.35 → 0.15 |
| `aimErr` (radians of jitter on yaw and pitch) | 0.38 → 0.22 | 0.14 → 0.06 | 0.06 → 0.02 |
| `sight` (metres it can notice you) | 12 → 17 | 18 → 26 | 24 → 32 |
| `dmg` | 0.4 → 0.65 | 0.6 → 0.9 | 0.8 → 1.0 |
| `slow` | 0.6 → 0.3 | 0.2 → 0 | 0.1 → 0 |
| Banned guns | levels 1-4 ban rl/snp/ar/smg; 5-7 ban rl/snp; 8 bans snp | levels 1-6 ban snp | none |

Normal, computed per level (this is what the live game uses):

| Level | react | aimErr | sight | dmg |
|---|---|---|---|---|
| 1 | 0.850 | 0.140 | 18 | 0.600 |
| 2 | 0.779 | 0.129 | 19 | 0.643 |
| 3 | 0.707 | 0.117 | 20 | 0.686 |
| 4 | 0.636 | 0.106 | 21 | 0.729 |
| 5 | 0.564 | 0.094 | 23 | 0.771 |
| 6 | 0.493 | 0.083 | 24 | 0.814 |
| 7 | 0.421 | 0.071 | 25 | 0.857 |
| 8 | 0.350 | 0.060 | 26 | 0.900 |

Then the year scales the result: `dmg *= YEAR_DMG`, `aimErr *= YEAR_AIM` (in main.js).

**Story mode always runs `normal`.** `game.difficulty` is initialised to `"normal"` (in main.js) and the shell never passes a difficulty into the fight. The only difficulty UI is in the duel menu (in main.js), which story mode does not reach.

**A caution about `dmg`:** in story mode the curve's `dmg` multiplier is computed and then never used. The story branch of `Duelist.damage` returns before the code that applies it (`Duelist.prototype.damage`, in main.js). Only `YEAR_DMG` reaches the player. If you want the curve's damage scaling to matter, you have to move that multiplication above the early return.

### 3.5 Level and year scaling (in main.js)

| Quantity | Formula | Values |
|---|---|---|
| `LOOP_LEVEL` | clamp 1..8 from `?level=` | story passes `NM[night]` = 1,2,3,4,5,8 |
| `LOOP_YEAR` | clamp 1..6 from `?year=` | 1 to 6 |
| Enemy move speed multiplier `SPEEDM` | `[.75,.8,.85,.9,.95,1,1,1][level-1]` (in main.js) | Level 1 goons move at 75% of your speed |
| Swarm enemy count | `LOOP_LEVEL + YEAR_GOONS` extras, plus 1 rival = `LOOP_LEVEL + 1 + YEAR_GOONS` | Night 1 year 1: 2. Night 3 year 1: 4. Night 6 year 3: 8 + 1 + 2 = 11 |
| Boss count | 1 | — |
| Gauntlet (Quick Battle) | bosses 2..level as extras, `NM2 = [1,2,3,4,5,8]` | 6 rounds |

`SPEEDM` is applied to the bot's own body only (in main.js), so enemies are slower early and reach parity at level 6. The player's speed is never scaled by level.

### 3.6 Pickups and timing (`RULES`, `createPickups`)

| Constant | Value | Controls |
|---|---|---|
| `pickupRespawn` | 30 s | How long a taken weapon or ammo box stays gone |
| `pickupRadius` | 0.9 m | Horizontal reach to pick up |
| Vertical reach | ±1.2 m (in main.js) | You cannot grab a gun from a balcony above it |
| Ammo box in story | +1 full magazine (`cap`) of reserve per matching gun (in main.js) | One box per gun that shares the ammo type |
| `AMMO_BOX` base amounts | shells 10, nails 25, rockets 6, cells 15; GTA profile 8/30/8/4 | Only used outside story mode |
| `RULES.ammoMax` | shells 100, nails 100, rockets 50, cells 100 | Cap per pool |
| Countdown `LOCK_S` | **2.7 s** (`const LOCK_S=2.7`), with a `go` flash after it | Movement is allowed, firing is not, until the lock clears |
| Result hold | 3 s (`__winPending`, `__dying`) | Time before the result posts to the shell |
| Hitstop | 0.05 s player death, 0.09 s normal kill, 0.14 s boss kill (`main.js`, in main.js) | Freeze frames on impact |
| Boss kill slow motion | 1.7 s at 0.35× speed (in main.js) | The boss death beat |

---

## 4. Movement and combat feel

Everything here was tuned deliberately. The comments and the odd constants are the record of that tuning; treat them as load-bearing.

**Camera.** `PerspectiveCamera(78, aspect, 0.05, 100)` (in main.js), rotation order `YXZ`. FOV 78 is wide on purpose: it makes the courtyard read as a room you can cross quickly, and it is what the bots' sight ranges were tuned against.

**Look.** Per look delta:

```
sens    = 0.0022 * (window.__lookMul || 1) * (scoped ? (scopeStage === 2 ? 0.3 : 0.6) : 1)
yaw    -= lookDX * sens
pitch   = clamp(pitch - lookDY * sens, -1.45, 1.45)
```

(`main.js`.) So the sniper's first scope stage is 60% sensitivity and the second is 30%. `__lookMul` is the "VIEW: 1ST" multiplier button, persisted as `localStorage.jth_look`. Pitch is clamped to ±1.45 rad (±83°), so you cannot look past vertical.

**Scope slows you.** With the sniper scoped, `game.__slowFactor()` returns **0.5**, which halves the whole simulation step for you (`main.js`, applied at `main.js`). It returns 1 when the fight is not playing, you are dying, or the win is pending, so the slowdown never leaks into menus or the death beat. With the rocket launcher out your move speed is **0.7×** (in main.js).

**Acceleration, not velocity.** Movement approaches the target velocity at `accel * dt` (55 m/s² ground, 16.5 in air). That is why strafing feels crisp but not instant, and why air control exists at all: it is a deliberate 30% of ground authority.

**Jump.** 9.36 m/s take-off, 22 m/s² gravity, ~2.0 m apex. It is a big jump: the upper platforms are at y = 2.9 and the rocket launcher sits at y = 5.8, reachable only by stacking jumps.

**Recoil is view-model only.** Firing calls `game.viewKick(w)` with strength 1.6 for rockets and grenades, 0.4 for any weapon faster than 0.2 s between shots, 1 otherwise (in main.js). The view model takes `recoil = min(0.6, recoil + 0.25*strength)`, decays as `exp(-9*dt)`, and offsets the rig by `recoil*0.05` on Z and `recoil*0.07` on X (in main.js). **The camera does not kick.** That was a deliberate choice: on a phone, camera recoil fights your thumb and makes the aim feel broken.

**Footsteps** fire every 2.3 m of ground travel, and only above crouch speed plus 0.5 (in main.js). Crouching is therefore genuinely silent.

**Hit reaction.** Damage sets `hurtT = 0.25`; the HUD flashes red while `hurtT > 0.2`. Explosions pass a `kick` vector that adds velocity and lifts you off the ground. Bullets do not push you.

**Hitstop and slow motion** (in main.js): 0.09 s freeze on an ordinary kill, 0.14 s on a boss kill, then 1.7 s of 0.35× slow motion for the boss. Player death freezes 0.05 s. These are the "it feels like it connected" beats; removing them makes kills read as texture pops.

**Death choreography.** Each death picks `fling`, `crumple` or `boss`, then steers the body away from the attacker, refusing directions that would put it through a wall, off a ledge, or on top of a pickup, trying up to six 15° alternatives before falling back to `crumple` (in main.js). Blood pool and scream are per-body.

**Anti-fall guard.** If a body ends up outside the arena bounds or below y = -1, it is teleported back to its last safe grounded position (in main.js). This exists because a ragdoll or a jump near the front wall could otherwise drop you out of the level. Do not remove it without replacing it.

**Water.** The pool slows to 0.6× (`slowAt`, in main.js). The lightning gun is barred while a bot is in water (in main.js), a Quake rule kept because a beam through a pool reads as cheating.

---

## 5. The AI

One class, `DuelBot` (in main.js), drives every enemy: goons, bosses, and Quick Battle opponents. There is no separate boss brain. The boss is a `DuelBot` with different numbers and one extra patch, `installBossFairness` (in main.js), installed only for `encounter=boss` (in main.js).

### 5.1 The loop
`tick(dt)` runs every frame. Thinking is throttled: `thinkT` counts down and `think()` runs every **0.25 s** (in main.js). Everything else (aim, fire, move) is per frame.

State on the bot: `goal`, `path`, `pathI`, `thinkT`, `seenT`, `lastSeen`, `strafeDir`, `strafeT`, `fireAt`, `frozen`, plus `stuckT/stuckP/stuckQ/stuckAcc/stuckI`, `stuckJump`, `detourT/detourX/detourZ`, `engageT`, `lastSwitch`, `wasFight`.

### 5.2 Seeing you
Once per think, if you are alive and within `sight` metres (18 to 26 on normal), it raycasts eye to eye against the arena's collision boxes plus its `sightBoxes`. A clear line sets `seenT = game.time` and records your position. Everything downstream keys off `seenT`:

- **In combat** if `game.time - seenT < 2.5 s`.
- The boss's `aimed` state needs `seenT` within 0.25 s (in main.js).
- The sniper telegraph needs `seenT` within 0.35 s (in main.js).

So losing line of sight for 2.5 s is what makes it go back to hunting, and breaking sight for a quarter second is what stops the boss's aimed shot.

### 5.3 Pathing
There is a hand-authored nav graph per arena: `nodes` and `edges`, 159 nodes on the Sunset Strip (`window.__duel.arena.nav`). `findPath` is plain BFS over edges (in main.js). `nearestNode` matches within 2.6 m vertically so a bot on a balcony does not try to walk to a ground node.

When not in combat it picks a goal in this order (in main.js): the nearest un-taken weapon it wants, else the nearest ammo box it wants, else a node near your position with ±2 m of jitter, else any node. In story mode the first two are disabled (see 5.6), so it always comes to you.

Path following: advance the node index when within 0.5 m horizontally and 1.4 m vertically; crouch on edges flagged `crouch`; jump on edges flagged `hop` when within 1.6 m of the node.

### 5.4 Combat movement
`combatMove` (in main.js) does this:

- Strafe perpendicular to you, flipping direction every **0.5 to 1.2 s**, with a **25%** chance of a jump on each flip.
- Hold a preferred distance of **7 m** (1.2 m if it is holding the axe). Close if further than `want + 3`, back off if nearer than `want - 3`.
- Face you with `__faceYaw`, and aim at `__faceYaw + rand(-aimErr, aimErr)` with pitch `atan2(dy, dist) + rand(-aimErr, aimErr)`, clamped to ±1.2 rad.

**Body yaw is rate-limited to 9 rad/s** (`main.js`: `_mx = 9*dt`), and aim pitch eases at `dt*10` (in main.js). This is the fix for the enemy "shiver" that was the top-priority bug in December: shot aim error used to be added straight onto body yaw every tick, so enemies vibrated. The rate cap and the separate `__faceYaw` / `__aimYaw` split are what make them turn smoothly. Do not write aim error onto `yaw` directly.

### 5.5 Firing
It only fires when `game.time - engageT > react` (0.35 to 0.85 s on normal), i.e. after a visible reaction delay from the moment combat started. It switches weapon if the wrong one is out and it has not switched in the last **3 s**, then calls `game.arsenal.fire(a)`. For rockets and grenades it re-aims pitch at your feet plus 0.15 m first, so it lobs rather than firing flat.

Weapon choice (in main.js): rockets beyond 5 m, sniper beyond 16 m, shotgun under 7 m, SMG under 9 m, else rifle, else SMG, else shotgun, else pistol.

### 5.6 What is switched off in story mode
`installCombatBalance` (in main.js) does this for every bot when the encounter is not a swarm, and the story layer does it for all bots (in main.js):

- `wantWeapon`, `wantAmmo` return null and `chooseWeapon` returns the current gun.

So in story mode **no enemy ever picks anything up or changes weapon**. Combined with the pickup rule that only the player may take items in story mode (in main.js), every goon stays on the pistol it spawned with (12 loaded, 120 reserve) and every boss stays on its assigned gun. The weapon-priority logic above is live only in duel and Quick Battle modes.

### 5.7 Where difficulty actually comes from

In story mode, in order of effect:

1. **Enemy count.** `LOOP_LEVEL + 1 + YEAR_GOONS`, from 2 on night 1 to 11 on night 6 of year 3 or later.
2. **Boss health and armour**, plus `YEAR_HP` up to 2.5× and the 1.9× at level 8.
3. **Reaction time** `react`, 0.85 s down to 0.35 s, which is the difference between a goon that watches you cross the courtyard and one that shoots on sight.
4. **Aim error** `aimErr`, 0.14 down to 0.06 rad, times `YEAR_AIM`.
5. **Sight range** 18 to 26 m, which decides whether you can flank at all.
6. **Enemy move speed** 0.75× to 1.0× of yours.
7. **Damage taken** from `YEAR_DMG`, up to 1.75×.

Not from: the curve's `dmg` (dead in story, see §3.4), the swarm `×0.15` softening and the `×2` multiplier in `Duelist.damage` (both unreachable in story, see §10), or enemy weapon variety (story enemies never switch).

### 5.8 The boss-specific layer
`installBossFairness` adds four things:

- **Second chance.** One armour charge. A lethal boss hit spends it, sets health to 30% of the fight's start health, and shows `ARMOUR BROKEN`. The next lethal hit kills (in main.js).
- **Damage cap.** No single boss hit to you exceeds `90 / yearFactor` (in main.js).
- **Softer boss zones.** The boss's damage uses `JTH_BOSS_ZONE_MUL` (chest 0.48, legs 0.30) while yours uses `JTH_ZONE_MUL` (head 4, chest 1) (in main.js). This asymmetry is the whole boss balance.
- **Sniper telegraph.** While the boss sees you and its fire cooldown or weapon switch is within **0.85 s**, a red screen edge and a `SNIPER ON YOU / MOVE OR GET BEHIND COVER` bar fill up (`main.js`, in main.js). It is the only warning the game gives.

Boss health also gets `×1.9` at level 8 (in main.js), which is night 6.

---

## 6. Weapons: numbers, where they are, and the placement rules

### 6.1 What each gun is for

| Gun | Role | Why it exists |
|---|---|---|
| Pistol | Always there, never runs dry | Guarantees a fight can always be finished. 28 damage, 12 rounds, 1.5 s reload |
| Shotgun | Room-clearing at contact range | 8 pellets × 24, falls off hard (retain 0.5 over 8 m). Rewards closing distance |
| SMG | Sustained close pressure | 16 at 0.07 s, 30 rounds. The goon-killer |
| Assault rifle | The default answer | 34 at 0.11 s, 30 rounds, retain 0.97, scoped +30%. The best all-round pick on every night |
| Sniper | The duel-winner | 100, pierce, scoped +30%, but 1.1 s between shots and half speed while scoped |
| Rockets | The night-3 treat | Splash 440 in a 6 m radius, direct damage 0. One tube, one round, 1.75 s reload. Removed from every other night |

### 6.2 Placement on the Sunset Strip (`var ARENA4`, in main.js)

Coordinates are world metres: X runs -5 to 31, Z runs 0 to 32, Y is up.

| Item | x | y | z | Where that is | Why there |
|---|---|---|---|---|---|
| Rocket launcher | -2.7 | 5.8 | 5.4 | Top of the west rooftop | The highest, most exposed pickup in the map. You have to climb and stand still |
| Sniper | 13 | 2.9 | 4.9 | Upper platform, centre front | Long sightline down the courtyard, but you are silhouetted |
| Assault rifle | 3.6 | 2.9 | 4.9 | Upper platform, west | The safe, early gun. Reachable in one jump from the west spawn |
| SMG (west) | 2.6 | 0 | 13.5 | Ground, west side | Near the west spawn, so a rush gets a close-range gun |
| SMG (east) | 23.4 | 0 | 13.5 | Ground, east side | Mirrors the west SMG so neither side is favoured |
| Shotgun | 13 | 0 | 15.2 | Ground, centre, near the gate | The contested centre pickup |
| Rocket ammo ×2 | 9 / 17 | 2.9 | 4.9 | Upper platform, both sides | Feeds the launcher without putting ammo on the rooftop |
| Nails ×2 | 7.5 / 18.5 | 0 | 12.6 | Ground, mid | Feeds SMG and rifle |
| Cells ×2 | 4.4 / 21.6 | 0 | 6.1 | Ground, front corners | Feeds the sniper, far from it |
| Shells ×2 | 10.6 / 15.4 | 0 | 13.4 | Ground, centre | Feeds the shotgun next to it |
| Shells | 13 | 0 | 29.9 | Back street, past the gate | A reason to leave the courtyard |
| Nails | 24.5 | 0 | 26.8 | Back street, east | Same |

### 6.3 The placement rules

1. **One of each gun, two SMGs.** Duplicates only where symmetry matters.
2. **Ammo never sits on the gun it feeds.** Every ammo box is at least a few metres from its weapon, so picking up a gun is a two-step commitment.
3. **Height equals risk.** The two best guns (sniper, rockets) are the two you must climb to, and the climb is in the open.
4. **Both spawns get an equal first gun.** West spawn has the SMG at 2.6, east spawn the SMG at 23.4, mirrored.
5. **The centre is contested.** Shotgun at 13, 15.2, shells at 10.6 and 15.4.
6. **Two boxes outside the courtyard.** The back street boxes are the only reason to walk through the gate, which is where a boss will follow you.
7. **Respawn is 30 s** (`RULES.pickupRespawn`), so gun control matters but never locks anyone out.
8. **Only the player picks up in story mode.** Bots are excluded from pickups entirely (in main.js).
9. **Rockets are a night-3 privilege.** `installCombatBalance` deletes every `rl` and `rockets` pickup unless `loopEncounter.level === 3` (in main.js). Verified at runtime: level 1 has no `rl` item, level 3 has `rl` plus two rocket boxes.
10. **Pickups are visually telegraphed.** Each weapon sits on a station crate with a floating label (`PISTOL`, `SMG`, `RIFLE`, `SNIPER`, `SHOTGUN`, `ROCKETS`) that scales with camera distance, and a torus halo for ammo (in main.js).

---

## 7. Level structure

### 7.1 There is one level

This is the most important structural fact for a new developer: **all six nights and all six years are fought in the same arena.** There is no procedural generation and no per-night map. What changes per night is difficulty numbers, the enemy count, which guns exist, the lighting grade and the dark ladder. The other three arenas in the code (`childs`, `cove`, `fort`) are duel/Quick Battle leftovers and are not reachable from the story.

### 7.2 The arena's modules

`buildArena4` (in main.js), plus the venue patch on `main.js`:

| Module | Extent | Function |
|---|---|---|
| Courtyard deck | x -5..31, z 0..21; deck plane 26 × 14.7 at z 7.35 | The main fighting floor. Tiled |
| Pool | x 8.6..17.4, z 7.6..11.8 | Slows movement to 0.6×, splits the floor in two |
| Upper platforms | y 2.9, along z 4.9 | Sniper and rifle, jump-reachable |
| Rooftop | y 5.8, west | Rocket launcher |
| Front wall and gate | z 21, wall segments at x 0..8, 12..14, 18..31 | Two gaps (8..12 and 14..18) are the ways through |
| Back street and garden | z 21..32, outer wall at z 32 | Palms, hedge, deck planks, two ammo boxes |
| Ceiling | y 8.5 | Caps the rocket jump and the rooftop |
| Walls | height 7 | The arena reads as a walled compound, never an invisible boundary |

The arena reports `w: 26, d: 16` (`ARENA4`), 159 nav nodes, and its collision boxes carry a `noShot` flag on the perimeter so shots cannot leave the map.

### 7.3 How a fight is composed

`game.start()` (in main.js) does the composition, in this order:

1. Reset arsenal and every pickup to un-taken.
2. Place the player and the rival on two distant spawn points from the arena's spawn pool, avoiding points used in the previous round.
3. In story mode, place every extra enemy on a nav node at ground level at least **8 m** from the player, spread evenly by index with a per-round rotation (in main.js).
4. Set the rival frag counter to `1 + extras.length`, which is how the HUD shows how many enemies are left.
5. Unlock the fight and start the lock countdown.

### 7.4 How difficulty scales across the level

Per night (`level` 1, 2, 3, 4, 5, 8):

| Night | Fight level | Enemies (year 1) | Enemies (year 3+) | Boss gun | Boss health (year 1) |
|---|---|---|---|---|---|
| 1 | 1 | 2 | 5 | pistol | 100 |
| 2 | 2 | 3 | 6 | pistol | 100 |
| 3 | 3 | 4 | 7 | SMG | 100 (plus rockets in the map) |
| 4 | 4 | 5 | 8 | shotgun | 100 |
| 5 | 5 | 6 | 9 | rifle | 100 |
| 6 | 8 | 9 | 11 | sniper | 190 |

Boss guns come from `["pst","pst","smg","sg","ar","ar","ar","snp"][level-1]` (in main.js), so level 8 is the sniper, which is the only boss that can punish you at range.

### 7.5 Night look and the dark ladder

- `applyNightLook` (in main.js) grades the scene per night: `T = 0.05 + 0.45 * ((level-1)/5)`, mixing every light and material towards a cool night palette as T rises. It also shows a `Night falling...` cover until the vegetation pack has loaded, and re-applies itself once when it has (polling for up to 40 s).
- `lighting.js` owns light **intensity**. Its ladder is **2 to 6 only** (2 lightest, 6 darkest) with factors `{2: 0.72, 3: 0.56, 4: 0.40, 5: 0.20, 6: 0.06}`. A match starts at 2 and steps one darker as rounds accumulate: rounds 1-2 are 2, round 3 is 3, round 4 is 4, round 5 is 5, round 6 and later are 6. A manual slider in the pause card overrides the step for the rest of the match; a fresh match resets it.
- The file's own comment says `applyNightLook` no longer writes intensity at all and that lighting.js is the single owner. If you add lighting, add it there.

---

## 8. The small decisions that make it play well (do not undo these by accident)

These are the ones you cannot infer from a value, only from why the value is there.

1. **Aim error goes on the aim, never on the body yaw.** `__faceYaw` turns the body at a capped 9 rad/s; `__aimYaw` and `__aimPitch` carry the jitter. Writing jitter onto `yaw` is the bug that made every enemy shiver, and it was the top-priority defect in December. Keep the split.
2. **The pistol can never be fully dry.** At zero loaded and zero reserve the reserve refills to 12. It is what stops a fight becoming unwinnable after a bad ammo run.
3. **Armour is worth twice its number.** `blocked = min(raw*(1-ap), vest*2)`, then `vest -= blocked/2`. 100 armour absorbs about 200 damage.
4. **Headshots ignore armour completely.** The only exception is the boss's own zone table, where head is 1.05 rather than 4.
5. **Bosses get a free death, players get a warning.** The armour charge and the `SNIPER ON YOU` bar exist so that a boss can be lethal without being unfair. Both are deliberate.
6. **The boss's damage cap (90 / year) is what stops one-shot deaths** as the year multiplier climbs. `YEAR_DMG` and the cap work as a pair.
7. **Rockets are removed on every night except 3.** This is not an oversight; it is the reason night 3 has its own identity.
8. **Enemies do not pick up guns in story mode.** Goons stay on the pistol so the wave is a shooting problem, not a scavenging race.
9. **The result card waits for the win/lose art to load** before it arms its 2 s timer (in main.js). That is why a fight never ends on a blank frame on a slow phone.
10. **The fight is frozen by whoever holds the pause lock, and only released when every holder lets go.** Menu, feedback panel, portrait gate and the game's own pause overlay all share it (`menu-pause.js`). Closing the menu last never leaves a frozen fight.
11. **Portrait is blocked, not letterboxed.** On a taller-than-wide screen the fight pauses and a card asks you to turn the phone (`portrait-gate.js`). The margin is 1.02 so a two-pixel resize cannot flip it.
12. **Full screen is taken on the first gesture and exit is suppressed.** Every pointer, touch and mouse-down tries `requestFullscreen({navigationUI:'hide'})`; `document.exitFullscreen` is wrapped so the game cannot be dropped out of it by accident (`fullscreen-shell.js`). Browsers require the gesture, which is why the title screen has a tap target.
13. **The dark ladder steps with rounds and yields to the player.** If you take the slider, the automatic stepping stops for that match (`lighting.js`).
14. **Cards advance on swipe, click, arrow keys, Enter and Space, with a 300 ms debounce** and a guard that ignores input if the view changed underneath (in main.js). That guard is what stops a double tap skipping two cards.
15. **Audio is unlocked on the first pointer event** (in main.js), because browsers block autoplay. Nothing plays before a gesture, and music off is the default in Settings.
16. **The night look is applied twice**: once at fight start and once after the vegetation pack finishes loading, with a `Night falling...` cover in between (in main.js). Without the second pass the courtyard is lit wrong on a slow connection.
17. **Anti-fall guard.** Any body outside the bounds or below y = -1 is returned to its last grounded safe spot. Ragdolls and jump-heavy play need it.
18. **Spawn fairness.** Enemies spawn at least 8 m from the player, and the player and boss spawn on points unused in the previous round.
19. **The HUD's enemy counter is set to `1 + extras.length`**, so "how many left" is always one counter, not a separate boss indicator.
20. **Story cards never show numbers for the choice.** The kit text names the effect in words; the exact figures appear in a strip only after you choose.

---

## 9. The engineering map

### 9.1 Files on the host

| File | Size | What it owns |
|---|---|---|
| `index.html` | 2,293 B | The shell document. Loads everything, in order: `main.css`, `meshopt_decoder.js`, `main.js?v=53`, `chill-lofi.js`, `lighting.js?v=53`, `portrait-gate.js?v=53`, `menu-pause.js?v=53`, `venue-textures.js`, `fullscreen-shell.js?v=53`, `install.js?v=2`, `poster.js?v=4` |
| `main.js` | 9,510,453 B | The entire game: React story shell, embedded fight document, three.js engine, arena, AI, combat, story layer, patches |
| `main.css` | 1,208 B | Shell and poster styles |
| `lighting.js` | 4,615 B | Owns light intensity. The dark ladder 2-6, the pause-card slider |
| `menu-pause.js` | 5,153 B | Holds the fight while the hamburger menu is open; shares the pause lock |
| `portrait-gate.js` | 3,760 B | Blocks the fight in portrait |
| `fullscreen-shell.js` | 3,709 B | Fullscreen on gesture, blocks exit, relayout |
| `chill-lofi.js` | 3,461 B | Chill Room: hides the countdown, ambient lines |
| `venue-textures.js` | 9,922 B | Venue texture set |
| `poster.js` | 4,709 B | Title poster |
| `install.js` | 6,260 B | PWA install prompt |
| `meshopt_decoder.js` | (vendored) | GLTF mesh decompression |
| `sw.js` | — | Service worker, cache `jth-shell-v166-music1`, precaches the shell |
| `manifest.json`, icons | — | Installable app |
| `art/` | 76 files | 56 webp, 18 mp3, 2 fonts |
| `round1`…`round12`, `card-woman-1`…`8` (clue/intro/react), boss portraits, `hero`, `kenny` | — | Card art |
| `*.mp3` at root | 25 + 18 in `art/` | Soundtrack, announcer (r1-r12, fight, win, lose), fight SFX |
| `jth-intro-v5h.mp4`, `ji-ti-hei-ending-b-v4a.mp4`, `mei-meet-demo-*.mp4` | — | Films |
| `girls/`, `images/` | empty in the 17 Dec backup | Model and image folders kept for compatibility |

### 9.2 How `main.js` is laid out

It is a concatenation, not a build. Regions, by line:

| Lines | Contents |
|---|---|
| 1-3 | Fade helper, intro overlay, audio autoplay gate |
| 4 | React 18.3.1 + scheduler + jsx-runtime, esbuild output |
| 5-22 | Zone tables, boss fairness patch |
| 23-92 | Small combat patches (slow factor, hit handling) |
| 93-98 | `runEngine(query)`, the boot that builds the three.js scene |
| 99 | The engine: `MOVE`, `RULES`, `WEAPONS`, `SLOT_ORDER`, `AMMO_BOX`, `BLAST`, `ARENA`, `ARENA2/3/4`, `LIB`, `PROPS`, `POOL`, `Duelist`, `DuelBot`, `LEVELS`, `GUNS`, `VIEW`, pickups, HUD, arsenal, audio, FX |
| 100-268 | More engine and patch blocks (spawn logic, HUD, death FX) |
| 269 | Arena-4 patch: crawl zones, pool, in-water test |
| 280 | Story layer: level curve, story `WEAPONS`, `DuelBot` overrides, `GUNS` mesh data, `VIEW` offsets, GLTF loader |
| 281 | Boss looks, skins, heads, girls list and aliases |
| 283-342 | Gameplay patches (AI, spawn, end conditions, HUD) |
| 343 | Shader injections (posterisation, leaves) |
| 363 | Water, foam, lanterns, ambient animation |
| 364 | `applyLook()`: sensitivity, scope stages, view model |
| 407 | Map and venue patch: garden, palms, deck planks, gate, night ramp |
| 411 | React story UI: title, cards, kit, ending, credits |
| 412-599 | Final patches: story constants, art and music maps, story text, shell wiring |

This is why line numbers are a coarse locator: a single line can hold 5 MB of code and embedded assets. **Grep by constant name, not by line.**

### 9.3 Build and deploy

- **There is no build step.** The tree that is served is the source. Edits are made to `main.js` (or an auxiliary script) directly, the `?v=` query in `index.html` is bumped so phones pick it up, and the tree is uploaded.
- Hosting is **Cloudflare Pages** (response headers are Cloudflare, `cache-control: public, max-age=0, must-revalidate`). Production is `https://ji-ti-hei.anyinkling.com`; preview builds have gone to `https://<name>.jth-candidates.pages.dev` (`ramphs-21`, `ramphs-22`, `garden-girlsfix-1` and so on). The Pages project name and the exact upload command are **not verifiable from the build itself**; ask before assuming.
- Because there is no build, **the served tree is the only copy of the source**. A backup must include `main.js` itself, not a manifest.
- The service worker precaches the shell; when you ship, the cache name in `sw.js` must change (`jth-shell-v166-music1` today) or returning players keep the old bundle.

### 9.4 Where the code is kept (verified 19 December 2026)

| Place | What is there | Matches live? |
|---|---|---|
| Live host `ji-ti-hei.anyinkling.com` | The whole game, 170 files, `main.js` 9,510,453 B, tag `ramphs44-8` | This is the truth |
| Public repo `github.com/friedbeef1/ji-ti-hei` | Default branch `main`, 81 entries, last push 2 December 2026 03:41 UTC, `main.js` 19,314,815 B, `README.md` present, **no `HANDOVER.md`** | **No.** It is an older build, roughly twice the size, from before the tree was split into `main.js` plus auxiliary scripts |
| Drive backup `Ji Ti Hei build backup - 17 December 2026` | Build `32d27679`, `main.js` 9,509,195 B, hash `861798ab…` | Close, but not the live file |

So there are three copies and none of them agree. The live host is the only one that plays the game as it is today. **If you push this document to the repo, commit a fresh copy of the live tree in the same commit**, or the next person will read a document that describes a build the repo does not contain.

### 9.5 Testing a change before shipping

1. **Hash and tag.** `curl -sS https://ji-ti-hei.anyinkling.com/main.js | sha256sum`, and check the HUD's build tag (`ramphs44-8`) in a fight. Both tell you which build you are looking at.
2. **Boot a fight directly, without playing the story.** In the browser console on the live page:

```js
const host = document.createElement('div');
host.style.cssText = 'position:fixed;inset:0;z-index:9999;background:#000';
document.body.appendChild(host);
await window.__injectDuel(host, {arena:'sunset', manga:'1', mode:'story',
  encounter:'swarm', level:'1', year:'1', parentOrigin:'*'});
const d = window.__duel;
d.start();
// then inspect:
({state: d.state, hp: d.player.hp, vest: d.player.vest, cur: d.player.cur,
  mag: d.player.magazines[d.player.cur], enemies: d.duelists.length - 1,
  enemyHp: d.duelists.filter(x => !x.isPlayer).map(x => x.hp),
  pickups: d.pickups.items.map(i => i.kind + ':' + i.id),
  navNodes: Object.keys(d.arena.nav.nodes).length});
```

Swap `encounter:'boss'`, `level:'8'` for the sniper boss, `level:'3'` for rockets.
3. **The built-in QA harness.** Set `document.documentElement.dataset.jthQa = "1"` before a fight and it runs `runQA()` (in main.js), which scripted-kills enemies and writes a report into `#jth-qa-out`. Extra switches: `jthQaSkipSwarm="1"`, `jthQaLow="1"`, `jthQaFinish="1"`, `jthQaStartLevel`, `jthQaCredits="1"`. `window.__qaNight(n)` jumps the shell to a night; `window.__qaFreeze` freezes the sim.
4. **Phone checks that code cannot cover:** landscape lock, fullscreen entry on first tap, the pause menu, the portrait gate, the dark slider, and whether the sniper telegraph is readable at arm's length. These were repeatedly the things that broke.
5. **Do not ship a visual change without a screenshot at phone aspect.** The HUD, the telegraph box and the cards are all sized in `clamp()` against the viewport.

---

## 10. Known defects and open questions

Each item says what is understood. None of these are guesses dressed as facts: where I could not verify, it says so.

### 10.1 Where the code and the game disagree

| What the game appears to do | What the code does | Where |
|---|---|---|
| The kit and loadout cards build your character (armour +25, speed +6%, damage +10%) | The choice is stored in `picks.current` and used only to compose display text. Nothing is passed into the fight; the fight URL carries no kit parameter. **The bonuses are not applied.** | `main.js`, `main.js` |
| Rockets do heavy damage | Direct damage is set to 0 in story mode by `BALANCE.rl.dmg = 0`. Only the 440 splash hurts. | `main.js`, `main.js` |
| There is an Easy / Normal / Hard choice | The curve exists for all three, but story mode always runs `normal` and the only difficulty buttons are in the duel menu. | `main.js`, `main.js` |
| The dark ladder runs 1 to 6 | It runs **2 to 6**, and steps with rounds. | `lighting.js` |
| Six nights, six levels | Night 6 runs at fight level **8**; levels 6 and 7 are never used. | `main.js` |
| Difficulty rises with the curve's damage setting | The curve's `dmg` is computed and never applied in story mode; only the year multiplier reaches the player. | `main.js`, `main.js` |

### 10.2 Defects

1. **No source tree, and the live build has drifted from the backup.** `main.js` is a single generated file; nothing can be rebuilt from parts. The 17 December Drive backup documents `861798ab…` / 9,509,195 B, while live today is `2bbbe2a6…` / 9,510,453 B and tags itself `ramphs44-8`. Understood: edits are made in place and re-uploaded. Risk: any backup older than the live file is not the source of the live game.
2. **Kit bonuses are display-only** (above). Understood: `picks.current` has no consumer outside the UI. If the design intends real bonuses, they need to be passed into the fight and applied to `player.vest`, `MOVE.run`/`MOVE.jump` and the damage formula.
3. **The difficulty curve's `dmg` is dead in story mode.** The story branch of `Duelist.damage` returns before the multiplier is applied, and the swarm `×0.15` softening plus the `×2` multiplier sit in the same unreachable branch.
4. **Rockets have no direct damage** in story. Understood: intentional or not, the effect is that a rocket only hurts by splash, so a direct hit at the feet does less than expected.
5. **Levels 6 and 7 are unreachable.** Understood: `NM = [1,2,3,4,5,8]` deliberately skips to the hardest curve for the finale. If you add a night, extend `NM`.
6. **No enemy strafe or idle animation clips.** The model clips referenced are `walk`, `run` and `jump_start` / `jump_air` / `jump_land`. Enemies that circle you therefore slide sideways. Understood and known; it needs new clips, not code.
7. **Boss `aimed` state can flicker.** `aimTime` resets whenever line of sight is older than 0.25 s, so a player peeking in and out of cover can repeatedly deny the boss its +30%. This may be the intended counter-play; it is undocumented either way.
8. **Two owners of lighting, by agreement.** `applyNightLook` grades colour, `lighting.js` sets intensity, and the order is explicit in a comment. It works, but anyone adding light logic must respect the split or the dark ladder will fight the night grade.
9. **`/api/feedback` is not in the tree.** It is a Cloudflare Pages Function, separate from this build; the 17 December backup note says its original source was lost and a rebuild written on 14 December exists but is not archived with the game.
10. **`girls/` and `images/` are empty** in the 17 December build, so any garden-girl model loading falls back. I did not verify whether the live build now serves those files; check `curl -sI https://ji-ti-hei.anyinkling.com/girls/<file>.glb` for the specific model before assuming either way.
11. **A hidden cheat triples player health.** `applyCheat` sets `game.__hpScale = 3` and health to 300, reachable from the Konami-style sequences in `main.js`. Fine as an easter egg; do not let it ship enabled.
12. **Dead fields.** `LEVELS[].slow`, `DuelBot.fireAt`, and a duplicated `WEAPONS.rl.radius = 5` immediately overwritten by `= 6`. Harmless, but they mislead the next reader.
13. **`window.__jthNightRollback` is only partially wired.** The retry path exists in the shell (restores health, armour and score) and the fight side has a hook, but nothing in this build sets the flag that arms it. Treat night retries as unimplemented until you find the caller.

### 10.3 Open questions worth settling with the owner

- Should the kit cards actually change the fight? If yes, which of the three effects, and applied where?
- Is night 6 running at level 8 (and the 1.9× boss health) intended, or should it be level 6 with its own tuning?
- Should rockets do direct damage, or stay splash-only?
- Should story mode offer Easy / Normal / Hard, now that all three curves exist?
- Should enemies pick up guns in story mode, as they do in duel mode?
- Which copy is authoritative: the live tree, the GitHub repo (2 December, 19.3 MB `main.js`) or the Drive backup (17 December)? All three disagree; see §9.4. Only one can be the source of truth for the next change.

---

## Appendix: what was checked, and how

Read directly from the live build:

- `main.js` fetched from production, hash and line map recorded above.
- Auxiliary scripts fetched and read in full: `index.html`, `main.css`, `lighting.js`, `menu-pause.js`, `portrait-gate.js`, `fullscreen-shell.js`, `chill-lofi.js`, `sw.js`.
- Constants quoted from the code, not from notes: `MOVE`, `RULES`, `WEAPONS`, `BALANCE`, `LEVELS` and the curve, `ARENA4`, `DuelBot`, `installCombatBalance`, `installBossFairness`, `applyNightLook`, `lighting.js`.

Run against a live fight in a browser, on 19 December 2026:

| Check | Result |
|---|---|
| Night 1, swarm, year 1 | 2 enemies, both hp 40, vest 0; player hp 100, vest 100, pistol 12/36; 13 pickups (no rocket launcher) |
| Night 3, swarm, year 1 | 4 enemies; `rl` plus two rocket ammo boxes present |
| Night 6, boss, year 1 | 1 enemy, hp 190, vest 100, sniper, magazine 5/50 |
| Arena | 159 nav nodes |
| Screenshot | Boss fight HUD showing `BOSS: 1`, `ARMOUR 1`, health 100, `PISTOL 12 / 36`, build `ramphs44-8` |

Not verified, and flagged as such in the text: the Pages project name and upload command, the current contents of `girls/`, whether `__jthNightRollback` is armed anywhere, and whether the kit bonuses were ever intended to be wired.

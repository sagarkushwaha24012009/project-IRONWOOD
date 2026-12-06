# Gameplay Systems Specification

**Owners:** `GAME_DESIGNER`, `PROGRAMMER`, `NPC_AI_SPECIALIST`, `AUDIO_SPECIALIST`

---

## 1. Player Systems (On-Foot & Progression)

### 1.1 Movement & Physics
- **Controller:** `CharacterController`-driven kinematic-hybrid controller (`FixedUpdate`/tick-aligned) for predictable stairs, curbs, slopes (`<= 42°`), and zero Rigidbody jitter against static world colliders.
- **Verbs:**
  - *Walk:* `1.8 m/s` (natural indoor/town pacing, low footstep noise).
  - *Jog (Default Move):* `4.2 m/s`.
  - *Sprint:* `6.5 m/s` (governed by rechargeable Stamina bar; exhausted sprint drops back to jog).
  - *Crouch / Stealth:* `2.0 m/s` (halves capsule height from `1.8m` to `1.05m`, reduces NPC detection cone).
  - *Jump / Vault:* Modest grounded jump (`1.1m` height) plus context vault over low `<= 1.1m` fences/walls.
- **Interaction System (`IInteractable`):** Center-screen raycast (`2.4m` range, layer-masked) highlighting diegetic prompts (*[E] Open Door*, *[E] Drive 1949 Sedan*, *[E] Talk*, *[E] Buy Coffee*).
- **Character Progression (Grounded & Non-Bloated):**
  - *Reputation / Respect:* Unlocks higher-paying syndicate/town jobs and fence discounts.
  - *Practical Upgrades:* Stamina conditioning, lockpicking speed, vehicle repair discount, safe-house storage/wardrobe unlocks, and wallet capacity/stash upgrades.

---

## 2. Vintage Vehicle Systems (1940s–1950s Fleet)

### 2.1 Initial Vehicle Archetypes (5 Core Chassis)
1. **1947 *"Mercer Six"* Sedan:** Balanced 4-door workhorse, forgiving handling, everyday traffic staple.
2. **1949 *"Hudson-Line"* Fastback Coupe:** Faster top speed, looser rear suspension for escape chases.
3. **1946 *"Ironwood"* Pickup Truck:** Heavy torque for Copperhollow switchbacks and cargo deliveries.
4. **1951 *"Crestline"* Luxury Cruiser:** High-status sedan with plush interior and top-tier durability.
5. **1948 *"County Special"* Police Cruiser:** Law-enforcement pursuit vehicle with siren & spotlight.

### 2.2 Vehicle Physics & Handling
- **Physics Architecture:** `Rigidbody` + tuned `WheelCollider` suspension (with anti-roll bar script to prevent unrealistic rollovers on tight corners) and speed-sensitive steering curve so keyboard (`A/D`) feels smooth rather than twitchy.
- **Core Controls:** Throttle, Brake/Reverse, Handbrake (controlled drift), Horn, Headlights (impact night visibility & police attention), Radio Station toggle, and Enter/Exit (`[E]`).
- **Fuel & Maintenance:** Fuel gauge drains gradually on long drives; refuel at *Redwood Gas*, *Route 9 Service*, or *Ridge Gas*.
- **Vehicle Damage (Scalable):**
  - Functional health state (`100%` -> `30%` smoke & misfire -> `0%` stalled engine, push/repair required).
  - *Performance Guardrail:* **No runtime vertex mesh deformation** (too CPU/memory heavy for iGPU). Instead use modular detachable/swap damage states (bumper/hood/headlight toggle + decal/smoke particle pool) so damage looks visceral at near-zero cost.

---

## 3. Economy, Money & Shops

### 3.1 Currency & Cash Flow
- **Currency:** US Dollars (`$`, tracked in cents or integer dollars, e.g., `$125.00`).
- **Sources (Inflow):**
  - Story Missions: `$75 – $500+`
  - Side Hustles & Odd Jobs (deliveries, debt runs, towing, street races): `$25 – $120`
  - Loot / Pawnable Contraband / Safe-cracking: `$15 – $80`
- **Sinks (Outflow):**
  - Diners & Groceries (*Starlight Diner*, *Red Barn Diner*): `$2 – $12` (restores health/stamina buffs).
  - Gas Stations: `$3 – $10` (fuel + jerrycan).
  - Auto Garages (*Tony's Service*): `$20 – $150` (repairs, paint respray to drop police heat, engine/tire tuning).
  - Tailor / Wardrobe (*Vance Haberdashery*): `$35 – $200` (suits/coats that alter NPC respect or disguise wanted status).
  - Hardware & Pawn (*Miller's*): `$10 – $150` (lockpicks, flashlight, crowbar, fence stolen goods).
- **Balancing Principle:** Early game keeps money tight enough that fuel, diner meals, and repair bills matter; mid/late game rewards shift toward vehicle upgrades, front-business investments, and high-stakes jobs.

---

## 4. Mission, Checkpoint & Save/Load Systems

- **Mission State Machine (`ScriptableObject` + Runtime Runner):**
  - Linear & branching step nodes (`ReachLocation`, `TalkToNPC`, `DriveVehicle`, `StealOrDeliver`, `LoseHeat`, `ConfrontTarget`).
  - Automatic **Mission Checkpoints** saved at major objective transitions (replay from last checkpoint on fail/arrest/KO without wiping world progress).
- **Save & Load (`Studio.Persistence`):**
  - Manual Save at Safe-Houses / Motels + Checkpoint/Free-Roam Autosave slot.
  - Crash-safe atomic JSON write (`.tmp` -> `.bak` -> `.json`) storing player position/cell, active vehicle state, cash, inventory, wardrobe, town reputation, and mission graph flags.

---

## 5. NPC Systems & Law/Crime-Drama Loop

### 5.1 3-Tier Scalable NPC Simulation
- **Tier 0 (`<= 35m` from player):** Active `NavMeshAgent`, Behavior Tree / Utility AI, full facial/body animation, voice barks, reactive collision/greeting/fear, and dialogue interaction.
- **Tier 1 (`35m – 90m`):** Throttled AI tick (`2–4 Hz`), simplified spline/waypoint sidewalk walking, culled IK/facial bones.
- **Tier 2 (`> 90m` / unloaded cells):** Data-only schedule state (`ScheduleRecord`), spawning cleanly into Tier 1/0 as the player approaches.

### 5.2 Daily Routines & Location Behavior
- **Townsfolk:** Morning commute -> shop/dock/mine shift -> lunchtime diner visits -> evening tavern/home return.
- **Shopkeepers:** Tend counters during open hours (`06:00–22:00`), lock doors or call watchmen after hours.

### 5.3 Crime-Drama & Police Heat System (3 Escalating Tiers)
- **Heat Level 1 (*Disturbance / Petty Theft*):** Nearby beat cop investigates on foot; player can pay a small fine (`$15`), talk their way out, or slip out of sight.
- **Heat Level 2 (*Felony / Grand Theft Auto / Assault*):** Local police cruisers patrol roadblocks; player must break line-of-sight, change clothes at a shop/safe-house, or respray vehicle at a garage.
- **Heat Level 3 (*Regional Alert*):** Multi-town roadblocks between Alderport and Oakridge; tense highway evasion required.
- **Arrest / KO Consequence:** Confiscation of small fine + respawn outside nearest precinct/clinic with mission checkpoint intact (never permadeath).

---

## 6. Period Audio Direction (`AUDIO_SPECIALIST`)
- **Radio & Music:** Toggleable 1940s–1950s car & diner radio stations (Jazz/Swing, Blues, Country/Hillbilly, Period News Bulletins) + dynamic noir orchestral tension cues during missions/chases.
- **Spatial & Acoustic Realism:** Distinct AudioMixer snapshots for *Open Countryside*, *City Street Reverb*, *Diner Interior* (muffled street + clinking dishes), and *Vehicle Cabin* (filtered engine rumble + wind).
- **Compliance:** Strict AudioMixer bus routing (`Master <- Music <- MusicDuck`, `SFX`, `Ambience`, `UI`, `Voice`), `-24 LUFS` target, `Force To Mono` for all 3D SFX, and `Streaming` for radio/music tracks.

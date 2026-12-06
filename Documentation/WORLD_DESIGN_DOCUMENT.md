# World Design Document — Redwood Valley & Port Mercer

**Owner:** `WORLD_DESIGNER`  
**Co-Reviewers:** `GAME_DESIGNER`, `OPTIMIZATION_ENGINEER`, `STORY_SPECIALIST`

---

## 1. Macro Geography & Scale Philosophy

Rather than an empty 16 km² map that starves integrated graphics and stretches art production thin, the world is designed as a **dense, sculpted 2.4 km × 2.4 km coastal-to-ridge valley** (~3–4 minutes real-time highway drive end-to-end at 1950s cruising speeds, feeling much larger via winding ridge switchbacks, tree-lined sightline breaks, and distinct town architecture).

```text
                [NORTHERN RIDGE]
               Copperhollow (Town 3)
              (Mining & Timber Switchbacks)
                      |
               Winding Mountain Rd
                      |
  [WEST COUNTRYSIDE] -+- Oakridge Crossing (Town 2) --- [Sawmill & Rail Spur]
   (Farms & Orchard)     (Rural Hwy Junction)
                              |
                       Route 9 Highway
                      (Covered Bridge & Pinecrest Gas/Motel)
                              |
                       Alderport (Town 1)
                 (Harbor, Art Deco Downtown, Docks)
                    [SOUTHERN BAY]
```

---

## 2. Town Specifications

### Town 1 (Primary Hub): **Alderport**
- **Historical Identity:** A bustling 1940s–1950s mid-sized industrial riverfront port experiencing post-war commercial growth alongside dockyard union tensions.
- **Architectural Style:** Red-brick two-to-four-story commercial blocks, Art Deco cinema/bank facades, cast-iron streetlamps, cobbled dockside alleys, clapboard worker row-houses, and timber pier warehouses.
- **Districts & Important Locations:**
  - *Harborfront & Pier 4:* Cargo sheds, cranes, dockworker union office, smuggling drop-points.
  - *Main & Mercer Commercial Strip:* *Starlight Diner* (interior), *Mercer Union Bank* (exterior + lobby), *Vance Tailor & Haberdashery* (clothing shop), *Bijou Theater* (marquee landmark), *Alderport Police Precinct*.
  - *Foundry & Garage District:* *Tony's Service & Auto Parts* (vehicle repair/paint/garage), *Redwood Gas & Oil* (fuel + snacks), brick alleys.
  - *Elm Street Residential:* Modest 1940s bungalows, protagonist's safe-house apartment, corner newsstand.
- **NPC Population Targets:**
  - `HIGH`: 22–26 active NPCs (Tier 0/1) + 6–8 ambient vehicles.
  - `MEDIUM`: 14–18 active NPCs + 4–5 ambient vehicles.
  - `LOW`: 8–12 active NPCs + 2–3 ambient vehicles.
- **Road Connections:** Terminus of *Route 9 Highway* (northbound), *Harbor Loop Road*, and *Foundry Bypass*.
- **Unique Gameplay Opportunities:** Shop hub, car customization/repair, harbor stealth/smuggling missions, diner rumors, police pursuit alleys.

### Town 2 (Crossroads Town): **Oakridge Crossing**
- **Historical Identity:** Classic post-war agricultural crossroads and railway whistle-stop connecting rural farms to Alderport's shipping piers.
- **Architectural Style:** Timber-frame general stores, corrugated-metal grain silos, neon-signed roadside motor court, painted-wood churches, and wide gravel-shouldered streets.
- **Important Locations:**
  - *Route 9 Service Station & Red Barn Diner* (refuel, quick food, mission hub).
  - *Oakridge Rail Depot & Freight Yard* (story ambush/cargo transfer zone).
  - *Miller's Feed, Hardware & Pawn* (tool/lockpick/utility shop + fence).
  - *County Sheriff Substation* (smaller law presence, slower backup response).
  - *Orchard Lane Cottages* (residential cul-de-sac).
- **NPC Population Targets:** `HIGH`: 10–14 · `MEDIUM`: 7–9 · `LOW`: 5–6 active NPCs; 2–4 vehicles.
- **Road Connections:** Central junction linking *Route 9 South* (to Alderport), *Switchback Grade North* (to Copperhollow), and *Orchard Farm Loop* (west).
- **Unique Gameplay Opportunities:** Highway speed traps, rail-yard deliveries, fence/pawn trading, getaway shortcuts through dirt orchard lanes.

### Town 3 (Hillside Settlement): **Copperhollow**
- **Historical Identity:** Gritty Appalachian-inspired coal/copper mining & timber company town clinging to wooded steep hills.
- **Architectural Style:** Weathered plank company houses, steep corrugated tin roofs, stone retaining walls, rusted ore tipples, and smoky roadside roadhouses.
- **Important Locations:**
  - *Copperhollow Quarry & Smelter Yard* (industrial verticality, mission climax arena).
  - *Blackwood Tavern & Pool Hall* (interior, informants, card/dice side activities).
  - *Foreman's Hilltop Manor* (overlooking the valley; key faction headquarters).
  - *Ridge Gas & Repair Shack* (remote refuel/stash point).
- **NPC Population Targets:** `HIGH`: 8–12 · `MEDIUM`: 6–8 · `LOW`: 4–5 active NPCs; 1–3 vehicles.
- **Road Connections:** Steep paved/gravel *Switchback Grade* from Oakridge Crossing + hidden *Old Logging Trail* backroad down to the sawmill.
- **Unique Gameplay Opportunities:** Tight mountain driving challenges, ambush overlooks, off-road smuggling shortcuts, tavern contacts.

---

## 3. Connecting Countryside & Optional Exploration Locations
1. **Route 9 Covered Bridge & Redwood Creek:** Scenic chokepoint and natural streaming transition zone between Alderport and Oakridge.
2. **Pinecrest Motel & Diner Strip:** Neon-lit mid-highway stopover for saving, resting/advancing time of day, and roadside encounters.
3. **Abandoned Cedar Sawmill:** Optional exploration ruin hiding collectible vintage parts, secret stashes, and ambush encounters.
4. **Lighthouse Point (South Coast):** Scenic overlook west of Alderport harbor with collectible lore notes and coastal cliff road.

---

## 4. Unity 6 World-Streaming Strategy (Low-End Safe)

- **Grid Cell Partitioning:** The 2.4 km × 2.4 km valley is partitioned into a **12 × 12 grid of `200m × 200m` additive Addressable scenes** (`Cell_X_Z.unity`), plus a lightweight persistent `Terrain_Macro_HLOD` horizon shell.
- **Hysteresis Ring Radius:**
  - **`LOW` Profile:** Loads immediate `3 × 3` cell ring (`600m × 600m` active detail); cells beyond `300m` swap to merged low-poly HLOD impostor roofs/trees (`< 20` draw calls total for the whole distant valley).
  - **`MEDIUM` / `HIGH` Profiles:** Loads `3 × 3` full interior/prop cells + `5 × 5` exterior geometry ring for wider driving visibility.
- **Interior Streaming:** Enterable interiors (*Starlight Diner*, *Blackwood Tavern*, *Safe-House*, *Auto Garage*) load asynchronously as sub-scenes triggered by vestibule airlocks/door proximity, keeping exterior and interior occlusion completely isolated.
- **Streaming Anti-Hitch Rules:** Maximum `1` cell load or unload dispatched per frame using `Addressables.LoadSceneAsync(..., LoadSceneMode.Additive)`; `Resources.UnloadUnusedAssets()` invoked only during fade transitions, garage screens, or stationary pauses—never while driving at high speed.

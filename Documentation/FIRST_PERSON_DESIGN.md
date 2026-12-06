# First-Person Design & Camera Architecture

**Owners:** `ANIMATION_SPECIALIST`, `GAME_DESIGNER`, `PROGRAMMER`  
**Mandatory Rule:** **First-person is the permanent primary gameplay perspective.** Every core mechanic—walking, combat/brawling, lockpicking, shopping, driving, and world exploration—must be fully readable, responsive, and enjoyable in first-person.

---

## 1. On-Foot First-Person Camera & Rig

### 1.1 Camera & Body Architecture
- **Cinemachine 3 Rig:** `CinemachineCamera` mounted to the player's smoothed `EyePivot` (`1.68m` standing height, `0.95m` crouched height), driven by a `CinemachineBrain` on the main camera.
- **First-Person Body Presence:**
  - Dedicated first-person arms/hands viewmodel rig (`FP_Arms`) for interactions, steering wheel grip, flashlight, melee punches/blocks, and holding items—rendered with near-clip safety (`0.05m`–`0.08m`) or dedicated viewmodel projection so hands never clip into walls.
  - Lower-body shadow-only mesh (`ShadowCastingMode.ShadowsOnly`) so the player casts a grounded period silhouette and shadow without camera-clipping artifacts.
- **Motion Comfort & Anti-Sickness Controls:**
  - Independent **Horizontal & Vertical Sensitivity** sliders (`0.1x – 3.0x`), **Y-Invert**, **FOV Slider** (`65° – 100°`, default `78°`), and a **Head-Bob Toggle** (`Full` / `Subtle` / `Off`).
  - Pitch strictly clamped to `[-82°, +82°]` to prevent gimbal flip.
  - Smooth exponential crouch interpolation (`1 - exp(-12 * dt)`) so camera height changes feel frame-rate independent at 30 FPS or 144 FPS.

### 1.2 Collision & Wall Safety
- `CharacterController` (`radius = 0.35m`, `height = 1.8m`) keeps the camera pivot safely inside walls and doorframes.
- Interactive doors swing open smoothly or push away from the player with collision clearance so doors never trap the player capsule.

---

## 2. First-Person Vehicle Interiors & Driving

### 2.1 Cockpit Immersion (1940s–1950s Craft)
Each of the 5 core vehicle archetypes features an authentic first-person interior:
- **Animated Steering Wheel & Hands:** `FP_Arms` visibly grip and turn the large Bakelite/chrome steering wheel synchronized to steer angle.
- **Working Analog Dashboard:** Physical speedometer needle, fuel needle, and warm amber backlit gauges legible at night.
- **Usable Sightlines & Mirrors:** Wide windshield framing + side-window look (`Q/E` or mouse/right-stick free-look inside cabin with automatic spring-back center when steering).
- **Rear-View Mirror:** *Scalability Note:* Live render-texture rear-view mirrors are **disabled on `LOW`** (static reflective glass/tint instead) and optional/low-res (`256×128` throttled every 2nd frame) on `MEDIUM`/`HIGH` to protect iGPU fill rate.

### 2.2 Driving Camera Stabilization
- **Horizon Lock / Subtle Suspension Sway:** Camera mounts to a damped seat pivot rather than rigidly bolting to raw chassis roll, filtering harsh curb bumps so first-person driving stays comfortable during high-speed chases.
- **Reverse Look:** Holding look-back (`C` / Right-Stick Click) smoothly pans/snaps the driver's head over the shoulder toward the rear window while reversing.

---

## 3. Vehicle Entry & Exit Transitions

1. Player aims at driver door -> `[E] Enter` prompt appears.
2. **Smooth Seat-Slide Transition (`0.55s`–`0.75s`):**
   - Door swings open (synchronized with SFX), camera glides along a short spline curve from outside standing eye-height into the driver seat while rotating toward the windshield, door shuts, and `Player` input map swaps to `Vehicle` input map.
   - *Safety Check:* If driver door is blocked by a wall or wrecked car, player smoothly enters/exits from the passenger side or snaps cleanly to safe nav-checked exit point.
3. **Exit Transition:** Stopping/slowing below `3 m/s` + `[E]` opens the door and glides eye pivot out onto validated ground (`Physics.CheckCapsule` clearance test). Emergency bail-out at high speed triggers brief tumble impulse + screen trauma shake.

---

## 4. Investigation: Temporary Cinematic Camera Sequences?

**Question Investigated:** *Should selected story/interaction moments temporarily use third-person cinematic camera angles while keeping primary gameplay strictly first-person?*

### Technical & Creative Evaluation

| Moment Type | Recommendation | Rationale |
|---|---|---|
| **Primary Exploration, Driving, Combat, Shopping, Stealing, Free-Roam Dialogue** | **Strictly First-Person (100% Locked)** | Preserves tactile presence, honors user mandate, and avoids jarring perspective whiplash during active gameplay. |
| **Major Story Cutscenes (Chapter Intros / Climax Confrontations)** | **Optional Brief Cinematic Framing (First-Person Preferred, Selective Shot-Reverse-Shot Only When Needed)** | Cinemachine priority blending can frame two-character dramatic dialogue shots (e.g., entering a boss's office or final standoff) if clearly letterboxed and seamlessly blended back into the player's eyes—**OR** kept 100% first-person (*Half-Life 2 / Cyberpunk 2077* style) where the player can still look around during conversations. |
| **Vehicle Entry/Exit & Shop Dressing Mirrors** | **First-Person Only** (except optional *Tailor Shop* mirror preview where player sees their outfit reflection in-world!) | Seeing your 1940s suit in an in-world tailor mirror gives wardrobe customization visual payoff **without** breaking the first-person rule! |

### Studio Recommendation (Awaiting User Preference)
- **Default Policy:** Keep **99% of the game (including dialogue, shops, driving, and transitions) strictly first-person**, using an **in-world Tailor Mirror** for outfit customization and reserving **Cinemachine cutscene cameras ONLY for brief optional chapter intro/outro story beats** (with a Settings toggle or pure first-person option if the user prefers 100% unbroken first-person).

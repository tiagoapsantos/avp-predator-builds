# Predator: The Next Hunt (AvP Boomer Shooter)

**Predator: The Next Hunt** is a first-person boomer shooter built on **GZDoom 4.14.2**, putting you in the boots of a Yautja (Predator) hunting Xenomorphs across Weyland-Yutani industrial facilities, orbital decks, and underground hives.

> **Latest Build:** [Download from Releases](https://github.com/tiagoapsantos/avp-predator-builds/releases/latest)
>
> Standalone portable Windows build — extract the `.zip` and run **`AvP_Predator.exe`**. No separate GZDoom installation or external WADs required.

---

## What is it all about?
This project blends the speed and sharp visual readability of classic boomer shooters with the heavy, tactical atmosphere of *Aliens vs. Predator* (1999–2010):
- **Spoiler-free exploration:** multi-level maps with interconnected loopback shortcuts, genuinely hidden secrets off the beaten path, and locked doors without hand-holding markers.
- **Fast, tactical combat:** every weapon and ability has a distinct role — manage energy across Cloaking, Thermal Vision, Plasma Caster, and Netgun, and recover health and energy through melee executions with the Wristblades.
- **100% custom content:** no stock placeholders — custom PBR textures, synthesized audio, menus, HUD, and Xenomorph enemies built specifically for the game.

---

## Current Content (v0.3.0-beta)
- **3 Campaign Levels + Test Arena:**
  - `IND01` — *Industrial Sector 01*: 9 interconnected zones, flooded cisterns, cryogenic wing, Derelict excavation, and the Royal Hive Cathedral (5 secrets).
  - `IND02` — *Orbital Research Deck 02*: Nostromo wing, Space Observation Bridge, Central Orbital Foundry Hub (multi-tiered evolving hub), and Reactor Core (5 secrets).
  - `IND03` — *Sub-Deck 03: Deep Operations*: 10 zones at expanded scale (~2.1× `IND02`), rounded *Aliens*-style tunnels, claustrophobic underground sewers, detention block, reactor, and the Royal Hive Cathedral (6 secrets).
  - `GYM01` — Quick combat test arena.
- **Xenomorph Enemies (full 5-way rotations across all states):** `Runner`, `Spitter` (acid projectiles), `Facehugger` (latches onto the biomask), `Praetorian`, `Alpha Praetorian`, and animated Eggs.
- **6 Predator Weapons:**
  1. **Wristblades** — fast melee; kills restore `+15` Energy and `+8 HP`.
  2. **Combi-Stick** — telescopic spear with quick strikes and alt-fire throw.
  3. **Smart Disc** — guided razor disc.
  4. **Flechette Shredder** — high-rate-of-fire kinetic forearm launcher (0 energy).
  5. **Plasma Caster** — soft lock-on bolt (`LMB`, 18 Energy) and splash Overcharge (`RMB`, 35 Energy).
  6. **Netgun** — immobilizes Xenomorphs (`3.5s` / Praetorian `1.75s`) and boosts melee damage by `+35%` (15 Energy).
- **5 Difficulty Levels:** *Easy* (default), *Normal*, *Hard*, *Very Hard*, and *Nightmare* (`FastMonsters`).

---

## Graphical Features
- **Full PBR Pipeline:** over 225 texture sets with Normal (`_N`), Metallic (`_M`), Roughness (`_R`), Ambient Occlusion (`_AO`), and Brightmap (`_BM`) maps.
- **Dynamic Lighting & Shadows:** real-time dynamic light shadowmaps (`gl_light_shadowmap`), bloom, SSAO, tactical flashlight with dynamic spot + soft bounce and dedicated battery, plus per-weapon ambient glow and firing flashes.
- **Realistic Water & Glass:** underground water with real-time warping (`ANIMDEFS`) and planar reflections (`floor_reflect`), plus reflective PBR glass (`L2GLASS`) on cryo pods and space bridges.
- **Native 16:9 & 21:9 Ultrawide Support:** edge-to-edge calibrated weapon sprites with no side borders or clipping.
- **High-Contrast Tactical Automap:** black background, white architecture, yellow doors/secrets, red locked doors and enemies, and blue items.

---

## Techniques Used
- **Engine & Scripting:** GZDoom 4.14.2 with **ZScript** powering movement (Double Jump, Directional Dash with i-frames), Thermal Vision, Cloaking, dedicated flashlight input handling (`InputProcess`), tactical HUD, interactive menu, and enemy AI.
- **Script-Generated UDMF Maps:** programmatic UDMF geometry builders (`maps/IND01..03.wad`) with edge validation, 3D floors, chamfered corridors (`Plane_Align 181`), sector lighting, and encounter scripting.
- **Real 3D PBR Props (`.obj` + `MODELDEF`):** 3D models with vertex normals and PBR `SurfaceSkin` definitions (hypersleep pods, generators, tactical consoles, valves, overhead hoists, wall terminals), combined with `+WALLSPRITE` cocooned victims on infested hive walls and 3D acid death decals.
- **Custom Audio:** 46 custom synthesized sound effects (`SNDINFO`) and dedicated soundtrack.

---

## Controls — Keyboard & Mouse
| Action | Key / Button |
| :--- | :--- |
| Move | `W` `A` `S` `D` |
| Look / Aim | Mouse |
| Primary Attack | `Left Mouse Button (LMB)` |
| Secondary Attack / Alt-Fire | `Right Mouse Button (RMB)` |
| Jump / Double Jump | `Space` |
| Interact / Doors / Panels | `E` (or `Use`) |
| **Directional Dash** (with i-frames) | `Shift` |
| **Cloaking** | `C` |
| **Thermal Vision** | `V` |
| **Tactical Flashlight** (dedicated battery) | `X` |
| **Shake Off Facehugger** | `F` (also works with Attack/Jump) |
| Select Weapon | `1`–`6` or Mouse Wheel |
| Automap | `Tab` |
| Menu / Pause | `Esc` |

---

## Controls — Controller (Xbox XInput & PS4 DualShock 4)
Native support enabled by default for **Xbox (XInput)** and **PS4 DualShock 4 (DirectInput / Steam / DS4Windows)**.

| Action | Xbox (XInput) | PS4 (DualShock 4) |
| :--- | :--- | :--- |
| Primary Attack | `RT` | `R2` |
| Secondary Attack / Alt-Fire | `LT` | `L2` |
| Jump / Double Jump | `A` | `Cross (×)` |
| Directional Dash | `B` or `L3` | `Circle (○)` or `L3` |
| Interact / Doors / Panels | `X` | `Square (□)` |
| Previous / Next Weapon | `LB` / `RB` (or `D-Pad ◄/►`, `Y`) | `L1` / `R1` (or `D-Pad ◄/►`, `△`) |
| Thermal Vision | `D-Pad ▲` | `D-Pad ▲` |
| Cloaking | `D-Pad ▼` | `D-Pad ▼` |
| Crouch | `R3` | `R3` |
| Automap | `Back / View` | `Share` |
| Menu / Pause | `Start / Menu` | `Options` |

> Any key or controller button can be rebound in `OPTIONS` → `Customize Controls` → **Predator Controls**.
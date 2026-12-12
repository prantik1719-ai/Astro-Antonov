# Astro-Antonov
Astro Antonov is a standalone HTML5 Canvas 2D space shooter. Pilot a Valkyrie fighter across 5 stages with multi-mode weapons, laser bomb interception, roguelite upgrades, and space hazards. Dismantle a 3-part Alien Mothership in Pro Mode, then chase high scores in Endless Mode—powered by procedural Web Audio synthwave.
# Astro Antonov

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Audio](https://img.shields.io/badge/Audio-Web_Audio_API-00E5FF?style=flat)
![Dependencies](https://img.shields.io/badge/Dependencies-None-2ECC71?style=flat)

**Astro Antonov** is a fast-paced, standalone 2D top-down space arena shooter built with HTML5 Canvas and Vanilla JavaScript. Pilot a Valkyrie-class fighter through 5 escalating stages of alien combat, customize your ship between waves, intercept enemy warheads mid-air, and dismantle a 3-part Alien Mothership before unlocking Endless Overdrive Mode.

---

## Features

* **Multi-Mode Arsenal:** Switch between Ballistic Rockets (`1`), a Piercing Laser (`2`) that slices alien warheads mid-air, Tactical Nuke Bombs (`3`) with mushroom-cloud blast zones, and an 8-kill **Maximum Area Nova Blast** (`R` / `4`).
* **Stage 5 Pro Mode:** Automatically upgrades your fighter for the final boss with higher HP, armored wing pods, auto-firing micro-missiles, **Homing Swarm Rockets (`5`)**, **Cruise Missiles (`6`)**, and a 3-use **5-Second Switch Shield (`F`)**.
* **4-Kill Streak Rewards:** Chaining 4 kills boosts HP and activates a hexagonal energy shield scaling from 5s (Stage 1) up to 15s (Stage 5).
* **Between-Wave Upgrade Hangar:** Pick from randomized roguelite upgrades after each stage (Twin Wingman Drones, EMP Phase Dash, Cluster Nukes, Overcharged Laser Capacitors, and more).
* **3-Part Destructible Mothership:** Target and destroy the Stage 5 boss's Left Turret, Right Turret, and Core Shield Generator individually to disable its attack patterns.
* **Interactive Space Hazards:** Use drifting asteroids for cover and loot drops, blink across the arena via linked Warp Portals, and dodge telegraphed Solar Flares.
* **Close-Call Graze & Pilot Comms:** Narrowly dodging enemy fire charges your Nova Blast and Dash faster, accompanied by live corner radio callouts.
* **Procedural Web Audio:** Real-time synthesized synthwave soundtrack and high-frequency arcade SFX with independent Music (`🎵`) and SFX (`🔊`) toggles.
* **Endless Overdrive & Leaderboard:** Unlocked after clearing Stage 5, with a persistent local Top-5 callsign leaderboard.

---

## Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Move** | `W` `A` `S` `D` or Arrow Keys | Left Virtual Joystick |
| **Aim & Fire** | Mouse + Left-Click / `Space` | Right Virtual Joystick |
| **Phase Dash** | `Shift` or Right-Click | On-screen Dash Button |
| **Switch Weapons** | `1`–`6`, `Q` / `E`, or Scroll Wheel | Bottom HUD Weapon Bar |
| **Nova Blast (8 Kills)** | `R` or `4` | On-screen Nova Button |
| **Switch Shield (Stage 5)** | `F` | On-screen Shield Button |

---

## How to Run

No installation or build tools required.

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/astro-antonov.git

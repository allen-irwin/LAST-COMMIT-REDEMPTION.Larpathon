# LAST COMMIT: REDEMPTION

> **Five semesters wasted. One semester to rewrite everything.**

A GTA-inspired, open-world **3D browser game** built from scratch in Three.js for **Larpathon**. Play as Aarav, a 20-year-old Bengaluru engineering student entering Semester 6 with ₹450 in his bank account, a 4-month-old GitHub commit, and approaching placements.

**Live Demo:** [https://allen-irwin.github.io/Larpathon-devpost-game/](https://allen-irwin.github.io/Larpathon-devpost-game/)  
**Repository:** [https://github.com/allen-irwin/Larpathon-devpost-game](https://github.com/allen-irwin/Larpathon-devpost-game)
**Video Demo:** [https://youtu.be/CxRmcKkaqV0]

---

## Features

- **Zero-Asset 3D Bengaluru World (Three.js / WebGL)**  
  Explorable multi-floor city grid built procedurally with no external 3D model downloads—featuring Aarav's PG building, CSE Department & HOD's Cabin, Library, Canteen, Project Lab, **Iron & Code Gym**, **Prana Yoga Studio**, ambient traffic, and roaming NPCs.
- **GTA-Style HUD & Cinematic Cameras**  
  Includes a custom HTML5 Canvas circular radar minimap, GPS objective tracker, patrolling **Prof. R.K. Sharma** with a live red vision cone / HOD Heat system, and dynamic camera angles during story interactions.
- **Persistent 6-Stat Engine & Consequences**  
  Every choice and mini-game updates **CGPA**, **Placement**, **Sanity**, **Wallet (₹)**, **Energy**, and **Project XP** immediately. Past choices set consequence flags that affect later scenes.
- **Real-Time Mini-Games**
  - **Zepto Scooter Delivery:** Race the clock on a 3D scooter to earn cash.
  - **Technical Mini-Games:** Debug broken code, fix a crashed server room by routing cables, and play *Commit Rush*.
  - **UNHINGED Parody App:** Survive the mid-sem dating app spiral.
- **AI Interviewer (Placement Week)**  
  A state-aware AI interviewer at the end of the game that reads Aarav's in-game resume, stats, and choices to evaluate your responses and determine your final outcome.
- **6 Visualized 3D Endings & Auto-Save**  
  Unlock distinct animated 3D ending dioramas (including *The Balanced Engineer*, *The Burned-Out Achiever*, and *The People-Pleaser's Regret*), persisted in `localStorage`.
- **Procedural Web Audio API**  
  Built-in synthesized sound effects with mute toggle—zero external audio files.

---

## Controls

| Action | Control |
|---|---|
| Move | `WASD` / `Arrow Keys` (or click/tap on the ground) |
| Interact / Continue | Click on NPC/objective or press action button |
| Audio Mute | Mute toggle in the HUD |

---

## Running Locally

No build step or dependencies required.

1. Clone the repository:
   ```bash
   git clone [https://github.com/allen-irwin/Larpathon-devpost-game.git](https://github.com/allen-irwin/Larpathon-devpost-game.git)
   cd Larpathon-devpost-game

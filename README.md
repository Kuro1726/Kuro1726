<h1 align="center">Phạm Anh Tú</h1>

<p align="center">
  <b>Fresher Unity Game Developer</b> · Hanoi, Vietnam<br/>
  Shipped a LiveOps feature in a mobile game with 100K+ downloads · 2nd Place, Global Game Jam Vietnam 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to-Full--time_Roles-2ea44f?style=flat-square&logo=unity" alt="Open to full-time roles" />
  <a href="mailto:anhtupham17.work@gmail.com"><img src="https://img.shields.io/badge/Email-30363d?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/tu-pham-anh-577489335"><img src="https://img.shields.io/badge/LinkedIn-30363d?style=flat-square" alt="LinkedIn" /></a>
  <a href="https://kuro1726.itch.io"><img src="https://img.shields.io/badge/Itch.io-30363d?style=flat-square&logo=itch.io&logoColor=white" alt="Itch.io" /></a>
</p>

I build mobile game features in **Unity and C#**: gameplay systems, LiveOps events, and the UI and save data behind them.

Software Engineering student at **FPT University Hanoi**, graduating December 2027. Available full-time now.

## Shipped Game

### MagiLotl: Idle Wizard Tycoon

**Unity Developer Intern at Bald Eagle** · July–October 2026 · 100K+ downloads · [Google Play](https://play.google.com/store/apps/details?id=com.unimob.idle.axolotl) · [App Store](https://apps.apple.com/us/app/magilotl-idle-wizard-tycoon/id6781992767)

- Developed the core **Card Collection LiveOps event**, shipped in v1.4.8 with the Halloween season.
- Implemented weighted draws, rarity guarantees, duplicate compensation, Wild Card redemption, and completion rewards.
- Built event-driven **UGUI** screens, and saved progress and season resets locally and in **Firestore**.
- Delivered seasonal art with **Addressables** and scheduled events with **Firebase Remote Config**.
- Fixed bugs across 10+ existing features, including an in-app purchase reward left unclaimed.

**[Watch the feature demo (2:03)](Images/MagiLotl-CardCollection.mp4)**

<p align="center">
  <a href="Images/MagiLotl-CardCollection.mp4"><img src="Images/MagiLotl-CardCollection.gif" alt="Card Collection event: collection overview and card set progress" width="240" /></a>
</p>

## Projects

### Sand Tilt

3D sand puzzle for Android · Personal project · December 2026 – January 2027<br/>
**[Watch the trailer](https://github.com/Kuro1726/sand-tilt/releases/download/v1.0/sand-tilt-trailer.mp4)** · [Download APK](https://github.com/Kuro1726/sand-tilt/releases/download/v1.0/SandTilt-1.0.apk) · [Code](https://github.com/Kuro1726/sand-tilt)

- Send buckets onto a conveyor to collect matching sand from a collapsing picture, which comes back to life on a win.
- **4,800 sand grains** simulated in plain **C#**, kept separate from Unity so bots can play the same rules and measure difficulty.
- Layered **game feel**: squash and stretch, hit-stop, camera kicks, slow motion, sound, and haptics.
- I set the design goals, playtested, and directed changes; Claude Code wrote most of the code.

<p align="center">
  <a href="https://github.com/Kuro1726/sand-tilt"><img src="https://raw.githubusercontent.com/Kuro1726/sand-tilt/main/Docs/unity/trailer.gif" alt="Sand Tilt gameplay: buckets collecting sand from a picture" width="480" /></a>
</p>

### Pixel Flow Clone

2D puzzle game · Personal project · June–July 2026<br/>
**[Play](https://kuro1726.itch.io/pixel-flow-clone)** · [Code](https://github.com/Kuro1726/PixelFlowClone)

- Waypoint conveyor movement, perpendicular **Physics2D** raycasts, and **ScriptableObject** levels.
- Custom Unity inspector for painting levels on a visual color grid.
- Prewarmed, level-aware **object pools** for collectors and blocks.
- Scene managers wired through one context object, so parts can be tested on their own.
- **EditMode and PlayMode tests**, including a 100-cycle pool stress test.
- Built with AI assistance (Cursor, Claude Code).

<p align="center">
  <a href="https://kuro1726.itch.io/pixel-flow-clone"><img src="Images/PixelFlowClone.gif" alt="Pixel Flow Clone gameplay" width="240" /></a>
</p>

### Finask

2D puzzle platformer · **2nd Place, Digital Games, Global Game Jam Vietnam 2026** · Team of 7, 36 hours<br/>
**[Play](https://s.jsclub.dev/gamejam2026)** · [Code](https://github.com/hvu2005/GameJam2026)

- Contributed to Double Jump, Teleportation, and Gravity Inversion in **C#**, then tuned them through playtesting.
- Built levels with **Tilemap** and reusable prefabs for hazards and checkpoints.

<p align="center">
  <a href="https://s.jsclub.dev/gamejam2026"><img src="https://img.itch.zone/aW1hZ2UvNDI2NjIxNy8yNTQ0Mjc2Ny5wbmc=/794x1000/YAJ5pJ.png" alt="Finask gameplay: a platforming section with spikes and a saw" width="480" /></a>
</p>

### More

- **CodeFest 2025 SDK** · Java bot SDK using Socket.IO and MessagePack, in a 20-developer team. [Code](https://github.com/fu-js/j-surviv-SDK) · [Video](https://www.youtube.com/watch?v=Fr8sUA8iIgM) · [Dân trí](https://dantri.com.vn/giao-duc/gan-200-sinh-vien-tranh-tai-lap-trinh-tai-cuoc-thi-codefest-2025-20250717222227832.htm) · [VTV](https://vtv.vn/gan-200-sinh-vien-tranh-tai-lap-trinh-tai-cuoc-thi-codefest-2025-100250719141918163.htm)
- **Wolf Hour** · Browser Werewolf party game for 3–15 players. I set the rules, playtested, and directed; Claude Code wrote most of the code. [Play](https://wolf-hour.anhtupham17-work.workers.dev) · [Code](https://github.com/Kuro1726/wolf-hour)

## Tech

<p>
  <img src="Images/tech-stack.svg" alt="Unity, C#, Java, Firebase, Git, GitLab, Rider, Figma" />
</p>

**Unity:** UGUI, ScriptableObjects, Addressables, Physics2D, Tilemap, New Input System, DOTween, UniTask, Unity Test Framework<br/>
**Patterns:** Object Pooling, FSM, Observer/PubSub<br/>
**AI tools:** Claude Code, Cursor, Codex, Antigravity

## Achievements

- **2nd Place**, Global Game Jam Vietnam 2026 (Digital Games)
- **100% tuition scholarship**, FPT University · GPA 3.5/4.0
- **Excellent Student**, Summer 2025
- **President, JS Club Gen 13** · led a team running technical workshops and mentored junior members
- IELTS 6.5 · Basic Japanese

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="Images/contribution-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="Images/contribution-snake.svg" />
  <img src="Images/contribution-snake.svg" alt="Animated snake moving through my GitHub contributions" width="100%" />
</picture>

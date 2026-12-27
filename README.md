# Cyber Strike: Zero Hour — Browser Practice Edition

A browser-hosted, offline practice build of **Cyber Strike: Zero Hour**, derived from the open-source [OpenStrike](https://github.com/pocket-nexus/openstrike) project.

## Play

**[Launch Cyber Strike: Zero Hour](https://wwwv1111abhar-ux.github.io/Cyber-Strike-Zero-Hour-Play/)**

This release runs the existing bot practice mode. Online rooms/multiplayer are not enabled in the browser edition; the private development repository retains its separate native networking code.

## Controls

### Touchscreens (landscape recommended)
- Left virtual stick — move
- Swipe on the open play area — look / aim
- FIRE — shoot; AIM — aim down sights
- JUMP, RUN, CROUCH — movement actions
- RELOAD — reload
- 1 / 2 / 3 — choose rifle, DMR, or shotgun

### Keyboard and mouse
- **W / A / S / D** — move
- **Mouse** — look and aim; click to capture the pointer
- **Left mouse** — fire; **right mouse** — aim down sights
- **Shift** — sprint; **C** or **Ctrl** — crouch; **Space** — jump
- **R** — reload; **1 / 2 / 3** — switch weapons; **wheel** — cycle weapons
- **Tab** — scoreboard

## Device requirements
The 3D renderer requires **WebGPU**. Use an up-to-date Chrome or Edge browser on a device with WebGPU enabled. If WebGPU is unavailable, the page displays a compatibility message. Mobile GPU/browser support varies; touch controls are included, but performance and compatibility still depend on the device.

## Edition limits
- Offline bot practice only; no online rooms or multiplayer in this browser build.
- This is a browser practice build, not an Android APK.
- The private source repository is separate; this public repository contains compiled output and documentation only.

## Attribution and license
This release is derived from [OpenStrike](https://github.com/pocket-nexus/openstrike), copyright © 2026 pocket-stack contributors, and is distributed under the MIT License. See [LICENSE](./LICENSE) and [assets/CREDITS.md](./assets/CREDITS.md).

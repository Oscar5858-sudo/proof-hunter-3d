<p align="center">
  <img src="og-image.png" alt="PROOF HUNTER 3D - made for poidh" width="720">
</p>

<h1 align="center">PROOF HUNTER 3D</h1>

<p align="center">
  <img src="logo.png" alt="poidh" width="96"><br>
  <b>A 3D mobile photo-bounty game made for <a href="https://poidh.xyz">poidh</a></b><br>
  <i>pics or it didn't happen</i>
</p>

<p align="center">
  <a href="https://oscar5858-sudo.github.io/proof-hunter-3d/"><b>▶ Play now</b></a> ·
  <a href="https://poidh.xyz/base/bounty/1584">Bounty page</a> ·
  <a href="https://poidh.xyz">poidh.xyz</a>
</p>

---

## What is it?

Proof Hunter 3D is a cinematic 3D city game that runs in your phone's browser. You walk through a neon city, track down glowing bounty targets, snap the proof with your camera, and win the community vote, just like a real poidh bounty.

It was built for the bounty **"Make the best poidh mobile game"**.

> **Demo only.** All ETH in the game is fake. No wallet, no real funds.

## How to play

1. The **blinking red dot** on the mini-map (bottom centre) is your nearest target. The pink arrow also points to it.
2. Walk there. Targets are glowing 3D creatures with a tall light beam and a BOUNTY sign.
3. Get within ~45 m and frame the target inside the brackets until they turn **green**.
4. Tap the **shutter** to submit your claim.
5. Contributors vote (stake-weighted). More than 50% yes means you get paid, minus the 2.5% protocol fee. Better framing and distance give better odds.
6. After each claim you become a **judge**: score another player's proof from 1 to 10 and spot the fakes.
7. **Watch the traffic!** If a car hits you, you are thrown to the curb, set on fire for a moment, and lose a little ETH (Ξ 0.0005). After you recover you get a short invincibility shield.

Catch all 5 targets to finish the run and see your gallery, total earnings and judge rank.

## Controls

| | Mobile | Desktop |
|---|---|---|
| Move | Touch joystick (bottom left) | `W` `A` `S` `D` / arrow keys |
| Look around | Drag on the screen | Drag with mouse, `Q` / `E` to rotate |
| Take the photo | Shutter button (bottom right) | `Space` |
| Switch camera | `VIEW` button (chase / top) | `VIEW` button |

Top view is for scouting only. Switch back to chase view to take a photo.

## Bounties

| Target | Reward |
|---|---|
| Neon Penguin | Ξ 0.0025 |
| Holo Taxi | Ξ 0.0040 |
| Cyber Cat | Ξ 0.0060 |
| Glitch Cube | Ξ 0.0080 |
| Pizza Drone | Ξ 0.0120 |

## Features

- Full 3D city with buildings, street lights and moving traffic
- 5 animated bounty targets with beams, rings and rewards
- Camera framing system: distance and centring change your vote odds
- Mini-map with nearest-target radar and direction arrow
- Weather cycle: clear, storm (rain and lightning), snow (slower movement), wind (pushes you sideways)
- Car collisions: you get hit, burn, lose a little ETH, then respawn
- Judge mode, with a score based on how close you are to the panel
- Sound effects and vibration feedback on mobile
- Built to run on phones, with touch controls and performance-friendly rendering

## Run it locally

It is a single static file, so there is no build step.

```bash
git clone https://github.com/oscar5858-sudo/proof-hunter-3d.git
cd proof-hunter-3d
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome. You need an internet connection because [three.js](https://threejs.org) is loaded from a CDN.

> Do not open `index.html` directly with `file://`, because the browser may block some features. Use a local server or the GitHub Pages link.

## Project files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript) |
| `LICENSE` | MIT license |
| `logo.png` | poidh logo used in the game and on the player's backpack |
| `og-image.png` | Preview image for social sharing |

## Tech

- JavaScript and [three.js](https://threejs.org) r160
- Procedural city, creatures and cars, no external 3D models
- Works on mobile and desktop browsers

## License

MIT License. See [LICENSE](LICENSE). The only third-party code is [three.js](https://threejs.org) (MIT), loaded from a CDN.

## Disclaimer

Unofficial community project. The poidh name and branding belong to their owners.

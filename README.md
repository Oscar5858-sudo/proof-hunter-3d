# PROOF HUNTER 3D

A 3D neon-city photo-bounty mobile game made for the poidh bounty **"Make the best poidh mobile game"**.

- Judge mode: after each claim, vote on another player's claim and spot the fakes.
- Bounty: https://poidh.xyz/base/bounty/1584
- Play: https://oscar5858-sudo.github.io/proof-hunter-3d/
- Repo: https://github.com/Oscar5858-sudo/proof-hunter-3d

Follow the blinking red dot on the mini-map, frame the glowing target, snap the proof, and win the (simulated) contributor vote. In poidh, contributors fund a bounty and vote on a proposed claim: voting power is the share of funds contributed, the voting window is 48 hours, and a claim passes unless more than 50% of participating voters say no; the claimant is paid minus a 2.5% protocol fee. The game simulates this loop. Demo ETH only, no wallet, no real funds.

**Controls:** left joystick to move, drag to look, red shutter button to take the photo (desktop: WASD, mouse drag, Space).

**Run locally:** `python3 -m http.server 8000`, then open http://localhost:8000 (Three.js loads from the jsDelivr CDN).

**Files:** `index.html`, `og-image.png`, `logo.png`, `LICENSE`.

Learn more: https://words.poidh.xyz/the-coordination-protocol and https://words.poidh.xyz/poidh-open-bounties-guide

Unofficial community project. The poidh name and logo belong to their owners.

License: MIT, see `LICENSE`. Copyright (c) 2026 Jack

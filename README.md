# Neon Drift: Starfall Protocol

A self-contained, no-build browser arcade game. Open `index.html` in a modern browser; no installation or dependencies are needed.

## Controls

- **A / D** or **left / right arrows:** turn the tank
- **W / S** or **up / down arrows:** drive forward / reverse
- **Space:** fire; the turret follows the tank's heading
- **Q:** boost; **E / NOVA button:** detonate a screen-clearing bomb
- **P / Escape:** pause or resume

Gameplay is keyboard-controlled; the mouse is not used for aiming or firing. Menus and the NOVA button remain accessible as regular browser controls.

## The run

Clear five waves in each of ten sectors. Sectors 5 and 10 end in a boss fight. Scouts rush, hunters strafe and fire, tanks absorb hits, and spawners deploy minions. Their speed, durability, and pressure increase as you advance. Choose Easy, Normal, or Hard before launching.

Weapons picked up during a run include laser, homing missiles, and explosive rounds. Collect the same weapon again to level it up; each weapon has a timer and limited ammo. Pickups also include repairs, rapid fire, spread shots, a five-second shield, slow motion, ammo, and Nova bombs. Rarer loot flashes and announces itself. Avoid radiation zones and use destructible asteroids for cover. Your shots can also destroy enemy projectiles.

Chain kills to build a score multiplier up to 10x. Earn persistent Stardust from kills and cleared sectors, then open the **Workshop** between runs to buy hull plating, a stronger starting pulse cannon, or extra starting bombs. Personal bests, top runs, achievements, and Stardust are saved in the browser.

The battlefield uses a steerable armored tank with animated tracks and a rotating turret, missile-style projectiles, smoke trails, layered blast effects, debris, impact marks, tactical terrain, and a minimap. The game is a single `index.html` with no libraries or build step; it only loads an optional web font from Google Fonts and falls back to system fonts if offline.

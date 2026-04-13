# CURVEBALL: CIRCUIT

A 3D curveball game built with Three.js in a single HTML file. Inspired by the classic Curve Ball, expanded with a career mode, storyline, unique opponent abilities, and match modifiers.

## Play

Open `curveball-circuit.html` in a browser. No build step or server required.

## Controls

- **Mouse** / **Touch**: Move paddle
- **Click** / **Tap**: Serve the ball
- **Serve Spin**: Move the mouse quickly while clicking to serve to apply curve on launch
- **Curve**: Move the paddle while hitting the ball to apply spin

## Game Modes

### The Circuit (Career)

You are SIGNAL, a rogue packet trapped inside a dying network. Fight through 3 arenas to reach the core and break free.

**Neon Arcade** - The Outer Firewall
- STATIC - Training drone
- ECHO - Mirrors your curve direction
- VIPER (Boss) - Extreme curve shots / Velocity Surge modifier

**Void Sector** - The Deep Process Layer
- GLITCH - Teleporting paddle / Multi Ball modifier
- TANK - Oversized paddle
- PHANTOM (Boss) - Invisible paddle / Closing Walls modifier

**Inferno Grid** - The Core
- BLAZE - Ball accelerates on return / Obstacle Field modifier
- SPLIT - Splits ball into two on return
- NEXUS (Final Boss) - All abilities combined / Chaos Mode

Career progress is saved to localStorage automatically.

### Quick Play

Pick any of the 8 opponents (DRONE through APEX) from the roster. Each win advances to the next level. Opponents gain speed, curve skill, and abilities at higher levels.

## Match Modifiers

- **Velocity Surge** - Ball gets faster each rally
- **Multi Ball** - Extra balls spawn mid-rally
- **Closing Walls** - Tunnel shrinks over time
- **Obstacle Field** - Blockers appear in the tunnel
- **Chaos Mode** - All modifiers active

## Tech

- Single HTML file, no dependencies beyond Three.js (loaded from CDN)
- Three.js r128 for 3D rendering
- Web Audio API for synthesized sound effects
- Music tracks loaded from `assets/` folder (not included in repo)
- Responsive design with touch support for mobile
- CSS scanline overlay for retro aesthetic
- localStorage for career progress persistence

## Tests

Open `curveball-circuit.test.html` in a browser. Runs 58 unit tests covering input mapping, paddle physics, ball physics, wall bouncing, paddle hit detection, obstacle reflection, curve bonus calculation, quick play progression, and localStorage save/load.

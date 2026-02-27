# Void Survivor

A wave-based survival shooter that fits in a single HTML file.

No build step. No dependencies. No external assets. Not even audio files. Everything, the graphics, the physics, the sound effects, is generated at runtime. Open the HTML file and you're playing.

## Gameplay

Fight through escalating waves of enemies in a dark, neon void. Manage your HP, rack up a score, and try to survive as long as possible.

### Enemy Types (Shape = Identity)
- **Drones** (triangles) - Face and rush toward you
- **Shooters** (diamonds) - Keep distance and fire back
- **Tanks** (hexagons) - Slow, heavy, absorb punishment
- **Swarms** (small circles) - Weak individually, overwhelming in groups

Each enemy shows an HP bar when damaged so you can prioritize targets.

## Technical Details

The most interesting part of this project is what's NOT in the repo: no image files, no audio files, no external libraries.

**Graphics**: All rendering is Canvas 2D with glow effects, bullet trails, a star field background, and a subtle cyan grid overlay. Enemy shapes encode their type (triangles = fast, hexagons = tough).

**Audio**: Every sound effect is synthesized in real-time using the Web Audio API. Explosions use random noise buffers with square-root decay envelopes. Shoot sounds are frequency sweeps from 800Hz to 200Hz. Wave-start fanfares use layered oscillators. All generated on the fly from mathematical waveforms.

**UI**: HUD displays score, wave number, and HP bar. Game over screen shows final stats.

## Tech

HTML5 Canvas, vanilla JavaScript, Web Audio API. Zero external dependencies. ~1 file, ~0 imports.

# Void Survivor

There are no image files in this repo. No audio files either. No libraries, no frameworks, no dependencies. Open the HTML file and a survival shooter boots up with a glowing cyan title screen, layered sound effects, and four distinct enemy types. All of it generated from math at runtime.

Triangles are drones -- they face you and rush. Diamonds are shooters that keep their distance and fire back. Hexagons are tanks, slow and heavily armored. Small circles are swarms, weak alone but suffocating in groups. The shapes aren't a style choice; they're the only visual language you need to read the battlefield instantly.

The audio is probably the most interesting part. Explosions are random noise buffers with square-root decay envelopes so they crunch instead of pop. The shoot sound is a square wave sweeping from 800Hz to 200Hz in 60 milliseconds. Wave-start fanfares stack three oscillators with staggered timing. Every sound is a few lines of Web Audio API code doing what would normally take a WAV file.

Canvas 2D handles the rendering: glow effects on bullets, trails behind projectiles, a scrolling star field, and a faint cyan grid that makes the void feel like it has depth. Each damaged enemy shows an HP bar so you can prioritize targets.

WASD to move. Mouse to aim and shoot. Shift to dash. Survive.

One file. Zero imports.

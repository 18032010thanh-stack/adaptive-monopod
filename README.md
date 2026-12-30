# Aura Reel

Source files and the included example assets from the uploaded aura-reel bundle.

The example film in `engine/film_guard.js` is a short 10.6 second block-character VFX reel. The engine's documented setup and render commands are in `references/build.md` and `engine/SKILL.md` (top-level `SKILL.md`).

## Render the example

```sh
cd engine
node setup.mjs
SHELL_EXE=/usr/bin/chromium S=.4 Q=.8 M=./film_guard.js node render.mjs still out/preview 1.2 6.9
```

For the full video, see the commands in the skill file. Generated meshes and dependencies are excluded; `node bake.mjs` creates the meshes during setup.

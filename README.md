# Island Boy — Three.js

Fresh rebuild of Island Boy in Three.js (the Godot version in `../godot-survival/` is untouched).
Hosted on GitHub Pages from `J6x3000/Island-boy`; parent agent pushes updates.

## Run
Serve this folder over HTTP and open `index.html`. Three.js r160 is vendored locally
(`three.module.min.js`) — fully self-contained, no CDN, no build step.

## Current build (professional redesign)
- **Third person is the primary/default view**; optional first person via View button / V,
  with axe/torch viewmodel, swing animation and crosshair
- Mature, own-identity presentation: deep lagoon-slate + sand-amber glass HUD, Island Boy
  wordmark, left status rail (DAY, clock, phase, air temperature), 8-slot hotbar,
  Build / Torch / Craft / View / pause pills, round SWING / USE / JUMP buttons
- Atmosphere: soft distance fog/haze, desaturated natural palette, muted terrain/vegetation,
  ACES tone mapping, vignette, soft shadows, shader water/sky, stars at night
- Character detail pass: muscle definition, fingers/toes, hair strands, stubble, procedural
  skin/cloth/hair textures, counter-rotation walk animation
- Survival: health, hunger, **thirst** (drink at the water's edge with USE), **warmth**
  (body temperature; cold nights, torch/campfire warm you), day counter + clock
- Craft stone axe, **torch** (carried light + warmth, visible in both views), campfire;
  Build menu places campfires (structures next)
- Gather wood/stone/fiber/berries, 10-minute day/night (65% day), autosave to localStorage
  (inventory, axe, torch, thirst, day, view, position, time, campfires)
- Controls: touch joystick (full push = sprint), drag look, WASD/Shift/Space, E swing, F use,
  C craft, B build, T torch, V view, P pause, 1–8 hotbar
- Performance: instanced vegetation (~2,100 grass tufts), ~112 draw calls, ~150k triangles,
  FPS auto-quality pixel-ratio/shadow stepping for Pixel smoothness

## Roadmap (rebuild of Godot systems, in order)
1. Building: foundations/walls/doors/unified roof, ghost placement + nudge arrows, demolish
2. Clothing + armor tiers (fiber/leather/metal), customization screen
3. Animals (crab/chicken/pig/cow), hunting, meat/leather/fat
4. Fishing + freshwater (river/lakes), waterskin
5. Mushrooms + psychedelic trip
6. Metal chain: ore nodes, pickaxe, furnace, bars, anvil, workbench, metal tools/armor
7. Death/respawn choice (bed/bag/beach) + corpse loot, food picker
8. Night stalkers
9. Graphics pass 2: higher-detail models, bloom if performance allows

## Honest graphics note
Realistic-leaning procedural presentation, not photorealism: PBR-style procedural textures,
shader water/sky, soft shadows, tone mapping, fog. Models are built in code; realism can
climb further with authored GLTF models later.

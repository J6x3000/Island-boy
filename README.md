# Island Boy — Three.js

Fresh rebuild of Island Boy in Three.js (the Godot version in `../godot-survival/` is untouched).

## Run
Serve this folder over HTTP and open `index.html`, or upload `island-boy-threejs-v1.zip` to itch.io as an HTML game (tick "This file will be played in the browser", mobile friendly, landscape, fullscreen button). Three.js r160 is vendored locally (`three.module.min.js`), so the zip is fully self-contained — no CDN, no build step.

## V1 contents
- Sculpted island heightfield with splat-style vertex colors (sand/grass/rock) + procedural detail texture and bump
- Animated water shader: waves, fresnel sky reflection, sun specular, shoreline foam
- Gradient sky with sun disc/glow, stars at night, drifting clouds, fog/haze, ACES tone mapping, soft shadows
- Procedural PBR-style canvas textures (bark, palm rings, rock, leaves, frond alpha, grass blades) with bump variation
- Instanced vegetation: palms, leafy trees, rocks, fiber plants, berry bushes, 1100 grass tufts, flowers (~51 draw calls, ~154k triangles)
- Third-person character, natural proportions, loincloth start, procedural walk/run/gather animation, stone axe in hand
- Touch joystick (full push = sprint), drag look, auto follow camera; WASD/Shift/Space/E/F/C/H on keyboard
- Gather wood/stone/fiber/berries, hunger + health, eat berries, craft stone axe + campfire
- 10-minute day/night cycle, day longer than night (65/35), campfire light + embers at night
- Autosave to localStorage (inventory, axe, position, time, campfires)
- FPS auto-quality: pixel ratio steps down (2 → 1.5 → 1.25 → 1) and shadow map shrinks if frame rate is low

## Roadmap (rebuild of Godot systems, in order)
1. Building: foundations/walls/doors/unified roof, ghost placement + nudge arrows, demolish
2. Clothing + armor tiers (fiber/leather/metal), customization screen
3. Animals (crab/chicken/pig/cow), hunting, meat/leather/fat
4. Fishing + thirst + freshwater (river/lakes), waterskin
5. Mushrooms + psychedelic trip
6. Metal chain: ore nodes, pickaxe, furnace, bars, anvil, workbench, metal tools/armor
7. Death/respawn choice (bed/bag/beach) + corpse loot, food picker
8. Night stalkers
9. Graphics pass 2: higher-detail character, better canopy/frond models, bloom if performance allows

## Honest graphics note
"Ultra realistic" here means the most realistic-leaning presentation a procedural, asset-free browser game can do on a phone: PBR-style procedural textures, shader water/sky, soft shadows, tone mapping. It is not photorealism — there are no photogrammetry or scanned assets; models are built in code. Realism can climb further with authored GLTF models later.

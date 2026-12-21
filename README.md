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

## Update: axe grip, palm droop, sounds, mushrooms
- Axe grip fixed: blade extends forward, handle in line with the forearm,
  carried straight at his side (third person) and edge-forward in the
  first-person viewmodel; torch grip straightened too
- Palm fronds arc out and droop DOWN (bend sign fixed), fuller two-tier
  crown (13 fronds/palm), 4 coconuts per palm
- Procedural WebAudio sounds, no files: chop, tree fall, mine, gather
  rustle, eat, drink, craft, campfire place + crackle loop near fire,
  footsteps (sand/grass), jump/land, swing whoosh, UI click, day birds,
  night crickets, shore waves near water. Starts on Play tap; Sound pill /
  pause toggle / M key mutes; preference autosaves
- Mushrooms are back: 18 red patches (tall cream stems, red caps, white
  spots), SWING gathers +3 (100 s respawn), Shroom hotbar slot 7 eats
  (+30 hunger, +5 thirst/health), 25% psychedelic trip for ~50 s
  (hue-cycling saturated world, sparkles, camera sway — visual only for
  now, animals are not in this build yet). Count autosaves; ground
  pickups win the prompt over a trunk behind them

## Update: realistic Gemini-designed sounds + collision

- Maa asked Gemini to make the sounds realistic. Gemini's Lyria audio
  generation returned 429 (zero free-tier quota on the project, limit 0),
  so Gemini's text model designed detailed procedural synthesis specs
  instead — saved in `docs/gemini-sound-specs.md` — and the sounds are
  synthesized locally with WebAudio following them: layered impact
  transient + body resonance + material noise per sound (axe thunk/crack/
  trunk resonance, stone clink/grit/debris, leaf rustle, wet chews, drink
  glugs, sand/grass footsteps, fire crackle pops, three bird species,
  pulsed crickets, wave swell), randomized every trigger, stereo-panned
  and distance-attenuated for world sounds, compressor-glued.
- Collision: the player can no longer walk through palm/leafy trunks,
  rocks, berry bushes, fiber plants or campfires. Circle collision with
  push-out resolution slides the player along obstacles; movement is
  substepped so sprinting cannot tunnel; depleted nodes stop colliding
  until they respawn; the third-person camera boom shortens when a trunk
  or rock is between player and camera.

## Update: Maa's Gemini axe sound

- The axe chop is now a real sampled sound Maa generated himself in the
  Gemini app (Lyria): three clean single hits were cut from his ~60 s
  file, trimmed, normalized and embedded in `index.html` as base64 mono
  64 kbps MP3s (~4 KB each, single-file/GitHub-push friendly). Chopping
  picks a random hit (never the same twice in a row) with slight pitch
  variation, keeping stereo pan, distance attenuation and the Sound
  toggle. The procedural Gemini-spec chop remains as fallback until the
  samples decode or if decoding fails.
- Same for the stone/pickaxe hit: Maa generated it in the Gemini app,
  three clean hits were cut from his ~62 s file and embedded the same
  way; mining plays a random hit with pitch variation, procedural mine
  sound remains the fallback.
- Tree falling likewise: Maa generated it in the Gemini app, the best
  creak+crash segment was cut from his ~62 s file and embedded base64
  (mono 56 kbps MP3); plays on tree depletion with pan/distance,
  procedural tree-fall remains the fallback.
- Campfire crackle likewise: Maa generated it in the Gemini app; the
  first ~12 s of his ~63 s file are clean crackle before music slams in
  at 12.0 s, so 0.75-11.75 s was cut, compressed and crossfade-looped
  to 9.5 s, embedded base64 mono Opus (~47 KB). It loops near a campfire
  with distance gain; the procedural fire bed + crackle pops remain the
  fallback until it decodes or if decoding fails. Sound toggle mutes it.
- Daytime birds likewise: Maa generated tropical birdsong in the Gemini
  app; his ~59 s file has sustained low musical tones under the chirps,
  so 5.5-19.5 s was high-passed at 1.5 kHz to isolate the birds,
  compressed and crossfade-looped to 12 s, embedded base64 stereo Opus
  (~88 KB). It loops in daytime with gain following sun elevation
  (fading at dawn/dusk, silent at night); procedural bird calls remain
  the fallback. Sound toggle mutes it.
- Night crickets likewise: Maa generated them in the Gemini app
  (pulsed high bands over low swells); 23-37 s of his ~66 s file was
  high-passed at 3 kHz, compressed and crossfade-looped to 12 s,
  embedded base64 stereo Opus (~69 KB). It loops at night with gain
  following sun elevation; procedural crickets remain the fallback.
- Ocean waves likewise: Maa generated them in the Gemini app; 27-45 s
  of his ~57 s file was high-passed at 110 Hz, compressed and
  crossfade-looped to 15 s, embedded base64 stereo Opus (~87 KB). It
  loops with shoreline gain (louder near the water); procedural shore
  waves remain the fallback. Sound toggle mutes all ambience loops.
- Sand footsteps likewise: Maa generated them in the Gemini app; four
  clean isolated crunches (11.0 s, 19.8 s, 46.15 s, 54.9 s) were cut
  from his ~61 s file, trimmed to 0.32 s, normalized and embedded
  base64 mono 64 kbps MP3 (~3 KB each). Walking on sand plays a random
  crunch (never the same twice in a row) with pitch/volume variation;
  grass steps stay procedural, and the procedural sand step remains
  the fallback until samples decode. Sound toggle mutes them.
- Grass footsteps likewise: Maa generated them in the Gemini app; four
  clean isolated rustles (5.10 s, 11.07 s, 14.05 s, 17.03 s) were cut
  from his ~62 s file, trimmed to 0.32 s, normalized and embedded
  base64 mono 64 kbps MP3 (~3 KB each). Walking on grass plays a random
  rustle (never the same twice in a row) with pitch/volume variation;
  sand steps keep their sampled crunches, and the procedural grass
  step remains the fallback until samples decode. Sound toggle mutes
  them.
- Eating likewise: Maa generated it in the Gemini app; three isolated
  chew takes (25.45 s, 40.75 s, 52.35 s) were cut from his ~62 s file
  (music/voice sections avoided), high-passed, compressed, normalized
  and embedded base64 mono 64 kbps MP3 (~12 KB each). Eating berries
  or mushrooms plays a random take (never the same twice in a row)
  with pitch variation; the procedural chews remain the fallback until
  samples decode. Sound toggle mutes them.
- Drinking likewise: Maa generated it in the Gemini app; three
  splash/gulp takes (3.35 s, 20.65 s, 43.75 s) were cut from his ~59 s
  file (loud music/voice bursts avoided), high-passed, compressed,
  normalized and embedded base64 mono 64 kbps MP3 (~15 KB each).
  Drinking at the water's edge plays a random take (never the same
  twice in a row) with pitch variation; the procedural drink glugs
  remain the fallback until samples decode. Sound toggle mutes them.
- Gathering/rustle likewise: Maa generated it in the Gemini app; three
  berry-bush rustle takes (1.35 s, 19.45 s, 50.15 s) were cut from his
  ~59 s file (music/voice/bird sections avoided), high-passed,
  compressed, normalized and embedded base64 mono 64 kbps MP3
  (~10 KB each). Gathering berries, fiber or mushrooms plays a random
  take (never the same twice in a row) with pitch variation and
  pan/distance; the procedural rustle remains the fallback until
  samples decode. Sound toggle mutes them.
- Mushroom-trip music + stronger trip: Maa generated psychedelic
  shamanic psytrance in the Gemini app; a 60-beat section at ~143 BPM
  (80.30 s, 25.17 s) was cut, one-bar crossfade-looped, normalized and
  embedded base64 stereo Opus 48 kbps (~145 KB). The 50 s trip now has
  a gradual onset, peak and comedown envelope driving music fade
  in/out (ambience ducked while it plays; stops after comedown, death
  or reload — trip state is never saved), saturated hue-cycling canvas
  colour, breathing FOV + subtle canvas warp/camera roll, vegetation
  vertex wobble (fronds/canopy/fiber/grass), sky colour waves,
  kaleidoscope overlay, denser sparkles and a 143 BPM beat pulse.
  HUD is outside the canvas effects and stays readable; Sound toggle
  mutes the music. Auto-quality pixel-ratio stepping still guards FPS.

## Update: Music toggle + trip auto-mutes background ambience

- New **Music on/off** pill in the HUD (plus a Music button in the pause
  panel and the N key), separate from the master Sound toggle. It
  controls the background ambience loops — birds, crickets, waves and
  campfire crackle (sampled loops and their procedural fallbacks) —
  while action sounds (chop, footsteps, eating, …) keep playing.
  The preference autosaves (`music` in the save) and defaults to on
  for existing saves.
- When a mushroom trip starts, the background ambience now switches
  off **completely** (previously it was only ducked) so only the
  shamanic psytrance plays; the psytrance itself is not affected by
  the Music toggle, only by the master Sound toggle. When the trip
  ends, ambience restores according to the Music toggle.

## Update: clean Freesound sounds, trip breathing, new trip music

- All sampled effects and ambience were replaced with clean Freesound
  recordings (every one CC0), fetched through the Freesound API:
  axe chop x3, pickaxe mine x3, tree fall, campfire loop (13 s),
  daytime birds loop (14 s), night crickets loop (14 s), ocean waves
  loop (18 s), sand footsteps x4, grass footsteps x4, eating x3,
  drinking x3, gathering rustle x3. One-shots are trimmed and
  peak-normalized (mono MP3); ambience loops are crossfade-looped
  Opus. Random choice (never same twice in a row), pitch variation,
  pan/distance, gains, Music toggle, trip auto-mute, master mute and
  procedural fallbacks are unchanged. Credits with source links:
  `docs/sound-credits.md`; a short credits line is in the Help panel.
- Mushroom trip now has a deep breathing loop under the psytrance
  (Freesound CC0, Artmasterrich Male_Slow_Breathing_01, one slow
  in/out cycle crossfade-looped). It fades in/out with the trip
  envelope, is not killed by the Music toggle (like the trip music),
  and the picture swell is synced to it: inhale expands canvas scale
  and FOV, exhale relaxes them.
- Trip psytrance replaced with Maa's new Gemini track
  (root_and_canopy): a 16-bar beat-aligned crossfade loop from
  85.13 s at ~143.6 BPM (26.7 s), peak-normalized stereo Opus.
  Beat pulse sync updated to 143.6 BPM; fade/duck/auto-mute
  behaviour unchanged.

## Update: quieter footsteps

- Sand and grass footstep volume reduced by about 40% after Maa's
  playtest (sand sample gain 0.30-0.42 -> 0.18-0.25, grass
  0.26-0.38 -> 0.16-0.23, random variation kept). Procedural
  fallback steps scaled the same way.

## Update: clothing + character customization

- **Customize** button on the title screen and **Character** in the
  pause menu open a customization panel (lagoon-slate/sand-amber
  glass, right side on wide screens, bottom sheet on phones) with a
  slow front three-quarter live preview of the character.
- Options: 6 skin tones, 6 hairstyles (Bun, Long, Crop, Mohawk,
  Ponytail, Bald), 8 hair colours, and 8 colours each for shirt,
  pants and hat, plus a **Random look** button. Colours tint the
  existing procedural skin/hair/cloth textures. The look autosaves
  (`look` in the save); existing saves keep the current default look.
- Craftable fiber clothing in the Craft menu: **Fiber Shirt**
  (6 fiber), **Fiber Pants** (7 fiber), **Fiber Hat** (4 fiber).
  Crafting wears the piece immediately: shirt body + sleeves, pants
  over the loincloth (loincloth hides), wide-brim hat (bun/mohawk
  hide under it). Worn state autosaves (`clothes` in the save).
- Warmth: each worn piece raises the warmth target (shirt +0.45,
  pants +0.45, hat +0.25, capped at 37.1), so a full outfit keeps
  him noticeably warmer on cold nights. Loincloth start unchanged.

## Update: "Spikes" hairstyle

- New seventh hairstyle in the Character panel, from Maa's reference
  photo: thick bleached dreadlock-like spikes radiating up and out
  from the crown with red-dyed tips and faded/shaved sides (the hair
  cap shrinks to a close crop underneath). 14 procedural tapered
  spikes, each with a red tip segment.
- Selecting Spikes defaults the hair colour to bleached blonde like
  the reference; the spike base still follows the chosen hair colour
  afterwards, tips stay red. Spikes hide under the fiber hat (like
  bun/mohawk), the choice autosaves with the look, and Random look
  can pick it. Existing saves are unchanged (appended as style 6).

## Update: animals & hunting

- 12 animals wander the island (3 crabs on the beach, 3 chickens, 3 pigs,
  3 cows), procedural detailed models with walk/idle/graze animation,
  habitat height limits (land animals avoid water, crabs stay on the
  shore), obstacle/player collision and occasional idle calls.
- Hunting: SWING hits animals in range/arc (axe 2 dmg, bare hand 1).
  HP bars show once hurt; chickens/pigs/cows flee when hit, crabs
  scuttle slowly. Death drops loot pickups gathered with USE:
  crab/chicken 1 raw meat, pig 2 meat + 1 leather + 1 fat,
  cow 3 meat + 2 leather + 1 fat. Animals respawn after ~45-80 s
  away from the player.
- Pack bar above the hotbar shows raw meat / cooked meat / leather /
  fat counts. Cook raw meat at a campfire (USE prompt or Craft menu
  "Cook Meat", with a sizzle sound), tap pack items to eat:
  cooked +45 hunger/+10 health, raw +18 hunger with a 25% stomach
  ache (-8 health). Inventory additions autosave; old saves load
  with zeroed new items.
- Mushroom trip: animals within range turn hostile for the trip,
  chase and attack the player (crab 3 / chicken 4 / pig 7 / cow 10
  damage), then calm down when it wears off. No building refuge yet.
- Animal call sounds are clean Freesound CC0 recordings (chicken
  cluck, pig grunt/squeal, cow moo, crab scuttle), embedded base64
  with pan/distance; hit thump and cooking sizzle are procedural.
  Credits in `docs/sound-credits.md` and the Help panel.

## Fix: white ovals on back + hotbar count badges

- The two pale oval patches on his back were the lat (back muscle)
  meshes: their shade material never received the skin texture map,
  so the customization tint ratio rendered as pale grey-white. It now
  shares the skin map, so the lats shade like the rest of his skin in
  every skin tone and clothing state.
- Hotbar resource counts moved from bottom-right (overlapping the
  item label) to amber corner badges at the top-right of each slot,
  clear of icon and label and readable at phone size.

## Update: death & respawn (same as Godot / itch.io)

- Health at zero now kills for real from every source (hunger, thirst,
  cold, animal attacks): controls lock, the body topples, any mushroom
  trip ends (music/breathing stop, animals calm), and a YOU DIED overlay
  shows the cause. There is no auto-respawn.
- Respawn choices match the Godot version: bed 10 s (keep items),
  sleeping bag 30 s (keep items), beach 20 s (everything carried stays
  on your corpse where you fell). Pick a place, wait out the countdown,
  then press RESPAWN. Waking restores health 70 / hunger 55 / thirst 60.
- Sleeping bag (10 fiber) and bed (12 wood + 8 fiber) are craftable in
  the Craft and Build menus and placed in front of you like the
  campfire; placing again moves the respawn point. Options without a
  placed bed/bag are disabled with a hint.
- Beach respawn drops inventory, axe and torch onto a corpse (blanket
  figure + pack + marker sticks); walk back and loot it with USE.
  Look and worn clothes are kept. An older unlooted corpse merges into
  the new one so nothing is lost.
- Beds, corpse and even the dead state (choice + countdown) persist in
  the autosave across reloads; old saves load unchanged, and a saved
  health of 0 is treated as dead.

## Update: building — stairs, windows, stair openings, 10 storeys

- Build menu (B): foundation (6 wood + 4 stone), wall (6 wood),
  window wall (5 wood + 2 stone, framed opening with cross bars and
  slight glass — see-through, blocks movement), door (6 wood + 2 fiber,
  USE to open/close; a closed door keeps animals and trip-hostile
  animals out), floor (8 wood), stairs (8 wood), roof (6 wood + 4
  fiber) and demolish. Campfire / sleeping bag / bed placement is
  unchanged and works on foundations and floors too.
- Ghost preview placement with explicit Place confirmation: green =
  valid, red = blocked with the reason on the build bar. Grid snap
  (3 m cells) with boundary hysteresis, arrow-pad nudges one grid
  step, Rotate turns walls/stairs, Level +/- aims at higher storeys.
  Character movement, joystick, turning and sprint stay fully normal
  while building; the guide lives in Help.
- Support rules: foundations level themselves to neighbours; walls
  stand on foundation/floor edges or the wall below; a floor needs
  just one wall below any edge (v75), roofs likewise need just one
  wall below (v106, triangle-edge walls count too); stairs need a
  foundation/floor beneath. Occupancy,
  terrain steepness/water, trees/rocks and standing-in-the-way are
  all checked. Piece cap 600.
- Up to 10 storeys: wall levels 0-9, floor slabs 1-9, roofs 1-10,
  one storey = 3 m. Stairs are walkable ramps with steps, stringers
  and railings; floors and roofs are walkable, walking off an edge
  falls (with fall damage from big drops), and the camera boom
  shortens against walls.
- Stair openings: a floor or roof piece above a stair cell
  automatically becomes an opening variant — a framed hatch hole
  (2 m wide, full cell length) with walkable side strips — whether
  the stairs were placed first or slid under an existing floor/roof.
  The player climbs up and down through it. Demolishing the stairs
  closes the hatch back to a solid piece. The opening is derived
  from the stairs below, so it survives save/reload at every level.
- Adjacent roofs join into one unified gable roof: ridge direction
  follows neighbours, fascia and gable ends only on exposed edges.
- Demolish refunds half the materials and refuses to remove a piece
  that other pieces depend on ("It is holding other pieces up").
- Walls/windows/closed doors collide for player and animals
  (sliding), hostile animals cannot attack through them or reach a
  player on an upper floor. All pieces, door open state and player
  height autosave; old saves load unchanged.

## Update: compact UI — build bar, menu close buttons, smaller panels

- The build placement bar no longer sits mid-screen: it is a compact,
  semi-transparent strip along the bottom edge (label row + arrow pad,
  Rotate, Level +/-, Place, Cancel), sized to leave the joystick on
  the left and SWING/USE/JUMP on the right uncovered at phone
  landscape sizes, so the ghost and character stay visible. The
  hotbar, pack bar and context prompt hide while building and return
  on cancel/place-mode exit.
- Every menu panel — Craft, Build, Help, Pause and Character — has a
  small round X button in its top-right corner that closes it and
  returns control (Pause X resumes; Character X exits the preview,
  returning to the title screen when opened from there). The death /
  respawn overlay intentionally has no X. Esc now closes an open
  panel first instead of opening Pause over it.
- The left status panel (DAY, clock, air, health/hunger/thirst/
  warmth) is more compact: narrower (196 px, 188 px on smaller
  screens), smaller padding, fonts and bars, all information kept.
- The hotbar is a bit smaller (56x50 px slots, 46x46 on smaller
  screens; icons 23/20 px) with labels and the amber count badges
  kept clear and touch targets still usable; the pack bar scaled
  down to match and sits closer above the hotbar.

## Update: fishing and freshwater

- Freshwater lake in the low northeast of the island (away from the
  south-beach spawn and the central home plateau, so existing bases
  are not flooded): a basin carved into the heightfield with a low
  berm separating it from the sea, a greener/calmer water surface
  than the sea, muddy shores and a reed fringe. Resource nodes and
  animals keep out of the lake; foundations cannot be built in it.
- Seawater is no longer drinkable: the prompt/toast explains it is
  salt water and points to the lake. Drink fresh water at the lake
  shore with USE (thirst to full).
- Waterskin (craft: 2 leather + 2 fiber): fill at the lake (3
  charges), tap it in the pack bar to drink anywhere (+45 thirst per
  charge). Charges shown in the pack bar; autosaves, drops to your
  corpse on a beach respawn like other gear.
- Fishing rod (craft: 4 wood + 3 fiber, hotbar slot 9 / key 9):
  visible straight in hand (third person and first-person
  viewmodel). Face the sea or the lake and tap SWING to cast — the
  bobber arcs out on a line, splashes, and waits 2.5-7 s; when it
  dips with a splash, tap USE (or SWING) within ~1.15 s to reel in
  a raw fish. Reel early for nothing, miss the window and it gets
  away but the line stays out; walking away snaps the line. Gentle
  auto-switch: rod comes out at the water from Hands, and the axe
  comes back near nodes/animals.
- Fish: raw fish in the pack (tap to eat: +14 hunger, 25% stomach
  ache -6 health), cook at a campfire (USE or Craft menu) for cooked
  fish (+35 hunger, +8 health, +5 thirst). Counts in the pack bar;
  autosaves and corpse-loot like meat.
- Fishing sounds are clean CC0 Freesound recordings (cast, lure
  plop, reeling) embedded as base64; see docs/sound-credits.md.
  Procedural fallbacks remain.

## Update: metal chain (ore, furnace, anvil, workbench, metal tools)

- 10 rusty metal-ore nodes (dark red-brown rock with bright metallic
  chunks, collision, depletion/respawn) scattered on higher ground.
  An axe or bare hands just bounce off with a clang and a hint:
  craft a **stone pickaxe (kirka)** first (3 stone + 2 wood + 1
  fiber, hotbar slot Q). Stone pickaxe mines ore +1/hit and stone
  +2/hit; the metal pickaxe +2 ore / +2 stone per hit, faster.
- **Low-grade fuel**: 1 animal fat + 2 fiber renders 2 fuel.
- **Furnace** (placeable from Craft or Build: 15 stone + 6 wood +
  2 fuel): smelting queue of up to 10, **2 ore + 3 wood = 1 metal
  bar in 20 s** each. Queue with USE at the furnace or the Craft
  menu's Smelt button; the prompt shows time left and queue size.
  While smelting the mouth flames, coals glow, a warm point light
  flickers (and warms you like a campfire), and the furnace roars.
  Queue and progress autosave and resume after reload.
- **Workbench** (10 wood + 4 stone) must be placed on a foundation
  (refused with a hint otherwise; existing saves have none to
  grandfather). **Anvil** costs **5 metal bars only**. Metal tools
  require a workbench AND an anvil within reach; the Craft menu
  shows whether both are in range.
- **Metal axe** (3 bars + 2 wood: +3 wood/hit, faster swings),
  **metal pickaxe** (3 bars + 2 wood), **metal sword** (2 bars +
  1 wood, slot R: 4 damage to animals, faster swings). All held
  straight in hand in third person and the first-person viewmodel;
  axe/pickaxe heads turn bright forged metal (slot labels M.Axe /
  M.Pick). Context auto-switch: sword for nearby animals, axe for
  wood, pickaxe for stone/ore, rod at water (torch and resource
  slots are never overridden).
- Pack bar shows ore, bars and fuel counts. Everything autosaves;
  old saves load with zeroed metal fields. Beach respawn drops ore,
  bars, fuel and all tools on the corpse; looting restores them.
- Sounds: Freesound CC0 anvil clangs (loganzsound) for ore hits,
  forging and sword strikes, and a CC0 furnace-fire loop (myLoop)
  while smelting, both embedded base64 with procedural fallbacks;
  see docs/sound-credits.md. The furnace loop follows the Music
  (ambience) toggle like the campfire.

## Update: pack bar moved to the top edge

- The pack bar (meat, cooked, leather, fish, waterskin, ore, bars,
  fuel, fat) no longer sits above the hotbar covering the context
  prompt ("Chop tree - SWING"). It now lives at the very top edge as
  a compact single row, centred under the top-right action buttons
  and shifted right so it clears the ISLAND BOY logo and the left
  status panel.
- Labels shortened (Meat, Fish, C.Fish, Water) with full names kept
  as aria-labels; on narrow landscape screens (<=820 px) the bar
  switches to icon + count only so the row still fits between the
  status panel and the right edge.
- The context prompt is pinned just above the hotbar (fixed offset
  instead of a percentage), so it stays fully visible at any screen
  height. Hotbar unchanged.

## Update: longer resource respawn timers

- Gatherable resource respawn times doubled at Maa's request:
  trees/palms, stone, fiber, berries and metal ore now respawn in
  130-200 s (was 65-100 s); mushroom patches in 200 s (was 100 s).
- Depletion behaviour unchanged (node hides, collision off, full HP
  on respawn). Animal respawn (45-80 s) unchanged.

## Update: armor tiers

- Three craftable armor sets, worn over clothing, matching the Godot
  version: **fiber armor** (20 fiber, armor 5), **leather armor**
  (8 leather + 6 fiber, armor 12) and **metal armor** (8 metal bars
  + 4 leather at a workbench + anvil, armor 20). Crafting a higher
  tier replaces the current set; lower tiers then show "(replaced)".
- Each armor point reduces **attack** damage by 2% (fiber -10%,
  leather -24%, metal -40%): animal attacks during a mushroom trip
  (and future night stalkers, via `damagePlayer(amount, cause, true)`)
  are blunted, while hunger, thirst, cold and fall damage bypass armor.
- Visuals: helmet (dome, brow band, crest, cheek guards — replaces
  the fiber hat and hides bun/mohawk/spikes like the hat), chest plate
  with pectoral plates and fauld skirt, pauldrons, forearm guards,
  thigh/shin guards and knee cops. Fiber is woven green-tan, leather
  brown, metal bright steel with amber trim. Shirt/pants stay visible
  underneath at the edges.
- Armor stacks a small warmth bonus over clothing (fiber +0.3,
  leather +0.45, metal +0.25; the 37.1 warmth cap still applies).
- The status panel shows an ARMOR bar/value. Armor autosaves (old
  saves load with none) and stays worn on death/beach respawn like
  clothes — it is not dropped on the corpse.

## Update: bandages

- Healing no longer depends on eating: food cannot be eaten on a
  full stomach, so **bandages** cover that case. Craft one from
  **3 fiber** in the Craft menu; the count shows in the top pack bar
  (drawn SVG icon, tap to use).
- Using a bandage restores **+25 health over 4 seconds** regardless
  of hunger. It is blocked with a message at full health, while a
  previous bandage is still healing, or when you carry none — never
  wasted. Healing caps at 100 and stops on death.
- Trying to eat at full hunger now hints at the bandage (or crafting
  one from 3 fiber) when health is below full.
- Soft procedural cloth-wrap sound. Bandages autosave with the rest
  of the inventory (old saves load with zero) and drop on the corpse
  on beach respawn like other carried items; looting restores them.

## Update: inventory UI — resources on top, usable hotbar below

- Maa's layout: the **top bar holds ALL resources** as one compact
  icon + count-badge row at the very top edge — wood, stone, fiber,
  berries, mushrooms, raw/cooked meat, leather, raw/cooked fish, fat,
  metal ore, metal bars, fuel, bandages and waterskin charges. Logo,
  action buttons and the status panel moved below it so nothing is
  covered. Tap food in the top bar to eat it (berries, mushrooms with
  the psychedelic warning, meat, fish); other resources explain
  themselves on tap.
- The **bottom-center hotbar holds only usable items**: Hands, Axe,
  Pickaxe (kirka), Sword, Fishing Rod, Torch, plus **Bandage** and
  **Waterskin** quick-use slots with count badges (tap heals/drinks
  without unequipping your tool). Pure resources (wood/stone/fiber/
  berry/shroom) no longer sit in the hotbar.
- Keys **1–8** follow the hotbar left to right (Q = pickaxe and
  R = sword kept as aliases). Context auto-switch (sword/axe/pickaxe/
  rod) is unchanged, as are autosave and old saves — internal slot
  numbers were kept, only display order and key mapping changed.
- Context prompt stays visible above the hotbar; building still hides
  both bars for the bottom build strip.

## Update: backpack inventory + spear

- **Slot inventory**: you start carrying only what fits the **8 hotbar
  slots** — each stack (resource, food, tool, bandage, waterskin) takes
  one slot, stacks grow without limit, and gathering/crafting/looting a
  *new* kind of item is blocked with a message when every slot is full
  (loot and smelted bars wait where they are instead of being lost).
- **Makeshift backpack**: craft from **12 fiber + 4 leather**, worn
  visibly on the back, adds **10 storage slots**. The **Pack** button
  (or I) opens a grid showing the 8 hotbar slots and 10 backpack slots;
  tap an item, then tap a slot to move/swap. Corner X closes it.
- **Usable only from the hotbar**: tools equip, and food/bandage/
  waterskin quick-use, only while on the bottom hotbar; the top bar
  still shows totals of everything carried. Crafting/building spend
  resources from hotbar + backpack combined, and new stacks land on the
  hotbar first, then the backpack. Context auto-switch only picks tools
  that are on the hotbar.
- **Spear**: primitive weapon from **4 wood + 2 stone + 2 fiber** —
  long shaft, knapped stone tip lashed with fiber, held straight in
  hand (third person + first-person viewmodel), **3 damage** (between
  stone axe 2 and metal sword 4) with **longer reach** (3.8 m vs 2.9 m).
  Auto-switch prefers sword > spear > axe for animals.
- **Death**: beach respawn drops hotbar + backpack contents (spear
  included) on the corpse; the worn backpack itself stays on you like
  clothes/armor. Corpse looting takes what fits and leaves the rest.
- **Migration**: old saves keep everything — if the carried stacks do
  not fit 8 slots the backpack is granted, and anything beyond 18
  stacks sits in a migrated-overflow section of the Pack grid until
  moved into free slots. Slot layout autosaves.

## Update: torch only burns while held + grip fix

- Maa's playtest: the torch glowed and lit the surroundings even with
  the axe in hand, and the held torch pointed the wrong way. Root
  cause: the light/flame/warmth checked only `torch && torchOn`, never
  the equipped slot; and the raised-arm carrying pose rotated the
  torch axis back through the forearm (flame behind the hand).
- New `torchHeldLit()` gate — owned + lit + on the hotbar + equipped
  slot + alive — now drives the point light, both flame meshes
  (third person + first-person viewmodel), the warmth bonus and the
  Torch pill's lit state. Switching to axe/hands/etc. turns the glow
  off immediately; the lit state is remembered, so re-equipping (or
  pressing Torch, which now equips it if it isn't held) relights it.
  A torch in the backpack never glows.
- Grip: the hand-torch group origin is the grip point inside the left
  fist, handle along +Y with the flame above the hand, and the render
  loop counter-rotates it against the shoulder/elbow pose every frame
  so it stays upright (slight forward tilt) instead of following the
  forearm. The carrying pose now applies whenever the torch is held,
  lit or not. First-person viewmodel torch straightened through the
  fist, flame above the hand, tilted slightly away from the camera.
- Validation: `node --check` on the extracted module passes; a logic
  harness verified the `torchHeldLit` truth table (axe/hands/backpack/
  unlit/dead all dark, held+lit bright) and the grip geometry (torch
  axis up-vector y=0.99, slight forward tilt, vs y=0.54/z=-0.84
  pointing backward before). Headless Chrome is still policy-blocked
  in this environment, so no screenshot — Maa's Pixel playtest is the
  visual check.

## Update: torch fail-safe gate + shirt shoulders covered

- Maa's playtest (portrait, axe held, torch in hotbar slot 3) still
  showed the warm light circle, and bare shoulders with the fiber
  shirt worn.
- Torch: the equipped item's identity is now authoritative —
  `torchEquipped()` requires the selected hotbar slot to actually
  contain the torch (`hotbar[hotbarIdx] === 'torch'`) as well as the
  legacy slot code, so any hotbarIdx/slot desync from backpack swaps
  or old saves fails safe (dark) instead of glowing. Switching to any
  other item extinguishes the torch outright (`torchOn = false` in
  `equipItem`/`refreshViewmodel`), and the render loop enforces
  `torchLight.visible`, flame visibility and hand/viewmodel torch
  visibility from the gate every frame. Re-equipping the torch (or
  pressing Torch) relights it.
- Shirt: the old sleeve capsule top stopped at y +0.05 relative to
  the shoulder, leaving the deltoid ball (top y +0.105) bare above
  it. Added a shoulder cap (r 0.132, top y +0.14) over each deltoid,
  a longer sleeve (r 0.117, down to the elbow) over the upper
  arm/bicep, and a shoulder yoke across the trapezius line. Same
  shirt material/tint, toggled with the shirt in `applyLook`;
  armor pauldrons still sit over the caps.
- Validation: `node --check` passes; a 24-case harness over the
  extracted gate functions passes (Maa's exact layout, torch held in
  every hotbar position, desync, backpack-only, unlit, dead,
  unowned); shoulder coverage verified numerically. Headless
  Chrome remains policy-blocked here, so no screenshot — Maa's Pixel
  playtest (after a hard reload, since GitHub Pages can serve a
  cached build for a few minutes) is the visual check.

## Update: realistic character model

- Rebuilt the procedural survivor at realistic proportions (~1.83 m,
  head ~0.24 m): tapered lathe-profile limbs (thigh/calf, upper arm/
  forearm), narrower waist under a broader ribcage, neck with traps
  and clavicles, subtle pecs/abs/obliques/lats/shoulder blades/spine
  groove, knee caps, ankles, shaped feet with five graduated toes,
  flattened palms with two-segment fingers and thumbs.
- Face: cranium + tapered jaw/chin, cheekbones, brow bone, eye whites
  with irises, capsule brows, nose bridge/tip/nostrils, lips, ears,
  light stubble. Skin texture gained mottled tan patches and pores
  with gentler bump; all six skin tones still tint through applyLook.
- All 7 hairstyles (incl. Spikes, scaled to the new head), fiber
  shirt (shoulder caps/sleeves/yoke retained), pants, hat, all armor
  tiers, backpack and loincloth resized to fit with no bare patches;
  tool grips (axe/pick/sword/spear/rod/torch) moved to the new hand
  position, first-person viewmodel hand tapered with fingers.
- Animation: ankle pitch (toe-off/dorsiflexion), breathing chest,
  deeper sprint knee bend, natural elbow carry; walk/run/idle/gather
  joint ranges unchanged in spirit, no per-frame allocations added.
- Validation: `node --check` passes, no duplicate IDs, extents
  verified numerically (head top ~1.83 m, sole at ground level,
  sleeve cap/pauldron/shirt/cuirass radii nest outside the body).
  Headless Chrome remains policy-blocked here, so no screenshot —
  Maa's Pixel playtest is the visual check (face at preview distance,
  hairstyle/hat/helmet fit, tool grips).

## Update: smooth character rebuild (lumpy model rejected)

- Maa's verdict on the previous "realistic" build: stacked spheres --
  breast-like pecs, bulging belly/abs, segmented arms/legs, odd face.
  Rebuilt sculpt-first instead of detail-first.
- Torso is now ONE smooth lathe surface (`TORSO_PROFILE` /
  `torsoSurface`), elliptical cross-section (wider than deep), pelvis
  to neck; waist/chest/shoulder slope come from the profile alone.
  Every pec/ab/oblique/trap/clavicle/lat/shoulder-blade/spine mesh is
  deleted. Waist-to-chest radius rises monotonically, chest-to-neck
  falls monotonically -- no local bumps to read as lumps.
- Arms and legs are single tapered profile pieces per segment
  (`tapered`): no deltoid/elbow/wrist/knee/calf/quad balls, ends only
  slightly rounded so joints overlap invisibly. Hands are a flattened
  palm mass + thumb, feet one smooth shape (no toe/finger segments).
- Head is one deformed sphere: oval cranium tapering to a subtle jaw,
  face slightly flattened; eyes/brows/nose/lips/ears small and flush.
  Cheek/jaw/chin/brow-bone/stubble balls deleted.
- Shirt and armor cuirass reuse the same torso surface inflated
  (+0.013 / +0.030), sleeves are one smooth piece over the shoulder
  (no yoke/caps), armor pec plates and centre ridge removed, trim
  bands flush. Pants/hat/helmet/backpack/loincloth refit to the new
  extents; hairstyles (incl. Spikes) and customization unchanged;
  tool grips and animations untouched (hand position preserved).
- Skin texture made subtler (mottling/pore alpha and bump reduced).
- Validation: `node --check` passes, no duplicate IDs, profile
  monotonicity and extents verified numerically (head top ~1.83 m,
  chest half-width 0.20 m vs waist 0.15 m, depth 0.14 vs 0.10 m),
  front silhouette plotted from the exact profile radii and
  inspected. Headless Chrome remains policy-blocked here, so no
  in-game screenshot -- Maa's Pixel playtest is the visual check.

## Update: head/neck fix (face was sunk in a thick neck)

- Maa's verdict on the smooth rebuild: the face was not even visible,
  sunk inside a thick neck. Root cause: the torso lathe ran up to
  y 0.66 (world 1.66 m) as a wide trap mound, while the chin sat at
  1.59 m -- 7 cm BELOW the top of the mound, and at chin height the
  torso was ~15 cm half-width against the head's 9 cm.
- Torso profile now ends at y 0.595 with the traps sloping down to
  the shoulders (half-width 0.20 m at chest -> 0.14 at 1.56 m ->
  0.065 at the neck base). The neck is its own thin near-round piece
  (r ~0.052, diameter 0.104 m vs head width 0.164 m), flaring into
  the traps and running up inside the head.
- Head raised and slightly smaller: head group 0.60 -> 0.64, head
  centre 1.72 m, chin 1.61 m (11 cm clear above the 1.50 m shoulder
  line), crown still 1.83 m, eyes at 1.70 m (matches first-person
  camera height). Eyes/brows enlarged slightly so the face reads at
  gameplay distance; jaw protrudes ~4 cm ahead of the neck front.
- All 7 hairstyles (incl. Spikes), hat and helmet refit to the
  raised, narrower head; shirt collar shrunk around the thin neck
  (top edge 1.59 m, below the chin); cuirass top 1.585 m; backpack
  bedroll stays behind the head with clearance.
- Validation: `node --check` passes, no duplicate IDs, extents
  verified numerically (chin/shoulder/trap-top/neck-vs-head ratios
  above) and a front silhouette plotted from the exact profile
  radii inspected -- visible neck, face clear of the traps.
  Headless Chrome remains policy-blocked here, so no in-game
  screenshot -- Maa's Pixel playtest is the visual check.

## Update: character front view (bigger head, readable face, shaped torso)

- Maa's front-view verdict: head too small, face barely visible, torso
  a flat barrel, arms straight cylinders, hands paddles, loincloth an
  odd oval flap.
- Head enlarged to normal proportion: 0.244 m tall = height / 7.5
  (was 0.216 m, ~1/8.5), 0.188 m wide; crown still 1.83 m, chin
  1.59 m (8.6 cm clear above the shoulder line), jaw 0.135 m wide vs
  neck diameter 0.104 m (neck/jaw 0.77), traps sloping to shoulders.
- Face readable at gameplay distance: eye whites (43 mm wide) with
  dark irises, thicker brows, protruding nose with tip ~2.7 cm ahead
  of the face plane, larger lips, ears at the wider head sides.
- Torso front shaped by profile + flush shading only: chest
  half-width 0.205 m vs waist 0.140 m (ratio 1.46, stronger V), plus
  skin-shade under-pec arcs, sternum and ab lines hugging the surface
  -- no raised pec/ab meshes, no lumps.
- Arms: rounded deltoid caps flowing into tapered upper arms and
  forearms (elbow bend from the existing hang pose), hands now palm +
  four simplified fingers + thumb instead of paddles. Shirt sleeves
  and armor pauldrons enlarged to cover the deltoids.
- Loincloth is now primitive shorts: hip wrap + seat + two short leg
  wraps with hems around the upper thighs; the oval front/back flaps
  are deleted.
- All 7 hairstyles (incl. Spikes, scale 0.68 -> 0.78), hat, helmet,
  shirt, armor and backpack refit to the bigger head/deltoids.
- Validation: `node --check` passes, no duplicate IDs, extents/ratios
  verified numerically (above) and a front silhouette plotted from
  the exact profile radii inspected -- V torso, visible neck, head in
  proportion. Headless Chrome remains policy-blocked here, so no
  in-game screenshot -- Maa's Pixel playtest (cache-bust link) is the
  visual check, especially face readability from the front.

## Update: realistic face sculpt (reference proportions)

- Maa supplied a realistic male head sculpt as proportion guide (body
  already much better; face was googly: protruding eye balls, odd nose,
  floating lips, fringe over the forehead). Adapted procedurally, not
  a copy of the person.
- Head rebuilt as a sculpted profile surface instead of a deformed
  sphere: broad cranium (0.194 m), brow ridge over deep-set sockets,
  defined cheekbones, strong jaw angle and chin; the face plane stays
  forward at lips/chin. Landmarks: crown 0.190, hairline ~0.145, brow
  0.082, eyes 0.068, nose base 0.022, lips -0.002, chin -0.054.
- Eyes inset flush almonds: socket shadow, white/iris/pupil flattened
  (front z 0.083-0.085, ~11 mm behind the brow plane), upper/lower
  eyelid lines, flattened natural brows above the ridge.
- Nose integrated: straight bridge buried at the base, tip ~2 cm
  proud, wide nostril wings with dark nostrils. Lips flush with the
  mouth plane (front within ~2 mm), separated by a dark mouth line.
  Ears span brow-to-nose-base height with inner-ear shading.
- Hair cap moved back/up and fringe raised so the hairline sits above
  the brows on all hairstyles; front hair strands thinned.
- Validation: `node --check` passes, no duplicate IDs, protrusion
  depths verified numerically above. Headless Chrome remains
  policy-blocked here, so no in-game screenshot -- Maa's Pixel
  playtest (cache-bust link) is the visual check.

## Update: photorealism stage 1 (character + lighting)

- Character materials are now physical: skin gets a 512px procedural
  texture (mottling, faint veins, freckle clusters, pores, fine lines)
  plus a roughness-variation map, warm sheen (fake subsurface), a
  whisper of clearcoat and sky-environment reflection. Hair is 512px
  individual strands with a roughness map and sheen shine bands;
  clothes get a woven warp/weft texture with fiber flecks; armor gets
  grain/scratch texture and a roughness map so metal reflections break
  up, with per-tier env intensity/clearcoat/sheen in applyLook. Eyes
  are glossy clearcoat with a catchlight glint; lips have clearcoat.
- Lighting: procedural sky PMREM environment (gradient + sun disc)
  drives reflections on skin/eyes/metal/water, scaled by daylight;
  hemisphere fill lowered to match. Sun is stronger (2.95) with a
  tighter 36 m shadow camera, adaptive shadow resolution (2048
  desktop / 1536 phone, auto-quality steps 1280/1024/768), tuned
  bias/normalBias and soft radius. A warm rim/backlight opposite the
  sun (golden-hour peak) fakes subsurface glow on skin/hair edges.
  ACES exposure retuned (0.86 night -> 1.10 day), fog widened to
  48-210 m aerial perspective.
- Grounding: soft radial contact-shadow blobs under the player
  (height-aware), animals, and instanced under trees/rocks/ore.
- Water: sharper sun glitter (pow 620) plus broad sheen, stronger
  fresnel sky reflection; lake is low-roughness with env reflection;
  terrain gets roughness variation and slight env response.
- Gameplay/save/UI unchanged; no post-processing chain added.
  Validation: `node --check` passes, no duplicate IDs, material
  parameters verified against bundled Three r160. Headless Chrome
  remains policy-blocked here, so Maa's Pixel playtest (cache-bust
  link) is the visual/performance check.

## Update: painted face texture (protruding features removed)

- Maa's verdict on the sculpted face: not a realistic human face at
  all -- puffy cheeks, cartoon eyes/nose/lips, hard hair-cap edge.
- New approach: the face is painted into a detailed 1024 canvas texture
  (`paintFace`) mapped onto one smooth head profile. Head UVs are
  remapped with the face centre at u=0.5, the seam at the back, and
  v = 0.5 + y/0.60 so texture scale is isotropic (landmarks: hairline
  canvas y 265, brow 365, eyes 396 at x 447/577, nose base 474, lips
  515, chin 604).
- Painted detail: skin mottling/pores/freckles, forehead lines, eye
  sockets, almond eyes with iris fibres/pupil/highlight/lids/lashes,
  brows as individual hairs, nose side-plane shading and nostrils,
  cheekbone/hollow shading, nasolabial folds, lips with mouth line,
  jaw stubble, painted ears at the sides, under-jaw shadow.
- All protruding cheek/eye/brow/lip/ear meshes deleted; geometry keeps
  only a subtle nose bridge/tip for the side profile. Head profile
  narrowed at cheeks/jaw so the silhouette is no longer puffy.
- The texture repaints per skin tone / hair colour / hairstyle (cached),
  so eye whites and lips are not tinted by a skin multiplier and the
  bald style has no painted root stubble.
- Hair cap ball replaced by a profile-following shell with a natural
  hairline (front 0.148, sides 0.066, back -0.016, temple recession)
  and a feathered alpha strand edge; crop/Spikes lift only the shell's
  lower edge for faded sides.
- Validation: module syntax check; UV landmark assertions (front
  u=0.5, sides 0.25/0.75, landmark order); paintFace run against a mock
  canvas (draw calls, repaint cache, tone/style repaint); removed-mesh
  assertions. No in-game screenshot (headless Chrome policy-blocked in
  this environment) -- Maa's Pixel playtest is the visual check.

## Update: title flow (Continue / New Game)

- The title screen now has only **PLAY** (the separate CUSTOMIZE button
  is gone). With a save present, Play opens a **Continue** (labelled
  with the saved day) / **New Game** choice; Continue loads the
  autosave straight into the game.
- **New Game** asks for confirmation before erasing the saved island,
  then resets everything (world, buildings, inventory, stats, day) and
  opens **character customization automatically**; the panel's button
  reads **Start** and begins the fresh game with the chosen look.
  With no save, Play goes straight to that same customization.
  Cancelling customization (X/Esc) returns to the title without
  creating a save (autosave is held back until Start).
- Customization remains available in game via pause -> Character.
- Validation: module syntax check passes, no duplicate IDs, all
  `$('...')` references resolve, flow assertions pass (no-save ->
  customization, save -> choice, Continue starts, New Game confirm
  erases + reloads into customization, Done/Start saves and starts).
  No in-game screenshot (headless Chrome policy-blocked in this
  environment) -- Maa's Pixel playtest is the visual check.

## Update: detailed character customization

- **Male / Female** character choice in the Character panel (sections:
  Character, Face, Body shape, Skin tone, Hairstyle, Beard/mustache
  for male, then colours; panel scrolls on phone, corner X, front
  preview, Random look respects the chosen gender).
- **Faces:** 5 male faces (Classic, Strong jaw, Gentle, Weathered,
  Youthful) and 5 female faces (Classic, Elegant, Bright, Strong,
  Soft) as painted-texture variants — eye spacing/size, brow
  thickness/arch, nose width, lip width/fullness/colour, jaw and
  cheek shading, iris colour, longer female lashes.
- **Body shapes:** male Slim / Athletic / Muscular / Heavy, female
  Slim / Athletic / Curvy / Strong — torso, arms, legs, hips and
  shoulders scale; shirt, armor cuirass, pants/loincloth and backpack
  follow the shape. Female model has narrower shoulders/neck, wider
  hips and a tasteful cloth top worn under shirt/armor.
- **Hairstyles:** 15 total — added Waves, Bob, Braid, Curly, Buzz,
  Pigtails, Dreads and Side sweep to the previous seven.
- **Beards (male):** None, Stubble, Short beard, Full beard,
  Mustache, Goatee — painted individual hairs plus subtle geometry
  volume for short/full/goatee and mustache.
- Look (gender/face/body/beard included) autosaves; old saves load as
  the previous male athletic look with stubble.
- Validation: module syntax check passes, no duplicate panel IDs,
  paintFace executed for all 900 gender/face/beard/hairstyle
  combinations against a mock canvas. No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel playtest is the
  visual check for female proportions, new hairstyles and panel fit.

## Update: v39 — doorway under a floor (bug fix)

- **Bug:** after putting a floor on the second storey, Maa could not
  get back into the house through the open door. Cause: floor-slab
  side collision in `resolveBuildingCollisions` treated the whole
  cell as a solid column from `top-STOREY-0.4` to `top-0.55`, pushing
  the player out to radius distance at the cell edge even though the
  slab is only a ceiling band a full storey overhead. Leaving worked
  (inside the cell was exempt, the push then helped outward);
  re-entering did not.
- **Fix:** a floor slab only pushes when the body is near slab height
  (feet within 1.75 m below its top, the same vertical reach as wall
  collision — falling/stepping against its edge still collides).
  Foundations keep their full-height solid skirt. The step-up
  threshold is now 0.65 m, matching the grounded step-up allowance,
  so a step the ground code accepts is not pushed back at the edge.
- **Version label:** `v39` now shows on the title screen and next to
  the ISLAND BOY brand in the HUD, so screenshots identify the build.
- No save-format change; existing saves (including Maa's house with
  the floor already placed) load unchanged and the doorway works.
- Validation: movement simulation harness extracting the real
  building/collision/ground code — 16/16 pass: open door with and
  without floor above, exit + re-enter, closed door and wall still
  block with floor above, walking on the floor, falling off its
  edge, stairs through the hatch onto a landing, hatch centre open /
  side strip solid, 0.60 m foundation step-up through the door,
  mid-height slab edge still blocks, foundation skirt still blocks
  from well below, second-storey door under a floor, diagonal entry.
  Module syntax check passes; no duplicate IDs. No in-game screenshot
  (headless Chrome policy-blocked in this environment) — Maa's Pixel
  playtest is the visual check.

## Update: v40 — more freshwater + CC0 photo textures

- **Freshwater bodies:** west pond, southeast pond and a north spring
  pond join the northeast lake, plus a stream carved from the north
  pond down into the lake (water ribbon, reed banks). Drink, fill the
  waterskin and fish at all of them; sea stays salt. Nodes, animals
  and foundations respect ponds/stream; all sit away from the home
  plateau and spawn, original lake carve unchanged, save format
  unchanged. Help lists the locations.
- **CC0 photo textures (Poly Haven):** terrain is now a sand / leafy
  grass / mossy rock splat blended by height and slope over the
  painted vertex colours; bark, palm bark, rock nodes and building
  planks use diffuse + normal maps. The 12 JPGs (512 px, ~0.7 MB
  raw) are embedded as base64 data URIs inside `index.html` (like the
  sounds), because the GitHub push tool rejects binary JPGs — no
  external asset files are needed at runtime; source copies remain in
  `assets/textures/` locally. Placeholder-first loading means a
  missing/failed texture falls back to a neutral tint instead of
  black. Credits and license: `docs/asset-credits.md`.
- **Character models researched, not faked:** Mixamo (raw-file
  redistribution ban vs public repo) and Ready Player Me (shutdown +
  CC BY-NC-SA) are disqualified. Ara/MakeHuman CC0 is the viable
  rigged-human route but needs size optimization first — see
  `docs/asset-credits.md`.
- Version label `v40` on title + HUD.

## Update: v41 — CC0 rigged character, texture fix, auto-update

- **Texture bug fixed (v40 white trunks / pale terrain):** `loadTex`
  created a `THREE.DataTexture` placeholder and swapped in the decoded
  image afterwards; three r160 uploads DataTextures from `image.data`,
  so the photo textures never reached the GPU and the 1×1 neutral
  placeholder (near-white / beige) stayed on bark, palm, rock, planks
  and the terrain splat. Now a plain `THREE.Texture` with a canvas
  placeholder, so the embedded Poly Haven diffuse + normal maps
  actually display. Terrain splat also tightened (sand only near shore
  height, finer tiling, contrast curve, gentler vertex-colour multiply)
  so sand/grass/rock variation reads instead of washed beige.
- **CC0 rigged character integrated:** male + female MakeHuman bodies
  generated with Ara 3D Gen (`npx ara3d export`, Athletic man/woman,
  loincloth, female bikini top, low detail, game-lite rig, no hair —
  procedural hairstyles ride the Head bone). Clips: Idle, Walk, Run,
  Jump, Pick up (ground), Sword slash, Lie down. Raw GLBs were
  4.1/4.7 MB; optimized to **805 KB / 1.06 MB** by dropping loincloth
  normal maps, downscaling textures (skin 1024, eyes/brows/lashes/
  garment 256) and pruning unreferenced bufferViews. Both GLBs are
  embedded base64 in `index.html` (push tool is UTF-8-only) and parsed
  lazily per gender with the three r160 GLTFLoader bundled inline
  (MIT). Procedural character is the instant fallback if parsing fails.
- **Customization/equipment preserved:** gender selects the GLB, skin
  tone tints the skin material, hair colour tints brows/lashes, body
  shape scales the root, procedural hair/beard/hat/shirt/pants/armor/
  backpack/tools re-parent onto skeleton bones (`WeaponR` for tools,
  LeftHand for torch). Face variants no longer repaint a face texture
  (real GLB face; brow/eye tint only) and stubble has no geometry yet.
  Save format unchanged. First person still uses the viewmodel.
- **Automatic version check:** `version.json` (`{"version": 41}`) is
  fetched `no-store` on load and every 5 minutes. On the title screen
  a newer build reloads once to `?v=<new>` (sessionStorage loop guard,
  save preserved); mid-game it shows a tap-to-reload update button
  instead of interrupting. **Push list must include `version.json`**
  alongside `index.html`, `three.module.min.js`, `README.md`,
  `docs/asset-credits.md`.
- Version label `v41` on title + HUD; `BUILD_VERSION = 41`.

## Update: v42 — GLB character clean-up (procedural overlays removed)

- **Diagnosis of Maa's v41 screenshot** (lumpy stacked-muscle body, small
  face, loincloth flap): the GLB itself parses and skins cleanly
  (verified in Node with the bundled loader + ImageBitmap stub: male
  13 meshes/26 bones, Idle bbox 0.69 × 1.82 m; female 16/26,
  0.56 × 1.63 m; embedded base64 byte-identical to
  `assets/characters/*.glb`). The lumps were procedural leftovers on
  top of the real model: the per-mesh hide list missed loin/belt/
  ankle wraps/female top, and `applyLook()` re-showed the procedural
  loincloth over the GLB's own. Hair/hat/shirt/pants/armor overlays
  were also sized for the bigger procedural body, and the full
  procedural body-shape width/depth factors squashed the GLB.
- **Fix:** when the GLB is active the whole procedural rig (`hips`
  subtree) is hidden — bone-attached overlays (hair, clothes, armor,
  backpack, tools) are no longer under `hips`, so they stay visible.
  `applyLook()` no longer re-shows loin/female-top over the GLB.
  Overlay fit scales: head/hair 0.90/0.94/0.90, shirt 0.94/1/0.86,
  pants 0.96/1/0.88, sleeves 0.90, armor 0.94/1/0.88, backpack 0.92
  (absolute from remembered base scale, no compounding on gender
  switch; restored on fallback). Body-shape root scaling damped to
  60% so Heavy/Muscular widen without squashing. Skin normals
  recomputed smooth (low-detail facets read as segmented muscle
  rings), skin roughness 0.66 / env 0.35, GLB meshes don't receive
  shadows.
- **Load robustness:** `glbEnsure()` queues requests made while
  loading instead of dropping them, verifies Head/Hips bones and
  materials after parse, logs `console.info` on success and
  `console.error` + `window.__game.glbError` on failure, and retries
  once after 1.2 s before staying on the procedural fallback.
- Version label `v42` on title + HUD; `BUILD_VERSION = 42`;
  `version.json` bumped to 42. Push list unchanged (index.html,
  three.module.min.js, README.md, docs/asset-credits.md,
  version.json — push index.html separately if the batch 413s).

## Update: v43 — GLB load robustness + on-screen diagnostic

- **Maa's v42 close-up** still showed the grotesque procedural body
  (painted googly face, skin-shade chest lines, bust/loin balls), i.e.
  either the GLB load failed in the phone browser and the procedural
  fallback was on screen, or procedural parts survived over the GLB.
  The GLB files themselves are clean (software render + Node skinning:
  male Idle bbox 0.69 × 1.82 m, female 0.56 × 1.63 m, smooth body).
- **Robust load path:** embedded GLB bytes now load via a Blob URL
  (`loader.loadAsync`, 9 s timeout) like a normal .glb fetch. If that
  fails for any browser reason (ImageBitmap/texture decode is the most
  browser-dependent step), it retries with a **textureless GLB**
  stripped in memory (`glbStripTextures`: images/textures/samplers and
  all material texture refs removed, explicit material colours for
  skin/eyes/brows/cloth) — that parse has no image decode at all.
- **No procedural resurrection:** overlays attach to bones first, then
  every skin/head/shade mesh is swept invisible wherever it was
  re-parented (headG rides the GLB Head bone, so `hips.visible=false`
  alone left the painted face over the real head), and `applyLook()`
  force-hides hips/head/nose/chest/neck/belt whenever the GLB is
  active. Export smooth normals are kept (recomputing faceted the
  skin), hair overlay scaled 0.84/0.88/0.84, body-shape root scaling
  capped at 1.08/1.10 so Heavy cannot squash the model.
- **Diagnostic:** title + HUD version label now reads
  `v43 · GLB male/female`, `v43 · GLB … (no tex)`, `v43 · GLB loading`
  or `v43 · fallback`; Help panel shows the same plus the short error.
  A screenshot therefore proves which character path is live.
- Validation: module syntax OK, 190 IDs no duplicates, both stripped
  GLBs parse with the bundled loader in Node (26 bones, 13/16 meshes,
  7 clips, no material maps, Idle bbox as above). No in-game
  screenshot (headless Chrome policy-blocked, not bypassed).
- `BUILD_VERSION = 43`, labels v43, `version.json` 43. Push list:
  index.html (separately if batch 413s), three.module.min.js,
  README.md, docs/asset-credits.md, version.json.

## Update: v44 — GLB skin colour, hair placement, spear grip + thrust

- **Maa's v43 screenshot:** GLB loaded textureless and completely white
  with a blank face; hair bun sat at the back of the head; spear shaft
  hung vertical beside the body, hand not gripping it.
- **White body root cause:** `glbApplyLook` applied the texture-tint
  *ratio* (`tintMat`) even with no map, so the default skin tone gave
  ratio 1,1,1 = pure white. Now: with a map, tint against the skin
  texture's average (0xdfa889); without a map, set the chosen skin
  tone directly (warm tan default #bd8660). Eyes/brows/lashes/lips
  (Skin details overlay) and loincloth/briefs/bikini get explicit
  colours in the no-tex path; strip-palette colours darkened/completed
  (hip panels, stripe, strings).
- **Textures restored first:** textured parse now hides
  `createImageBitmap` during the parse so the vendored loader uses
  TextureLoader (canvas `<img>` decode) instead of ImageBitmapLoader,
  and parses the embedded bytes directly (20 s timeout). A mapless
  skin after parse is reported as `(no tex)` in the diagnostic;
  textureless remains last resort, now correctly coloured.
- **Hair placement:** headG gets an explicit Head-bone-local transform
  (0, -0.024, 0.002) instead of the attach-preserved one that sat
  4.7 cm behind the GLB head centre. Numerically: hair crown lands on
  the GLB crown for both sexes (male 1.795 vs 1.794 m, female 1.743
  vs 1.743 m), eyes at 1.68/1.63 m, shell front/back z +0.094/-0.090
  vs head z -0.048..+0.13. All hairstyles ride headG, so all follow.
- **Weapon grip:** tools get explicit WeaponR-local transforms instead
  of attach-preserved procedural ones. Socket +Y points forward/up in
  Idle (world ~[0.06,0.26,0.96], 9.7 cm along the hand from the wrist
  = fist centre), so grip-at-origin tools extending +Y sit in the
  fist: spear shaft through the fist, tip forward/up at rest
  (rot.x -0.38); sword identity; axe/pick yaw PI so the head is above
  the shaft; rod angled up; torch upright in LeftHand and no longer
  counter-rotated by the procedural arm pose when the GLB is active.
- **Distinct weapon animations:** spear = thrust overlay (wind back
  -0.15 m, drive +0.42 m along the shaft through the fist, recover;
  torso twist/lean + elbow extension), axe/pickaxe = overhead chop
  arc on the slash clip with lean/twist, sword = slash with twist.
  Procedural fallback and first-person viewmodel get the same
  thrust-vs-chop distinction. Call sites pick the kind by equipped
  tool (animal/empty swing and wood/stone/ore gathering).
- Validation: module syntax OK, 190 IDs no duplicates, colour/grip/
  hair/strike-curve numbers checked numerically (above). No in-game
  screenshot (headless Chrome policy-blocked, not bypassed) — Maa's
  Pixel checklist: skin warm tan (label ideally `v44 · GLB male`
  without `(no tex)`), face features visible, bun on the crown with
  hair covering the head, spear gripped tip-forward and thrusting,
  axe chop arc.
- `BUILD_VERSION = 44`, labels v44, `version.json` 44. Push list:
  index.html (separately if batch 413s), three.module.min.js,
  README.md, docs/asset-credits.md, version.json.

## v45 — axe grip fix + CC0 animal models

- **Axe/pickaxe grip:** Maa's v44 screenshot showed the axe blade flat
  above the fist, edge up/backwards. Cause: the WeaponR overlay used
  yaw PI, mapping the blade (built toward local +Z) to socket -Z (up).
  Now rot.x=-1.22 maps blade/spike to socket +Y (forward, edge leading)
  and the handle mostly to socket -Z (upright through the fist, slight
  forward lean). Sword (identity, blade +Y forward), spear (rot.x -0.38,
  tip forward/up), rod (-0.55) and torch (LeftHand -PI/2, upright)
  checked against the same socket axes and left as verified in v44.
- **Animals:** Quaternius CC0 rigged models replace the procedural
  chicken/pig/cow/crab (Farm Animal Pack chicken+pig, Ultimate Animated
  Animals cow, Ultimate Monsters Crab Enemy; via Poly Pizza, CC0 1.0
  per model page). Optimized by pruning duplicate/unused clips
  (cow 1,028,584 → 465,648 B; total 1,119,436 B) and embedded base64.
  Parsed once per species with the vendored GLTFLoader (textured parse
  first, textureless retry), cloned per animal with a manual skeleton
  rebind, one AnimationMixer per animal. Scales: chicken 1.05, pig
  0.62, cow 0.38, crab 0.42 (all face +Z like the AI yaw). Clips map to
  AI modes: idle/graze (Idle_Peck, Idle_Eating, Eating), wander Walk
  (chicken Run slowed), flee/hostile Run/Gallop, trip attack
  (Attack/Headbutt/Attack_Headbutt/Bite_Front), hit react where the
  model has one (cow, crab), Death clip clamped instead of the
  procedural topple. Collision radius, loot, sounds, trip hostility,
  respawn and health bars unchanged; procedural models show until the
  GLB lands and remain the fallback on parse failure.
- Validation: module syntax OK, 190 IDs no duplicates, embedded animal
  GLBs byte-identical to optimized files (SHA-256 checked), all four
  parse with the bundled loader in Node, every mapped clip present,
  two independent clones+mixers per species verified. No in-game
  screenshot (headless Chrome policy-blocked, not bypassed). Maa Pixel
  checklist: axe blade forward edge-leading at rest and in chop,
  pickaxe spike forward, animal sizes vs player (cow ~1.7 m at back),
  walk/run/death clips, crab look, load time (~6.45 MB page).
- `BUILD_VERSION = 45`, labels v45, `version.json` 45. Push list:
  index.html (6,449,302 B, separately if batch 413s),
  three.module.min.js, README.md, docs/asset-credits.md, version.json.

## v46 — split asset bundles + trees/rocks/ore/hemp

- **Push-size split:** index.html had grown to 6,449,302 B and the GitHub
  push tool rejected it (HTTP 413). The base64 animal GLBs moved to
  `assets-animals.js` (1,493,110 B) and the CC0 photo textures to
  `assets-textures.js` (930,825 B), both loaded via classic script tags
  (`?v=46`) before the game module and read from
  `window.IB_ANIMAL_GLB_B64` / `window.IB_EMBEDDED_TEX`. Missing bundles
  fall back cleanly: procedural animals, neutral texture tints.
  index.html is now ~4.03 MB; every pushed file is under 4.5 MB.
  Character GLBs and sounds stay embedded in index.html.
- **Trees:** feathered pinnate palm fronds (rib + paired leaflets) on
  ringed, root-flared palm trunks; leafy trees get bent root-flared
  trunks, 3 branches each and displaced irregular canopy masses skinned
  with the CC0 leafy-grass photo texture. Berry bushes share the canopy
  geometry.
- **Rocks / metal ore:** displaced detail-2 boulder geometry with the CC0
  mossy-rock photo texture (ore tinted rusty metallic), 9 elongated
  crystal shards per ore node with tint variation.
- **Hemp:** fiber plants are now hemp — 5 tall stalks (1.9–2.7 m) per
  node with 4 whorls of palmate 7-leaflet serrated leaves and seed
  heads. Node type/collision/gather/respawn unchanged; prompt reads
  "Hemp plant".
- External CC0 vegetation packs (Quaternius/Kenney per
  docs/model-research.md) were not directly downloadable/decimatable in
  this environment, so v46 geometry is rebuilt procedurally and skinned
  with the existing CC0 Poly Haven photo textures; instancing and counts
  preserved (frond 134 tris, rock/canopy 180, hemp leaf 105).
- Validation: syntax OK for index module + both asset bundles, 190 IDs
  no duplicates, asset globals decode (12 JPEG textures, 4 GLBs with
  glTF magic), all loadTex names present, geometry bbox/NaN checks pass.
  No in-game screenshot (headless Chrome policy-blocked). Maa checklist:
  palm fronds feathered/drooping, canopy irregular not balls, rocks
  boulder-like, ore crystals visible, hemp leaves recognisable, v46
  label, auto-update from the fixed link.
- `BUILD_VERSION = 46`, labels v46, `version.json` 46. Push list:
  index.html, assets-animals.js, assets-textures.js,
  three.module.min.js, README.md, docs/asset-credits.md, version.json
  (each separately if a batch 413s).

## v47 — hemp cleanup + realistic axe head

- Removed the leftover old fiber-plant parts from under the hemp model:
  the yellow cattail-like seed-head instances (`fiberHeadIM`), the old
  `MAT.fiber` / `MAT.fiberHead` materials and the old `fiberIM` name are
  gone. Fiber nodes are hemp only — 5 stalks per node with 6 whorls of
  larger palmate serrated leaves (900 leaf instances), prompt
  "Gather hemp plant — SWING". Gather/collision/respawn unchanged.
- Axe head rebuilt as a tapered wedge (thick poll, thin cutting edge,
  ~0.26 m long, 0.16 m tall) in dark stone grey; forged metal tier is
  mid-grey steel, never near-white. Same wedge in the first-person
  viewmodel. Grip/orientation unchanged (edge forward through the fist).
- `BUILD_VERSION = 47`, labels v47, asset script tags `?v=47`,
  `version.json` 47.

## v48 — smoother pig/chicken models

- Maa v47 playtest: cows look nice, but the Farm Animal Pack pig/chicken
  looked blocky ("Minecraft"). The Ultimate Animated Animals pack has no
  pig/chicken, so both were replaced with rounded Polyfork models
  (CC BY 4.0, modified; credit in Help + docs/asset-credits.md):
  plump spotted pig and egg-shaped hen, vertex-coloured, rigged with
  Idle/Walk/Run plus synthesized Death (roll to side) and Attack
  (lunge/peck) clips. Keyframes resampled and attributes quantized:
  pig 1,524,340 → 432,192 B, chicken 1,184,564 → 368,936 B.
  `assets-animals.js` is now 1,946,158 B. Cow/crab unchanged.
- Natural scales: pig 0.78 (~0.86 m tall, ~1.1 m long), chicken 0.85
  (~0.55 m tall); health bars lowered to match. Chicken wander uses its
  real Walk clip (no longer a slowed Run).
- `BUILD_VERSION = 48`, labels v48, asset script tags `?v=48`,
  `version.json` 48.

## v49 — realistic hemp plants

- Maa v48 playtest: the hemp had bare sticks inside it. The plant is
  rebuilt as a bushy clump in three merged, instanced silhouette
  variants (stem/bud geometry + leaf geometry, 6 draw calls for all
  30 nodes): five curved, ribbed green stems per plant throwing side
  branches at jittered nodes, long petioles carrying dense palmate fan
  leaves of 5–9 long serrated pointed leaflets with per-leaf roll,
  pitch and droop, a canvas leaf texture (midrib, side veins,
  mottling) over vertex-colour variation, and small pale-green bud
  clusters capping stem and branch tips. Plants stand ~1.9–2.3 m tall
  with a ~1.8 m bushy spread; no bare-stick whorls remain.
- Gather/collision/respawn unchanged (same fiber node, hp, collR and
  prompt); shake/hide still work through the node parts list.
- Geometry validated in Node with the bundled Three.js: per plant
  ~2,540 stem/bud tris + ~5,080 leaf tris, bounding boxes
  ~2.2 × 2.2 × 2.1 m before instance scaling, no NaNs, colour/UV
  attributes complete; module syntax OK, 190 IDs, no duplicates.
  Silhouette previews of all three variants were rendered and
  inspected (fan leaves, branching, buds) before delivery; in-game
  screenshot still needs Maa's Pixel (headless Chrome policy-blocked).
- `BUILD_VERSION = 49`, labels v49, asset script tags `?v=49`,
  `version.json` 49.

## v50 — realistic mushroom scale

- Maa v49 playtest: the red mushrooms were giant. Patches now use
  nine smaller mushrooms with cluster variation: the tallest are
  about 0.32–0.40 m overall, younger ones about 0.18–0.34 m, with
  cap diameters roughly 0.13–0.26 m. Slight red/cream emissive
  keeps the patch readable at night without making it glow.
- Gather, collision/prompt behaviour, yield and respawn are unchanged.
- `BUILD_VERSION = 50`, labels v50, asset script tags `?v=50`,
  `version.json` 50.

## v51 — water, sky, light + realistic crab

- Ocean: 110x110 displaced plane with three crossing swell trains
  (calmer at the shore), layered-noise detail normals, Schlick
  fresnel sky reflection, turquoise sunlit shallows to deep blue,
  sun glitter sparkle + sheen path, moon glitter at night, and two
  breathing shoreline foam bands with lace noise.
- Freshwater (lake, ponds, stream) now shares a calm shader:
  depth-tinted green, fresnel, sun/moon glitter, gentle rim foam.
- Sky: three-stop gradient with horizon haze, crisp sun disc +
  golden halo, moon disc with maria mottling and silver halo,
  milky-way band with dust lanes, 1,400 coloured twinkling stars
  (denser along the band), and layered soft billboard clouds
  tinted white noon / amber dusk / blue-grey night.
- Lighting: cool moonlight directional (nights readable, never
  pitch black), brighter hemisphere floor, aerial-perspective fog
  that breathes with time of day, and a gentler exposure curve
  with a golden-hour lift.
- Crab: Grab3D red rock crab (CC0, see docs/asset-credits.md)
  replaces the Quaternius Crab Enemy; static pose with procedural
  sideways scuttle rock, hostile claw-raise tilt, attack lunge and
  death flip. ~0.46 m across, scarlet/orange natural colours.
- Auto-quality tiers also scale water/sky shader detail, cloud
  count and star draw range, on top of pixel-ratio/shadow steps.
- `BUILD_VERSION = 51`, labels v51, asset script tags `?v=51`,
  `version.json` 51.

## v52 — denser vegetation

- Maa chose denser trees, bushes and grass. Grass grows from 2,100
  single-plane tufts to 4,600 cross-plane tufts; flowers grow from
  170 floating heads to 360 stemmed flowers; new instanced ferns
  (520, arcing serrated fronds), leaf litter (850 patches, mostly
  under trees), decorative bushes (72, darker than berry bushes, no
  berries), and extra decorative palms (12) and leafy trees (10).
- Decorative trees/bushes are not gather nodes: no prompt and no
  yield, so resource balance is unchanged, but trunks and bushes
  collide (player and animals slide around them). Solid decor stays
  off the central home plateau (r<22; bushes r<15) and the
  south-beach spawn corridor, clear of gather nodes and freshwater,
  so bases and paths stay open. Grass/ferns/flowers/litter cluster
  in undergrowth near trees, hemp and berry bushes and in rings
  around the lake, ponds and stream, sparse near the plateau centre.
- Gentle always-on wind sway with travelling gusts now moves grass,
  ferns, flowers, reeds, hemp, fronds and canopies in the vertex
  shader (per-instance phase from the instance translation); the
  mushroom-trip wobble layers on top as before.
- Performance: everything is instanced (11 new draw calls, ~119k
  added triangles at full density). Shoreline reeds were converted
  from ~270 individual meshes to two instanced meshes, more than
  offsetting the new draw calls. Auto-quality tiers now also scale
  non-solid vegetation density (grass/ferns/flowers/litter counts
  x1 / x0.75 / x0.5 / x0.32; placement order is shuffled so reduced
  counts stay representative) on top of pixel-ratio, shadow, water,
  sky, cloud and star scaling. Solid decor is not density-scaled, so
  no invisible colliders appear at low tiers.
- Gather, collision radii, respawn and save format are unchanged.
- Validated: module + both asset bundles pass `node --check`, 190
  IDs with no duplicates; a Node harness running the shipped
  terrain/freshwater/placement functions placed all 4,600 grass,
  520 ferns, 360 flowers, 850 litter, 12 palms, 10 leafy trees and
  72 bushes with none in freshwater and no solid decor in the spawn
  corridor. No in-game screenshot (headless Chrome policy-blocked);
  Maa's Pixel check: grass/fern density and wind sway, undergrowth
  at the ponds/stream, decorative trees not prompting for gather,
  frame rate in the densest view, v52 label.
- `BUILD_VERSION = 52`, labels v52, asset script tags `?v=52`,
  `version.json` 52.

## v53 — no fake trees: decor trees/bushes are gather nodes

- Maa playtest (v52 screenshot): a decorative palm could not be
  chopped. Fixed by converting all v52 solid decor into real gather
  nodes instead of removing it: the 12 extra palms (hp 4) and 10
  extra leafy trees (hp 5) are wood nodes with the usual "Chop palm
  tree / tree — SWING" prompt, shake, tree-fall sound, depletion
  (whole tree hides, collision stops) and 130-200 s respawn.
- The 72 darker bushes are fiber nodes ("Gather bush — SWING",
  hp 1, +1 fiber) with a long 360 s regrow so they supplement hemp
  (still the main fiber source, hp 3) without flooding fiber.
- Balance: wood nodes 56 -> up to 78 (extra trees sit in the outer
  ring r>22, clear of base/spawn/freshwater as placed in v52);
  fiber sources 30 hemp + up to 72 one-hit bushes on a 6-minute
  regrow. Placement, visuals, instancing and save format unchanged;
  collision now comes from the nodes themselves (alive-only), so a
  felled tree/bush no longer blocks movement. `decorColliders`
  remains exported but empty; `vegetationStats.gatherTrees` /
  `gatherBushes` report placed counts.
- Validated: module + both asset bundles pass `node --check`, 190
  IDs no duplicates; no `decorColliders.push` remains. No in-game
  screenshot (headless Chrome policy-blocked); Maa's Pixel check:
  chop the beach palm from the screenshot, bush prompt/yield,
  felled tree walk-through + respawn, v53 label.
- `BUILD_VERSION = 53`, labels v53, asset script tags `?v=53`,
  `version.json` 53.

## v54 — realistic bushes (no more green rocks)

- Maa playtest: bushes looked like green rocks (they were displaced
  icospheres with the canopy texture). Berry bushes and the 72 fiber
  bushes are rebuilt as merged instanced geometry in three silhouette
  variants: 7 woody stems fork twice from the base, every fork carries
  rosettes of small pointed-oval leaves (dark inside, sunlit outside,
  leaf-vein texture), so the silhouette is an irregular leafy mass
  with visible twigs. ~3k triangles per bush, 12 instanced draw calls
  for all 92 bushes, wind sway via the vegetation wobble shader.
- Berry bushes carry 14 smaller berries in clusters on the outer leaf
  shell. Gather yield/hp, prompts, collision radii, respawn (incl.
  the 360 s fiber-bush regrow) and save format are unchanged.
- Validated: module + both asset bundles pass `node --check`, 190
  IDs no duplicates; geometry harness on the shipped `bushGeos`
  (3 variants, ~1.2k twig + ~1.75k leaf triangles each, ~1.3-1.4 m
  tall, no NaNs) and software-rendered silhouette previews inspected
  and iterated (first pass was needle-leaved). No in-game screenshot
  (headless Chrome policy-blocked); Maa's Pixel check: bushes read as
  leafy shrubs with twigs, berries visible on berry bushes, wind
  sway, frame rate, v54 label.
- `BUILD_VERSION = 54`, labels v54, asset script tags `?v=54`,
  `version.json` 54.

## v55 — realistic house, tools and stations

- Building pieces: plank texture orientation fixed per piece (wall
  boards horizontal ~9 courses/storey, floorboards along the cell,
  door boards vertical), bark-textured beams/posts, wall battens +
  diagonal brace, floor joists/fascia, rubble-stone foundation courses
  with deck joists, layered thatch roof courses with ridge roll and
  exposed rafter tails, ledge-and-brace door with iron strap hinges,
  ring handles both sides and stone threshold, window muntins, sloped
  sill, iron latch and clearcoat glass, stairs with tread nosings,
  risers, denser balusters, mid-rail and newel caps.
- Tools: shared photo-grain wood/bark, leather and rope grip wraps,
  iron/steel/brass detail materials. Axe curved haft, knob, eye collar
  and wedge; pickaxe forged eye with curved two-segment spikes; sword
  fuller, edge strips, curved guard with finials and wrapped grip;
  spear leaf-shaped knapped blade with midrib, socket lashing, grip
  wraps and iron butt spike; segmented fishing rod with cork grip,
  spool reel with wound line, crank and shrinking line guides; torch
  resin-soaked fiber head with rope bands, charred tip and embers.
  First-person viewmodels reuse the same detailed builders; grips and
  orientations unchanged from v44-v47.
- Stations: campfire ash/char bed, stone ring, teepee logs with pale
  end grain, glowing coals and a cooking tripod with hanging pot;
  quilted sleeping bag with baffles, folded lining, zipper, buckled
  straps and stuff sack; bed with turned posts/finials, spindled head
  and foot boards, slatted base, striped blanket with fold and drape;
  furnace stone courses, iron bands, chimney cap, mouth grate and
  side bellows; anvil polished face, hardy/pritchel holes, banded
  stump with roots, hammer and tongs; workbench plank top, drawer,
  pegboard with hanging saw/hammer/wrench, bench vice with screw and
  tommy bar, slatted crate and firewood stack.
- Building rules, placement, collision, support, hatch/stair logic,
  station ranges, crafting costs and save format are unchanged; all
  detail is visual geometry inside the existing footprints.
- Validated: module + both asset bundles pass `node --check`; ID and
  version-reference checks. No in-game screenshot (headless Chrome
  policy-blocked); Maa's Pixel check: plank direction on walls/floor/
  door, thatch layers and rafter tails, door hinges/ring, tool grips
  in hand, station details, frame rate in a built base, v55 label.
- `BUILD_VERSION = 55`, labels v55, asset script tags `?v=55`,
  `version.json` 55.

## v56 — plant colour variation

- Maa asked for different plants in slightly different tones so the
  landscape varies and grass, bushes and hemp are easier to tell apart.
  Each species now owns a natural tone family, with per-instance
  variation inside it (no neon; multipliers stay moderate so night and
  the mushroom trip stay readable):
  - Grass/terrain: yellow-green meadow patches, deeper green moist
    hollows and dry straw crests, driven by broad spatial noise so the
    meadow varies in patches; grass tufts follow the same patch map.
  - Fiber bushes: deep emerald to olive per bush; berry bushes warmer
    reddish-olive with ripe red-to-purple berries, so the two bush
    types separate at a glance. Twigs keep a neutral woody tint.
  - Hemp: brightest plant on the island — vivid blue-green leaves with
    lime tips and buds, clearly apart from grass and bushes.
  - Ferns dark teal; shoreline reeds olive to yellow-green in beds;
    palms blue-green crowns coherent per palm; leafy trees one crown
    family per tree (olive / yellow-green / deep green).
  - Flowers slightly richer natural accents on yellow-green stems;
    leaf litter warmer olive-brown.
- Gather, collision, respawn, density scaling and save format are
  unchanged; `vegetationStats.plantPalette` records the tone families.
- Validated: module + both asset bundles pass `node --check`; 190 IDs,
  no duplicates; geometry colour harness on hemp/bush/fern builders
  (average leaf hue hemp ~130 degrees, bush ~100, fern ~141; no NaNs).
  No in-game screenshot (headless Chrome policy-blocked); Maa's Pixel
  check: hemp pops against grass/bushes, berry vs fiber bushes, meadow
  patchiness, night/trip not neon, v56 label.
- `BUILD_VERSION = 56`, labels v56, asset script tags `?v=56`,
  `version.json` 56.

## v57 — sideways cows, missing pigs/crabs, GLB faces + hair fit

- Maa's screenshot: cows sometimes spawned and walked rolled sideways,
  no pigs or crabs were visible, face choice did nothing in character
  creation, and hairstyles left the crown bald on the GLB model.
- Sideways animals: respawn cleared `animCurrent` before playing Idle,
  so the clamped Death clip kept weight 1 and blended with Walk/Idle.
  `animalPlay` now fades/stops every other action, respawn/attach run
  `animalResetPose` (upright group + GLB root, Death stopped), and
  living animals have group roll forced to zero each frame.
- Pigs/crabs: each animal now owns a home habitat (pigs on grass near
  beach/plateau at (18,24), (-24,18), (14,30); crabs on the shoreline
  at (12,40), (-8,42) near the south spawn beach and (38,10); chickens
  and cows likewise), spawns/respawns there with height/freshwater
  validation, and wanders back if it strays over 26 m. Still 3 of each.
- Faces: the painted face texture only shows on the procedural
  fallback. On the GLB each of the 5 male + 5 female faces now changes
  iris tint, lip colour (Skin details), brow/lash darkness, plus flush
  detail meshes on the Head bone: blush, freckles, mole, scar and jaw
  shade in per-face amounts (`FACE_GLB` / `updateFaceDetail`).
- Hair: `applyLook` scaled headG to 0.84, sinking the hair shell
  inside the GLB skull (half-width 0.087, crown 0.15 above the Head
  bone) so every style read bald on top. Refit to male
  (1.10, 0.94, 1.10) / female (1.03, 0.88, 1.03) with headG at
  (0, -0.012, 0.010): ~25 mm width and ~22 mm crown clearance, applied
  in overlay registration, `applyLook` and `glbApplyLook` (first load).
- Validated: module + both asset bundles pass `node --check`; 190 IDs,
  no duplicates; Death->Idle reset harness with bundled Three.js
  (roll 1.50 -> 0.000, Death weight 0); home-zone terrain harness
  (all centres in species height range, jitter acceptance 66-100%);
  hair clearance arithmetic above. No in-game screenshot (headless
  Chrome policy-blocked); Maa's Pixel check: cows upright after
  respawn, pigs/crabs findable near beach/grass, face buttons change
  eyes/lips/blush from the front, crown covered in every hairstyle,
  v57 label.
- `BUILD_VERSION = 57`, labels v57, asset script tags `?v=57`,
  `version.json` 57.

## v58 — customization: tint-only faces, jaw beard, face zoom, drag rotate
- Maa's screenshot: the v57 face detail meshes showed as transparent
  discs beside the face and faces barely changed; beards did not show
  normally. The blush/freckle/mole/scar/jaw meshes are removed
  entirely — faces are material tints only, now stronger and wider
  apart: iris tint, lip colour, brow/lash darkness, a per-face
  skin-tone multiplier and skin roughness (all five faces per gender
  differ in every channel). No floating geometry anywhere.
- Beard refit to the GLB jaw: an arc of hair masses from sideburn to
  sideburn following the jaw line (front segments lower at the chin,
  top edge below the lips), sideburns, chin patch and two mustache
  wings above the lip. Every style has geometry now, including
  stubble (thin arc); mustache-only hides the arc, goatee keeps the
  front segments, full beard grows longer/lower.
- Picking a face or beard in customization auto-zooms the preview
  camera in close on the face (animated, ~1.12 m, aim at face height,
  sway/three-quarter angle fade out); body shape zooms back out,
  hairstyle zooms part-way. Dragging on the preview area (touch or
  mouse) orbits the character a full 360 so the back is visible;
  panel hint updated. Open/close resets orbit and zoom.
- Validated: module + both asset bundles pass `node --check`; 190
  IDs, no duplicates; beard bounds vs jaw landmarks (front z extent
  0.102, top edge below lips, side extent 0.092); face-channel
  uniqueness harness; zoom/drag arithmetic (~571 px per full turn).
  No in-game screenshot (headless Chrome policy-blocked); Maa's Pixel
  check: no discs beside the face, face buttons visibly change
  eyes/lips/brows/skin at the zoomed view, every beard style shows,
  drag rotates to the back, v58 label.
- `BUILD_VERSION = 58`, labels v58, asset script tags `?v=58`,
  `version.json` 58.

## v59 — facial structure morphs, strand hair, strand beards
- Maa's screenshot: changing face only changed skin tone, hairstyles
  read as a blocky cap, beard types needed the same treatment. The
  GLB has no morph targets (checked: 0 targets, one Head bone), so
  the 5 male + 5 female faces are now vertex deformations of the
  head region in bind pose, gaussian-weighted by landmark (jaw,
  cheekbones, brow ridge, nose width/length, lip fullness, chin,
  eye spacing; `FACE_SHAPE`/`applyFaceMorph`, applied from stored
  base positions in `glbApplyLook`, eyes/brows/lashes/lips move
  with the skin). The per-face skin-tone multiplier is reduced to
  a whisper (25%) so structure carries the face. Measured on the
  real GLB vertices: male jaw width 106-130 mm, cheek width
  171-186 mm, nose projection 173-186 mm across faces; female jaw
  98-118 mm, cheek 157-172 mm; ~1,500 head vertices move, max
  delta 9-16 mm per non-classic face.
- Hair: external CC0/CC-BY hair GLBs checked 2026-12-15 are
  1.3-2.1 MB stylized whole-head meshes (Mint CC0 library) or a
  267 MB MakeHuman pack of low-poly card hair — neither fits
  per-style on this head. All 15 styles are rebuilt procedurally
  as merged tapered locks (curved tubes, root-dark to tip-light
  vertex colour, sheen material) rooted on the scalp ellipsoid
  with a natural hairline: combed-back bun, long/waves with
  gravity bend, crop with faded sides + fringe, mohawk crest,
  ponytail, spikes base, bob, interwoven braid, helical curly
  coils, buzz stubble, pigtails, thick dreads, diagonal side
  sweep. The old shell remains only as a dark underlayer under
  crop/spikes/buzz; capsule extras retired. One draw call,
  ~6-22k triangles per style, cached per style, fitted to both
  GLB heads via the existing headG scale.
- Beards rebuilt the same way as jaw-arc strand locks, clearly
  distinct: stubble (short, semi-transparent, cheek coverage),
  short beard (neat, ~4 cm), full beard (cheek rows, ~9 cm,
  a few grey strands), mustache only (drooping wings, clean jaw),
  goatee (front arc + soul patch, clean cheeks). Hair colour
  follows the chosen hair colour; beard scale/offset follows the
  face morph (jaw width, chin, lips).
- Validated: module syntax `node --check`; geometry harness with
  bundled Three.js (all 15 hair + 6 beard styles: lock counts,
  bounds, no NaNs); morph harness on the real GLB bind-pose
  vertices (widths/projections above). No in-game screenshot
  (headless Chrome policy-blocked); Maa's Pixel check: face
  buttons visibly change jaw/cheeks/brow/nose/lips from the
  front at zoom, hairstyles read as locks not a cap from front/
  side/back (drag rotate), beard types distinct, v59 label.
- `BUILD_VERSION = 59`, labels v59, asset script tags `?v=59`,
  `version.json` 59.

## v60 — hair/beard attachment fit, black-face fix
- Maa's screenshots: hairstyles and beard floated in air, and
  changing face away from Classic turned the whole character black.
  Root cause of the black body: every GLB primitive shares one
  bind-pose position/normal attribute set (13-16 primitives, same
  vertices, different index subsets per material). The v59 morph
  ran per geometry, compounding the deformation once per primitive,
  and recomputed vertex normals per primitive -- each recompute
  zeroed the shared normals outside that primitive's index subset,
  so the last primitive (Briefs) left the whole body with zero
  normals: a black silhouette. `applyFaceMorph` now morphs each
  unique position array exactly once, sanitises the shape
  parameters, and keeps the export's smooth normals (deformation
  is at most ~16 mm). `glbApplyLook` also range-normalises every
  material colour (hue-preserving) and clamps roughness/metalness/
  opacity, so all 3,840 gender x face x skin-tone x hair-colour x
  cloth-colour combinations end finite in [0,1] (validated
  mathematically with the real THREE.Color conversions).
- Hair/beard attachment refit to measured GLB landmarks (rel. Head
  bone: male crown y0.152, half-width 0.087, back z-0.095, jaw
  x+-0.063, lips y-0.031, chin front z0.103; female crown y0.140,
  half-width 0.081, back z-0.088). Strand geometry is authored on
  the larger procedural head, and headG's GLB scale pushed roots
  18-24 mm off the skull/jaw. `updateHairBeardClumps` now applies
  a per-gender counter-fit (also to the crop/buzz/spikes shell
  underlayer and the spike group) putting the scalp ellipsoid at
  male centre (0,0.035,0.005) radii (0.089,0.117,0.100) / female
  centre (0,0.030,0.006) radii (0.083,0.110,0.090) -- crown, sides
  and back in contact -- and beard roots at jaw x+-0.065, front
  z0.102, mustache y-0.017 just above the lips. Procedural
  fallback keeps the identity transform; stubble opacity raised.
  `glbApplyLook` refreshes the fit when the GLB arrives after
  `applyLook`.
- Validated: module + both asset bundles pass `node --check`; 190
  IDs, no duplicates; colour-combination harness (3,840 combos, 0
  out of range); landmark transform harness (scalp top = crown,
  sides/back/front at skull surface, beard/mustache roots on jaw/
  lips); morph harness on real GLB vertices (all 10 faces finite,
  max delta 0-15.5 mm, moved 0 / ~1,500-1,641 vertices). No
  in-game screenshot (headless Chrome policy-blocked); Maa's Pixel
  check: every face keeps normal skin colour, hair sits on the
  crown/sides/back with no floating gap, beard/mustache touch the
  jaw/lips, v60 label, auto-update from fixed link.
- `BUILD_VERSION = 60`, labels v60, asset script tags `?v=60`,
  `version.json` 60.

## v61 — old brown hair shell removed
- Maa's screenshot: some hairstyles (Buzz in the shot) had a weird
  brown layer underneath -- the old hair shell/base mesh that stayed
  as a dark underlayer under Crop/Spikes/Buzz since v59. It is now
  removed entirely for every style: the shell mesh, its alpha-edge
  material/texture, the shell lift helper and the retired hair-back
  capsule are deleted from the code, along with every transform,
  tint and visibility reference.
- Coverage now comes from the strand clumps alone. Crop, Spikes
  base, Buzz and the Mohawk buzzed sides use more, thicker locks
  (Crop 640, Spikes base 560, Buzz 1,150, Mohawk sides 520) with
  area-uniform root distribution, so roots cover the low sides and
  back instead of clustering on the crown.
- Validated: module + both asset bundles pass `node --check`; 190
  IDs, no duplicates; no `hairCap`/`hairShellMat`/`updateHairShell`/
  `hairBack` references remain. Geometry harness with bundled
  Three.js: all 15 styles build with no NaNs, and scalp-surface
  sampling puts Crop/Mohawk/Spikes/Buzz lock coverage at
  97.8-98.6% within 4 mm of a lock surface (crown 97-100%, sides
  97-100%), so no bald gaps where the shell used to be. No in-game
  screenshot (headless Chrome policy-blocked); Maa's Pixel check:
  no brown layer under Buzz/Crop/Spikes, scalp covered from front/
  side/back, v61 label, auto-update from fixed link.
- `BUILD_VERSION = 61`, labels v61, asset script tags `?v=61`,
  `version.json` 61.

## v62 — shirt covers the torso again
- Maa's screenshot: the fiber shirt showed only as small shoulder
  caps, torso bare. Cause: the shirt body was the procedural torso
  surface (centred z=0) shrunk by the GLB overlay fit (0.94/0.86),
  putting its front at z ~0.123 while the posed GLB chest/belly
  front reaches z 0.148 (male) / 0.158 (female bust) and the back
  only -0.09 -- the front sank inside the body. The sleeves were
  attach-preserved vertical while the GLB upper arm angles down-out,
  leaving them behind as caps.
- Fix: a measured garment surface (elliptical rings with forward
  centre offset, profile from posed idle skin cross-sections of both
  GLBs) for the GLB shirt, hem band and collar at the GLB neck, no
  shrink fit. The armor cuirass (fiber/leather/metal) uses the same
  garment inflated 20 mm -- its front had the same sink -- with
  chest band/fauld refitted to the forward centre. The procedural
  fallback keeps its own shirt/cuirass; exactly one torso layer
  renders per body type (`updateGarmentLayers`, refreshed in
  `applyLook` and `glbApplyLook`). Sleeves are longer/wider and
  bone-aligned (+Y toward the elbow, span -0.06..0.26 m, cuff above
  the elbow); pauldrons/vambraces align to the arm/forearm bones the
  same way. Backpack front (z -0.115) stays behind the shirt back
  (z -0.104); hat rides headG unchanged. Save format untouched.
- Validated: module + both asset bundles pass `node --check`; 190
  IDs, no duplicates. Coverage harness against the measured posed
  envelopes (body-shape root scaling applies to garment and body
  alike): shirt min margins male side/front/back 21/16/9 mm, female
  32/6/37 mm; armor 41/36/29 mm and 52/26/57 mm. No in-game
  screenshot obtained (headless Chrome policy-blocked); Maa's Pixel
  check: shirt covers shoulders/chest/back/upper arms from front,
  side and back on male and female, armor tiers over it, backpack
  and hat still sit right, v62 label, auto-update from fixed link.
- `BUILD_VERSION = 62`, labels v62, asset script tags `?v=62`,
  `version.json` 62.

## v63 — companion pet: dog or cat, breeds, feeding, pet house
- Maa's design: a companion for the survivor, chosen and customized
  at game start (same Character panel, also from pause): species
  (dog/cat), breed, name, coat colour, size, collar colour, ears and
  tail. The pet sits beside the survivor in the customization
  preview, follows/heel-wanders/sits in game, runs to catch up, and
  teleports back if left across the island. Old saves get the
  Character panel opened once on Continue to choose a companion;
  species/breed/name/coat/size/collar/ears/tail/hunger/house all
  autosave.
- Breeds (distinct scale proportions, coat, pattern markings, ear
  and tail shape per breed, shaped in code over the base model):
  dog — German Shepherd (saddle, pointy ears), Labrador (golden,
  floppy ears, otter tail), Husky (grey mask, curled tail), Corgi
  (short legs/long body, big ears, stub tail), Dalmatian (white
  with spots); cat — Tabby (stripes), Siamese (cream with dark
  points, slim), Maine Coon (large, ear tufts, fluffy tail),
  British Shorthair (chunky grey, folded ears), Black Cat (sleek
  black). Coat/collar swatches, size and ear/tail overrides apply
  on top of the breed.
- Models: Quaternius animated Dog (https://poly.pizza/m/2kUk0QqpCg,
  Idle/Walk/Run/Idle_Eating) and Cat (https://poly.pizza/m/2f54vbV0In,
  Idle/Walk), CC0 1.0 via Poly Pizza, embedded base64 in
  assets-animals.js (296,880 + 111,948 B; source copies in
  assets/pets/, not pushed). Honest limit: no free photorealistic
  rigged dog/cat with a redistribution-safe licence exists, so
  these are smooth stylized CC0 models like the cow; sit/sleep are
  procedural poses (no sit clip in either model), and a procedural
  fallback pet shows if the bundle fails. See docs/asset-credits.md.
- Feeding: hunger bar in the status panel (pink, under ARMOR),
  decays over ~15 minutes; feed raw meat (chicken/pig/cow drops are
  the existing generic raw meat) with USE when close — eating
  animation, hearts, +45 hunger. The pet never dies; hungry
  (<25) it slows and sits often. Prompt shows feeding when close
  and hungry, without blocking drinking/cooking/hunting.
- Pet house: Craft or Build menu, 12 wood + 6 fiber + 2 leather,
  placed in front of the player (rebuild to move). Dog house with
  water bowl / cat house with scratching post and perch, cushion,
  shingled roof, paw sign. At night, when the player is near home,
  the pet returns to the house and sleeps there.
- Validated: module + both asset bundles pass `node --check`; 203
  IDs, no duplicates; bundle harness decodes all six animal GLBs
  (dog/cat byte-identical to source, clips as listed); breed table
  harness (10 distinct breeds with distinct scale/coat/pattern/
  ears/tail). No in-game screenshot obtained (headless Chrome
  policy-blocked); Maa's Pixel check: companion choice + breed
  looks in customization, pet follows/sits/runs, feeding prompt and
  hearts, hunger bar, dog/cat house build and night sleep, old-save
  companion prompt, v63 label, auto-update from fixed link.
- `BUILD_VERSION = 63`, labels v63, asset script tags `?v=63`,
  `version.json` 63.

## v64 — companion coat fix (overlay meshes removed)
- Maa's v63 screenshots showed the breed overlay meshes (saddle/mask/
  stripes/ears/tail/collar) as giant detached discs: the sit pitch
  rotated the GLB but not the overlay, and the patches were far
  larger than the model. All overlay helper meshes are deleted, along
  with the collar/ears/tail customization rows (old saves keep those
  fields, unused). The only non-model piece left is the name label.
- Breeds now differ by modest model proportions (scale 0.78–1.14,
  size Small/Medium/Large 0.88/1/1.12) and a coat pattern painted as
  vertex colours flush on the model surface (`petPatternMix` over
  bind-pose head→tail / feet→top coordinates): saddle, chest, mask,
  spots, stripes, points, solid. The dog's atlas texture stays under
  the vertex colours for eyes/nose/tongue; the cat's own ear material
  is tinted and its eye materials are untouched. The procedural
  fallback takes the same two-tone coat on its built-in parts.
- The pet stays upright in every state: sit/sleep pitch and roll are
  removed (idle pose + stillness instead). Cat model scale 0.30 →
  0.24 (about 0.46 m tall) so it reads as a cat beside the dog.
- Customization preview: the pet stands screen-left of the survivor
  (clear of the right-side panel), snapped to the first candidate
  spot clear of trunks/rocks/bushes instead of walking through them;
  picking a companion option zooms the camera back out to frame both.
  The name label sits above the pet at constant size.
- Validated: module + both asset bundles pass `node --check`; 200
  IDs, no duplicates; no `pet.overlay`/ear/tail/collar code remains.
  Breed harness on the real GLB vertices (dog 3,002, cat 834): all
  10 breeds' pattern mixes finite in [0,1] with distinct coverage
  (saddle 25%, spots 8%, stripes 18% of vertices over half mix;
  solid black 0%), scales within 0.78–1.14. Software-rendered side
  views of all 10 breeds inspected (bind pose) — patterns lie on the
  surface, no detached pieces. No in-game screenshot obtained
  (headless Chrome policy-blocked); Maa's Pixel check: every breed in
  customization upright beside the survivor with name above, no
  discs/saddle/tongue pieces floating, coat patterns on the body,
  follow/sit/sleep upright in game, v64 label, auto-update from the
  fixed link.
- `BUILD_VERSION = 64`, labels v64, asset script tags `?v=64`,
  `version.json` 64.

## v65 — companion visible in customization preview
- Maa's v64 screenshot showed no pet at all in customization. Root
  cause: `updatePet` only ran inside animate's `started && !paused`
  block, so on a new game (`started=false`, customization opens
  before play) the preview placement never ran and the pet stayed at
  its spawn offset, off-camera.
- Preview placement is now `placePetPreview()`, callable on its own:
  `openLook`, `rebuildPet`, GLB attach and animate's preview path all
  call it, independent of `started`/`paused`. The pet stands
  screen-left of the survivor (1.05 m left, 0.55 m toward the camera,
  first candidate clear of trunks/rocks/bushes and out of the sea),
  snapped exactly onto `groundHeightAt` (no smoothing lag that could
  sink it), facing the preview camera, group/model/label forced
  visible, name label above it. While customization is open before
  start or paused, animate keeps it placed and idling (GLB mixer or
  fallback tail). Preview camera distance 4.3 → 4.9 m (narrow
  6.0 → 6.4) so survivor + pet frame left of the panel.
- Closing customization sets the pet to follow mode, so gameplay
  starts with it at the player's heel as before.
- Validated: module + both asset bundles pass `node --check`; 200
  IDs, no duplicates; version refs all v65. Projection harness
  (fov 55, dist 4.9): pet screen-x 0.15–0.32 across 800×360 to
  2400×1080, always left of the panel start; on a Pixel-class
  915×412 viewport player x≈0.29, pet x≈0.19, panel starts ≈0.56.
  All 10 breeds' heights 0.38–0.87 m across sizes, name label
  0.22 m above the head. No in-game screenshot obtained (headless
  Chrome policy-blocked); Maa's Pixel check: pet visible beside the
  survivor in customization on a new game and from pause, on the
  ground with name above, every breed, follow after Done, v65 label.
- `BUILD_VERSION = 65`, labels v65, asset script tags `?v=65`,
  `version.json` 65.

## v66 — smooth companion dog/cat models
- Maa's v65 screenshot: the Quaternius companion dog read as a
  blocky "Minecraft" model. Dog and cat are replaced with the
  rounded Polyfork models (same family as the v48 pig/chicken):
  Dog by Polyfork (https://polyfork.dev/asset/dog-base) and Cat by
  Polyfork (https://polyfork.dev/asset/cat-option-b-base), CC BY 4.0,
  modified (welded, smooth normals, keyframe resample ~120 -> ~15 fps,
  attribute quantization). Rigged Idle/Walk/Run; raw 1,386,132 /
  1,536,956 B -> optimized 146,860 / 177,252 B, shipped base64 in
  assets-animals.js, source copies in assets/pets/ (not pushed).
- Breeds keep their names and differ by modest proportions plus the
  coat pattern painted as vertex colours on the new surface
  (head-to-tail / feet-to-back coordinates); the models' own
  eye/nose/tongue detail colours are preserved, and breed switches
  recompute from the stashed original colours. Dog ~0.72 m high,
  cat ~0.37 m at medium size. The rounded procedural fallback now
  only shows if the GLB bundle actually fails to load.
- `BUILD_VERSION = 66`, labels v66, asset script tags `?v=66`,
  `version.json` 66.

## v67 — Buddy fights beside you
- Maa's design: the companion now has a purpose beyond trotting
  along. When the player hits an animal (and it survives), or a
  hostile animal closes in / lands a hit on the player (mushroom
  trip), the pet aggros that same animal: bark (dog) or meow-hiss
  (cat, procedural WebAudio — no pet samples shipped), a throttled
  "rushes to help you" toast, a fast chase (6.9 / 6.3 m/s, hunger
  only slows it to 82%), and periodic lunge attacks in reach —
  dog bite 2 damage every 0.98 s, cat scratch 1 damage every
  0.78 s — with a forward lunge overlay, hit flash, knockback,
  health bar and loot on the kill, exactly like a player hit.
  A merely threatening animal does not steal the target mid-fight;
  the animal the player just hit, or that just hit the player,
  does. Combat ends on target death, a 9 s timer (refreshed by
  landed bites), the target straying >55 m from the player, or
  player death; the pet then returns to follow/wander/sit and the
  night house routine. Feeding and hunger are unchanged.
- No separate pet health, per Maa: there is no pet hp field,
  animals never target or damage the companion, and the combat
  target is always one object from the animals list, so friendly
  fire is impossible. The pet falls only in `die()` — lying on
  its side beside the corpse with its name label showing, kept
  there by animate's death block (also covers a loaded dead
  save) — and `revivePet()` wakes it upright beside the player
  in follow mode on respawn, hunger untouched.
- Help text updated to match. Validated: module + both asset
  bundles pass `node --check`; 200 IDs, no duplicates; static
  harness confirms v67 labels/tags/`version.json`, all three
  aggro paths (playerHit / threat / attackedPlayer), dog/cat
  damage + cooldown constants, no `pet.hp`/`pet.health` anywhere,
  die/respawn/death-animate hooks and `__game` exports
  (`petAggro`, `clearPetCombat`, `petHitAnimal`,
  `petDieWithPlayer`, `revivePet`). No in-game screenshot
  obtained (headless Chrome policy-blocked); Maa's Pixel check:
  hit a pig/cow and watch Buddy rush in and bite it down, trip
  hostility defence, bark/meow, return to heel after the kill,
  pet lying beside the corpse on death and reviving on respawn,
  v67 label, auto-update from the fixed link.
- `BUILD_VERSION = 67`, labels v67, asset script tags `?v=67`,
  `version.json` 67.

## v68 — companion actually joins the fight
- Maa playtest v67: she hit a pig and her cat just sat there. Root
  causes found in the v67 aggro path: `petAggro` refused outright
  while `lookPreview` was set, and a stale preview flag (panel closed
  without `closeLook`) pinned the pet in preview idle forever; aggro
  also fired only in the survive-branch at the end of `hitAnimal`,
  with no fallback if that hook was missed, and the cat's chase
  (6.3 m/s, small reach) was marginal against a fleeing pig.
- Fix, dog and cat alike: `hitAnimal` stamps `lastPlayerHitAt` and
  aggros the pet before damage lands (cleared if the hit kills);
  an animal that hits the player stamps `lastAttackedPlayerAt`;
  `updatePet` scans every frame for a recently-hit / recently-
  attacking / hostile-near animal and aggros it even if a hook was
  missed; a stale `lookPreview` with the panel actually closed
  self-clears in both `petAggro` and `updatePet`; combat chase is
  faster (dog 7.6, cat 7.4 m/s, hunger floor 90%), reach wider,
  attack cooldown starts at zero on a new target, combat timer
  12 s, and a pet more than 25 m away (e.g. asleep at its house)
  is brought to the player's side instead of watching.
- Invariants unchanged: no pet health, animals never target the
  pet, it falls only when the player dies and revives on respawn,
  save format untouched.
- Validated: module + both bundles `node --check`; 200 IDs, no
  duplicates; harness extracting the real `hitAnimal`/`petAggro`/
  `updatePet`/`petHitAnimal` code — dog and cat × pig/cow/chicken/
  crab × playerHit / attackedPlayer / stalePreview / scanOnly
  (32 cases, pet sitting 4 m behind, animal fleeing at full flee
  speed): pet deals first damage in 0.78–1.37 s in every case.
  No in-game screenshot obtained (headless Chrome policy-blocked);
  Maa's Pixel check: hit a pig with the cat out and watch her rush
  in and scratch, same with the dog, v68 label.
- `BUILD_VERSION = 68`, labels v68, asset script tags `?v=68`,
  `version.json` 68.

## v69 — dreads cover the scalp, continuous mustache, full hair/beard matrix
- Maa screenshot: Dreads left the crown bald (locks only at the
  sides) and the mustache sat only at the mouth corners. Root
  causes: crown dread locks used a straight down-flow that dived
  through the skull, front-hairline roots were mostly skipped, and
  every mustache strand swept outward to the corners.
- Dreads rebuilt ring-rooted over the whole scalp (top, front
  hairline, sides, back): each thick lock travels out over the
  scalp surface first, then hangs outside the head; front locks
  sweep to the temples so the face stays clear. No shell underlayer.
- Mustache rebuilt as one continuous band above the upper lip,
  centre included, in every beard style; strands hang mostly down
  with a slight outward drift and the corners droop a little longer.
- Full matrix pass (all 15 hairstyles, male + female transforms,
  all 5 beard styles): locks can no longer dive through the skull
  (minimum outward component), root distribution is area-uniform so
  sides/back/nape are covered, and crop/mohawk/spikes fades extend
  lower instead of leaving bald patches. Bald remains bald by design;
  female beard stays hidden as before.
- Invariants: save format and look indices unchanged, pet combat
  (v68) untouched.
- Validated with a geometry harness on the real lock code: scalp
  coverage (visible vertices within 20 mm of sampled scalp points)
  96–100% top/side/low/back/front for every non-bald style, Dreads
  100% in every region (max gap 15 mm); mustache band centre gap
  ≤3 mm in all beard styles; software point-render front/side/back
  inspected. No in-game screenshot obtained (headless Chrome
  policy-blocked); Maa's Pixel check: Dreads + Mustache front/side/
  back, cycle all hairstyles on male and female, all beard types,
  v69 label.
- `BUILD_VERSION = 69`, labels v69, asset script tags `?v=69`,
  `version.json` 69.

## v70 — feeding Buddy works when the prompt says so
- Maa screenshot: prompt said "Feed Buddy raw meat (77) — USE" with
  raw meat in the hotbar, but USE only answered "No berries". Root
  cause: split thresholds — the prompt offered feeding below hunger
  80, `doUse` only fed below 72, so at 77–78 USE fell through to
  eating berries.
- One shared condition now (`canFeedPetNow`, `PET_FEED_DIST = 3.4`,
  `PET_FEED_HUNGER = 90`) drives both the prompt and USE, and feeding
  has priority over door/loot/cooking/berry prompts whenever the feed
  prompt shows. Raw meat counts from hotbar, backpack or overflow
  (`state.inv` is the total) and the selected slot does not matter.
  Hungry pet with no raw meat gives a clear hunt message instead of
  the berry toast; a full pet (hunger ≥ 90) shows no feed prompt.
- Invariants: save format untouched, pet combat (v68) untouched,
  no pet health.
- Validated: module + both bundles `node --check`; 200 IDs, no
  duplicates; harness extracting the real `doUse`/`canFeedPetNow`/
  `feedPet`/`doEat` — dog and cat × selected wood/meat/empty ×
  hunger 77/78/89 with berry bush, door, loot and campfire all in
  range: meat decrements, hunger +45, hearts burst, eat mode, berries
  untouched (18/18); meat-only-in-backpack feeds; no-meat message;
  full/far pet not fed. 23/23 pass. No in-game screenshot obtained
  (headless Chrome policy-blocked); Maa's Pixel check: stand by Buddy
  with raw meat anywhere and press USE, v70 label.
- `BUILD_VERSION = 70`, labels v70, asset script tags `?v=70`,
  `version.json` 70.

## v71 — building ghost arrows follow the screen, calmer placement
- Maa: the arrow pad moved the ghost in the wrong directions and
  placement control was too sensitive. Root cause: arrows nudged on
  fixed world axes (left = -X, up = -Z), which only matches the screen
  at one camera angle.
- Arrows are now screen-relative (`buildNudgeDelta`/`nudgeBuildScreen`):
  up = away from camera, down = toward, left/right = screen left/right
  at any camera yaw. The desired step is snapped to the grid (dominant
  axis, both axes near diagonals), so one tap is exactly one cell.
  Keyboard arrows use the same mapping.
- Calmer ghost: aim point low-pass filtered (0.20 s), snap hysteresis
  widened 0.38 -> 0.85 m past the boundary, and a neighbouring cell
  must stay candidate 0.16 s before the ghost moves. Boundary jitter
  no longer flickers the ghost; deliberate walking still carries it.
- Arrow pad hold: tap = one cell, hold repeats after 0.45 s then every
  0.24 s (pointer events, click suppressed so no double-fire);
  keyboard auto-repeat throttled to the same 0.24 s.
- Invariants: character movement speed unchanged (walk 4.9 m/s,
  sprint 7.6 m/s), save/base untouched, build bar still a bottom
  strip, pet untouched.
- Validated: module + both bundles `node --check`; harness extracting
  the real `buildTargetCell`/`nudgeBuild`/`buildNudgeDelta` code —
  8 camera yaws (0/45/.../315) x 4 arrows: step always has a strong
  component in the arrow's screen direction, exactly one cell;
  cardinal yaws match the expected world steps; tap moves exactly one
  cell; simulated boundary jitter (aim oscillating across the cell
  edge for 2 s) never moves the ghost, settling just past the edge
  holds, deliberate move past hysteresis follows within 1 s, no
  flicker back; 120/120 pass, no duplicate IDs. No in-game screenshot
  obtained (headless Chrome policy-blocked); Maa's Pixel check: face
  four directions, tap each arrow, hold an arrow, walk the ghost
  across a boundary, v71 label.
- `BUILD_VERSION = 71`, labels v71, asset script tags `?v=71`,
  `version.json` 71.

## v72 — slower build ghost (2026-12-17)
- Maa: v71 arrows/ghost a bit better but still moved a little too fast.
- Placement slowed noticeably: aim low-pass 0.20 -> 0.34 s, snap
  hysteresis 0.85 -> 1.05 m past the boundary, candidate dwell
  0.16 -> 0.28 s, and walking-driven cell changes rate-limited to
  one per 0.35 s. Arrow hold: initial delay 0.45 -> 0.65 s, repeat
  0.24 -> 0.40 s (keyboard auto-repeat likewise); tap still exactly
  one cell, screen-relative directions unchanged.
- Character speed unchanged (walk 4.9 m/s, sprint 7.6 m/s); save/base
  untouched.
- Validated: module + both bundles `node --check`, 200 IDs no dupes;
  harness on real `buildTargetCell`: boundary oscillation (+-0.6 m
  and +-1.0 m, 2 Hz, 3 s) never flickers; deliberate walk at
  4.9 m/s transitions every ~0.61 s (5 cells in 4 s, first at
  1.12 s); settling past hysteresis arrives in 0.83 s; hold 2 s =
  5 steps (v71: 7). 11/11 pass. No in-game screenshot obtained
  (headless Chrome policy-blocked); Maa Pixel check: walk ghost
  across boundary, tap/hold arrows, v72 label.
- `BUILD_VERSION = 72`, labels v72, asset tags `?v=72`,
  `version.json` 72.

## v73 — indoor third-person camera (2026-12-17)
- Maa: building good, but inside the house he could not see himself;
  walls filled the screen. Causes: the camera boom only tested walls
  in 2D at feet height (roof/floor slabs never shortened it), its
  1.4 m minimum distance pushed the camera through/behind the wall
  of a 1x1 house or when standing near a wall, and the smoothed
  camera lerped through walls.
- Fix: 3D boom segment test against wall/window/door/floor/roof/
  foundation boxes (open doorway, window glass and stair hatch do
  not block). With room to spare the camera pulls in front of the
  obstruction; in a tight interior (hit closer than 2.3 m) it stays
  back at 2.7-4.3 m and the obstructing pieces fade to 16% opacity
  (shadows off) until they stop blocking, so the survivor stays
  visible in the centre. Fading also runs from the camera's actual
  lerping position, so passing through a wall never fills the
  screen; a wall behind the camera inside a larger house stays
  solid. First person and the customization preview restore all
  pieces unchanged. Save/base/build v72 untouched.
- Validated: module + both bundles `node --check`, 200 IDs no
  dupes, no `?v=72` tags; harness on the real camera code 23/23:
  1x1 centre (hit 1.38 m, dist 3.08 m, south wall faded, others
  solid), standing near a wall, 3x3 house pull-in with no fade,
  wall transit fade/restore, outside empty full 7.6 m boom, outside
  wall pull-in, tree boom still shortens, multi-storey floor faded
  from above and upper-storey roof handled, open doorway/window
  pass without fading, closed door fades, camera inside a wall
  faded, first-person restore of material/shadow, and all 8 camera
  yaws in a 1x1 house with every blocker faded. No in-game
  screenshot obtained (headless Chrome policy-blocked); Maa Pixel
  check: stand inside the house and turn the camera all the way
  round, check 1x1 and larger rooms, doorway, upstairs, outside,
  first person, v73 label.
- `BUILD_VERSION = 73`, labels v73, asset tags `?v=73`,
  `version.json` 73.

## v74 — second-floor landing (2026-12-17)
- Maa: jumping from the stairs onto the second-storey floor fell
  through it. Cause: the landing check queried the ground with
  `maxY = newY + 0.05` after integrating the fall, so any fall step
  over 0.05 m (jump landing vy ~ -5.4 m/s, dt up to 0.05 s -> up to
  0.27 m/frame) overshot the slab top, the slab was excluded as
  above maxY, and the fall continued through the floor. Support was
  also sampled only at the exact centre point, so a slab edge or the
  0.5 m side strip beside a stair hatch dropped the player as soon
  as his centre crossed the opening.
- Fix: swept landing — the ground is queried from the previous
  frame's feet height (plus the same 0.65 m step-up allowance
  grounded walking uses, so jumping from the stairs with feet just
  below the floor top steps up instead of slipping over the slab
  edge and falling inside the house); rising never lands, so
  jumping up through the hatch is unaffected. Player support is
  sampled under the feet (centre + ring at 0.28 m, inside
  PLAYER_R 0.36): floor/roof edges and hatch side strips carry the
  player while part of the body is over them, while the 2.0 m hatch
  middle still lets him fall through onto the stairs. Pet, animals
  and placement keep the plain centre-point ground query. Save,
  base and the v73 indoor camera untouched.
- Validated: module + both bundles `node --check`, 200 IDs no
  dupes, no `?v=73` tags; harness extracting the real
  `groundHeightAt`/`playerGroundHeightAt`/`inOpening`/
  `resolveBuildingCollisions` code, 133/133: big single fall step
  onto a floor (the old query demonstrably missed it), stairs jumps
  forward/sideways/in place at dt 1/60, 1/30 and 0.05, speeds
  2/4.9/7.6 m/s, three start heights; drop/jump/walk on floors
  level 1-9 and on a roof; 24 m fall onto a floor; hatch side
  strips stand and jump-land, hatch middle falls to the ramp,
  walking into the hatch descends the stairs, walking up the
  stairs reaches the floor; slab edge 0.2 m beyond stands, 0.4 m
  beyond falls, sprint off the edge falls, jump landing at the
  edge; low jump into a slab edge is blocked, not through it;
  terrain and foundation jump/walk unchanged. No in-game
  screenshot obtained (headless Chrome policy-blocked); Maa Pixel
  check: jump from the stairs onto the second floor, jump in place
  upstairs and on the roof, walk over the hatch edge, v74 label.
- `BUILD_VERSION = 74`, labels v74, asset tags `?v=74`,
  `version.json` 74.

## v75 — floor needs one support wall (2026-12-17)
- Maa: building a floor should not need two support walls, one is
  enough. `supportBaseY('floor')` now returns the base height from
  the first wall/window/door edge below any side of the cell; the
  old rule (two walls, or one wall plus a neighbouring floor) is
  gone. No wall below still means unsupported, even next to another
  floor, so floors cannot cantilever into the air cell by cell; the
  same single wall carries a floor on either side of its edge.
- Ghost/placement share the same `validatePlacement` path, so the
  ghost turns green on one wall; the blocked reason now reads
  "Needs one wall below". Floor cost unchanged (8 wood). Roofs keep
  the two-wall rule (Maa asked about floors only). Demolish follows
  automatically through `canDemolish`: the sole wall under a floor
  cannot be removed, one of two corner walls can, and old bases
  with redundant walls load and demolish as before. Multi-storey
  chains, stairs and the hatch floor above them work on single
  walls. Save format untouched.
- Validated: module + both bundles `node --check`, 200 IDs no
  dupes, no `?v=74` tags; harness extracting the real
  `buildKey`/`pieceAt`/`edgePiece`/`surfacePiece`/`supportBaseY`/
  `canDemolish` code, 29/29: zero walls and foundation-only
  invalid, one wall on each of the four edges valid, single
  window/door counts, same wall supports floors on both sides,
  adjacent-floor-only cantilever invalid, corner two walls with
  demolish-one allowed and demolish-last blocked, sole-wall
  demolish blocked, multi-storey L1/L2 single-wall chain with
  demolish blocked at both levels, stairs + hatch floor on one
  wall, roof still needs two walls, old four-wall base unchanged.
  No in-game screenshot obtained (headless Chrome policy-blocked);
  Maa Pixel check: build one wall, place a floor on it (ghost
  green), try a floor with no wall below, v75 label.
- `BUILD_VERSION = 75`, labels v75, asset tags `?v=75`,
  `version.json` 75.

## v76 — fiber pants actually on the legs (2026-12-17)
- Maa's screenshot: fiber pants were thin red strips on bare legs.
  Root cause: the trouser leg tubes (and armor leg guards) were
  attach()-preserved at the procedural leg position while the GLB
  Idle clip was still near the splayed bind pose; when the clip
  brought the legs together, the tubes rotated into the thighs and
  shins and only a strip protruded.
- Fix: trouser thighs/shins and armor cuisses/greaves/knee cops are
  bone-aligned in `glbRegisterOverlays` (like the v62 sleeves),
  flipped so the wide hip end sits at the joint, centres offset to
  the measured skin centre in bone space (mirrored per side), and
  sized from the GLB skin cross-sections of both genders (thigh
  radius up to ~0.088, calf ~0.060, plus centre offset): elliptical
  trouser tubes (thigh 0.120→0.083, shin 0.089→0.053, ankle cuff),
  armor guards one size over them, measured seat/waistband with no
  shrink fit, seat top under the shirt hem, armor fauld widened to
  clear the seat front/back, and the GLB loincloth/briefs layer
  hides while pants are worn (no old layer over or under).
- Other clothing checked: shirt garment/sleeves already measured
  and bone-aligned (v62), armor cuirass measured garment inflated
  over the shirt, helmet on the head bone, backpack behind the
  torso clear of the seat; procedural fallback keeps the same
  trouser/armor meshes on its own legs.
- Validated: module + both bundles `node --check`, 200 IDs no
  dupes, no `?v=75` tags; coverage harness on the real GLB skin
  vertices in bone space, 16/16 PASS (male/female × left/right ×
  thigh/shin × pants/armor, min margin 7.0 mm pants, 18.2 mm
  armor); software silhouette render of the trouser tubes
  front/side reviewed. No in-game screenshot obtained (headless
  Chrome policy-blocked); Maa Pixel check: pants front/side/back
  standing, walking, running and jumping, both genders, with
  shirt, each armor tier and backpack, v76 label.
- `BUILD_VERSION = 76`, labels v76, asset tags `?v=76`,
  `version.json` 76.

## v77 — fiber clothes count as armor (2026-12-17)

- Maa wore the full fiber outfit and the HUD still showed ARMOR 0:
  `armorValue()` only counted the separate armor set, while the
  fiber shirt/pants/hat only gave warmth.
- Fix: fiber clothes give armor — shirt +2, pants +2, hat +1 — so
  partial outfits show 1-4 and the full fiber outfit is armor 5,
  matching the fiber armor set. Clothes and an armor set do not
  stack; HUD and attack-damage reduction use whichever is higher,
  so leather stays armor 12 (-24%) and metal armor 20 (-40%),
  full fiber outfit -10%.
- Crafting any clothing piece or armor set toasts the new total
  armor and damage reduction, and `refreshHUD()` updates the ARMOR
  bar immediately; save/load already persisted `clothes` + `armor`,
  so existing saves show the correct value on load with no migration.
- Recipe cards and Help now state the per-piece armor values and
  the no-stacking rule.
- Validated: module + both bundles `node --check`, 200 IDs no
  dupes, no `?v=76` tags; harness on the real
  `CLOTHING_ARMOR`/`armorValue`/`reducedAttackDamage` code 18/18
  PASS (none/shirt/pants/hat/partials/full outfit, each tier alone
  and over full clothes, damage 100 -> 90/76/60, save/load
  roundtrip). No in-game screenshot obtained (headless Chrome
  policy-blocked); Maa Pixel check: ARMOR shows 5 in the full fiber
  outfit, partial pieces add up, leather/metal show 12/20, v77 label.
- `BUILD_VERSION = 77`, labels v77, asset tags `?v=77`,
  `version.json` 77.

## v78 — night stalkers + longer day (2026-12-17)

- Maa chose night stalkers, then asked for a longer day so there is
  time to build a base before night. Exact timings: the cycle is
  now **15 minutes = 11 min daylight + 4 min night** (was 10 min =
  6.5 + 3.5). Sunset is still 19:00 and dawn 06:00 on the clock;
  a fresh game starts in the morning with roughly 10 minutes of
  daylight left. Survival rates are per real second and unchanged
  (hunger 100/460 s, thirst 100/340 s, pet hunger 100/900 s), so
  nothing drains faster — there is simply more daylight to work in.
- Night stalkers (Godot design): a **30-second dusk warning** with
  the hunter count, then stalkers spawn in a ring 22-31 m from the
  player after sunset — **2 on the first night, 3 on later
  nights** — and hunt all night. **12 HP, 8 damage before armor**
  (armor cuts it as usual: fiber 7.2, leather 6.08, metal 4.8),
  drops **2 raw meat + 1 leather + 1 fat**. They flee at dawn and
  despawn; corpses dissolve and never respawn by day. A HUNTERS
  row in the status panel shows the count at dusk/night.
- Protection: staying within **6 m of a campfire** or a **smelting
  furnace** (idle furnace does not count), or inside a **house with
  the door closed** (enclosed slab region, ceiling overhead, closed
  door on the boundary; multi-cell houses work, open door / missing
  wall / no ceiling do not), makes stalkers pace and circle outside
  the safe radius instead of attacking. Step out and the hunt
  resumes. Walls/closed doors also block their attacks via the
  existing building collision + line-block checks, and a player
  elevated on a floor/roof cannot be hit from below.
- Buddy fights stalkers like any animal: aggro when the player hits
  one, when one hits the player, or when one closes in hostile;
  dog bite 2 / cat scratch 1, no pet health, dies only with the
  player. Stalkers live in the `animals` array, so swing targeting,
  sword/spear auto-switch, health bars, loot and collision apply;
  unlike prey they do not flee when hit.
- Model/sound: original procedural shadow figure (2.41 m tall,
  hunched torso, long clawed arms, digitigrade legs, swept horns,
  glowing red emissive eyes flush in the face, low-segment smooth
  capsules/spheres, ~4.9k tris, no external asset). Growl/hiss and
  death sounds are procedural WebAudio, no samples. See
  docs/asset-credits.md.
- Save: `stalkerNight` / `stalkerWarned` / `stalkerLeft` persist.
  Reloading mid-night re-spawns only the stalkers still alive;
  a killed pack is not resurrected and the pack never duplicates.
  Old saves default to no stalkers spawned yet, so loading an old
  save at night starts that night's hunt normally.
- Validated: module + both bundles `node --check`, 203 IDs no
  dupes, no `?v=77` tags; harness extracting the real
  `stalkerCountForDay`/`updateStalkers`/`playerInClosedHouse`/
  `stalkerProtection`/`updateAnimals`/`hitAnimal`/`petHitAnimal`/
  `killAnimal`/`reducedAttackDamage` code, 49/49 PASS (timings,
  warning once, spawn 2/3, no duplicate, reload survivors only,
  spawn ring, fire/furnace/house protection incl. open-door and
  multi-cell cases, chase, 8-dmg attack + armor table, Buddy aggro
  + bite/scratch, dawn flee/despawn, dead no-respawn, loot 2/1/1
  once, save/load fields); model bounds measured with real Three.js
  geometry (1.41 x 2.41 x 1.25 m, eyes front at z 0.51, emissive
  ff2a1e). No in-game screenshot obtained (headless Chrome
  policy-blocked); Maa Pixel check: dusk warning + HUNTERS row,
  stalkers' look/eyes at night, campfire and closed-door safety,
  Buddy helping, dawn flight, longer day feel, v78 label.
- `BUILD_VERSION = 78`, labels v78, asset tags `?v=78`,
  `version.json` 78.

## v79 — pet house placement like other buildings (2026-12-17)

- Maa's screenshot showed Buddy's house indoors beside the stairs
  and Maa asked for it to be placeable like the other buildings.
  The Craft/Build **Dog House / Cat House** button no longer drops
  the house instantly in front of the player; it opens the same
  build flow as building pieces: translucent ghost preview (green =
  valid, red = invalid with the reason on the build bar),
  screen-relative arrow pad, **Rotate**, **Level +/-**,
  **Place / Cancel**. Because the house is only ~1.4 m wide and is
  kept indoors, it aims on a **0.5 m sub-grid** (one arrow tap =
  0.5 m, up to 6 m offset) with the same calm aim as v71/v72
  (low-pass, snap hysteresis, candidate dwell, rate-limited cell
  changes); character movement/sprint stay normal. The doorway
  starts facing the player; Rotate turns it in 90-degree steps.
- Placement surfaces: dry, gentle terrain outdoors; a foundation
  deck indoors at level 0; an upper **floor** slab at level 1-9
  (adjacent floors with the same base height are fine). The whole
  footprint — including the dog's water bowl / cat's scratching
  post and roof overhang — must be supported: partial foundation,
  stair opening under any part, freshwater/stream/sea, steep
  ground, walls/windows/doors and stairs on that storey, campfire,
  furnace, anvil, workbench, bed, sleeping bag, gather nodes, and
  the player standing in the footprint are all invalid with a
  reason. Roof-top placement is not offered (Level aims at floors).
- Cost is unchanged (**12 wood + 6 fiber + 2 leather**) for building
  and for moving; it is charged only on a valid Place. Cancel and
  invalid Place charge nothing and leave an existing house exactly
  where it was. After Place the build bar closes (one house only,
  so Place cannot charge twice). The **Demolish** tool now also
  targets the pet house (nearest of building piece vs pet house to
  the aim point wins), highlights its footprint, and refunds half
  (**6 wood + 3 fiber + 1 leather**); the pet then has no house
  until a new one is placed.
- Save/migration: the house keeps its existing save slot
  `state.pet.house = [x, z, yaw, y]`; a valid existing house is
  preserved exactly (no re-snap to the new grid), old 2-value
  houses still load, and only corrupt values are dropped. Species
  switch still rebuilds the house in place. The pet still returns
  to the house centre to sleep at night, now settling onto the
  saved house Y when the house is on an upper floor. The placed
  house also collides with the player (Y-aware, so another floor
  does not collide through the slab); the pet itself is not blocked
  from entering to sleep.
- Ghost and real house share one mesh builder
  (`makePetHouseMesh`), so the preview is exactly the placed object
  with materials swapped green/red — no second/old layer.
- Validated: module + both bundles `node --check`, duplicate-ID
  check clean, no `?v=78` tags; harness extracting the real
  `petHouseBounds`/`petHouseSupport`/`validatePetHousePlacement`/
  `petHouseTargetPos`/`buildNudgeDelta`/`nudgeBuild`/`rotateBuild`/
  `levelBuild`/`nearestPetHouseToDemolish`/`sanitizePet`/
  `removePetHouse` code, 45/45 PASS (outdoors flat, sea/fresh/
  stream/steep invalid, foundation indoors, partial foundation
  invalid, upper floor, stair opening invalid, wall/stairs/prop/
  node/player overlap invalid, cost, move onto own spot, level
  bounds, rotate footprint swap, cat bounds, doorway facing,
  arrows screen-relative at 8 camera yaws, 0.5 m tap, offset clamp,
  calm aim, demolish candidate, save preservation, half refund);
  16 static flow checks (buttons open ghost, no instant placement,
  shared mesh builder, revalidate + single charge on Place, cancel
  removes ghost, demolish branch, load restores house, sleep Y,
  Y-aware collision, version refs). No in-game screenshot obtained
  (headless Chrome policy-blocked); Maa Pixel check: ghost indoors
  and outdoors, arrows/Rotate/Level, red/green reasons, Place and
  Cancel, moving the existing house, demolish refund, Buddy
  sleeping in the placed house, v79 label.
- `BUILD_VERSION = 79`, labels v79, asset tags `?v=79`,
  `version.json` 79.

## v80 — stone-pillar foundations + deeper river (2026-12-17)
- Maa's screenshot: a foundation beside his house on the stream bank was
  refused with "Ground too steep here". Foundations may now stand on
  steep ground, across the stream, on a pond/lake edge or as a short
  pier over the shore: the level deck is carried by four open stone
  corner pillars (footing, rubble courses, capital, timber ring beams)
  measured down to the ground or riverbed at each corner, so the river
  flows between them and the player, animals and Buddy can pass
  underneath (pillar columns collide with a tangential slide; the deck
  is walkable; camera bounds shrink to the deck band). Flat dry
  foundations keep the old solid stone skirt unchanged. Cost unchanged
  (6 wood + 4 stone); demolish/refund and load-bearing rules unchanged;
  pillar mode is derived from terrain, so the save format is untouched
  and an existing foundation near the stream gains pillars with its
  saved baseY preserved. Refusals left: water deeper than the pillars
  reach, ground steeper than ~6 m across a cell, and standalone decks
  far offshore (a pier must grow out from land, cell by cell).
- The stream channel is deeper, as Maa asked: the bed is now a flat
  -0.78 m, below sea level everywhere (was surface-0.42, above the sea
  for most of its length), rising through inner banks to -0.43 m at the
  water's edge under a wider 2.7 m water ribbon; depth is 1.1-1.8 m.
  Crossing means wading (movement slows to 58% over 0.55 m deep, 42%
  over 1.05 m) or a pillar-foundation bridge; drinking/fishing at the
  stream unchanged, reeds moved out to the new banks.
- Validation: module + both bundles `node --check` OK, 203 IDs, no
  duplicates, no `?v=79` tags. Harness on the real terrain/build/
  collision code 56/56 PASS: bed below sea and >1 m deep at every
  stream point, water edge below surface, banks above; steep stream
  cell, dry steep slope, pond edge and shore pier all valid on pillars
  with deck clearing the water; 4 corner pillars embedded in the
  riverbed, no skirt mesh, flat foundation skirt unchanged; deck
  walkable, riverbed under deck; player/Buddy/cow pass under the
  bridge, pillar push-out, no push on deck; wall on pillar foundation,
  load-bearing demolish block, half refund, save round-trip, old-save
  baseY preserved with pillars gained; deep sea refused.
- No in-game screenshot obtained (headless Chrome policy-blocked) —
  Maa's Pixel check: foundation ghost on the steep bank by his house,
  pillars into the stream, river flowing under the deck, wading the
  deeper channel, v80 label.
- `BUILD_VERSION = 80`, labels v80, asset tags `?v=80`,
  `version.json` = 80.

## v81 — one more stalker every night + more animals (2026-12-17)
- Maa asked for the night pack to grow: stalkers now number
  **2 on night 1, then 3, 4, 5, 6, 7, 8** — one more every night,
  capped at **8** (reached on night 7) so a long run stays playable
  and cheap on a phone. The dusk warning, the HUNTERS row (bar now
  scaled to the cap) and the spawn all read the same
  `stalkerCountForDay(day) = clamp(day + 1, 2, STALKER_MAX)`, and the
  save-load clamp for `stalkerLeft` was raised from 3 to the cap, so a
  mid-night reload on a late night brings back the whole surviving
  pack without duplicating or resurrecting killed stalkers.
- Animals up a little, as Maa found them too few: **4 of each species**
  (crab, chicken, pig, cow), 16 total, up from 3 each / 12. Each
  species gained a fourth habitat patch so the extra animal has its
  own ground instead of crowding an existing patch — crab on the west
  shore [-38, 20], chicken on the south grass [8, 34], pig in the west
  [-36, 2], cow in the north [8, -32] — and home assignment now cycles
  over however many homes a species has. Respawn (45-80 s), drops and
  habitats otherwise unchanged.
- Validation: module + both bundles `node --check` OK, 203 IDs, no
  duplicates, no `?v=80` tags. Harness on the real count function,
  spawn list, homes and terrain code 33/33 PASS: nights 1-8 give
  2,3,4,5,6,7,8,8 and nights 20/100 stay at the 8 cap; warning, spawn,
  hunter bar and load clamp all use the same count/cap; 16 animals,
  4 per species, 4 homes per species; new home patches 64-100% valid
  spawn ground under the real terrain/freshwater/stream rules.
- No in-game screenshot obtained (headless Chrome policy-blocked) —
  Maa's Pixel check: dusk warning count on the next nights, HUNTERS
  row, more animals around the island, v81 label.
- `BUILD_VERSION = 81`, labels v81, asset tags `?v=81`,
  `version.json` = 81.

## v82 — bigger island, varied terrain, sunrise/sunset (2026-12-17)
- Maa asked for a bigger island with more varied terrain, a clearly
  visible sun with sunrise/sunset and lens flare, then: sunrise/sunset
  should be very beautiful, sunrise more orange, sunset more
  pink/reddish.
- Size before/after (dry land above 0.25 m, 1 m grid): **5,663 ->
  11,851 cells (~2.1x area)**, extent **88x98 m -> 151x150 m**, max
  dry-land radius 52.4 -> 83.4 m, highest ground 3.8 -> 9.3 m. The old
  island is preserved inside r<=47 exactly (max 1.8 mm difference at
  r 47-50 from the second stream fading in), so Maa's base, spawn,
  freshwater, river and every existing node stay where they were; new
  land blends in across r 50-64. Save format untouched.
- New country: rocky NW/NE highlands with ridged crests, west
  headland, north hills, east meadow plateau, SE rolling hills,
  sheltered SW valley, low south beach shelf, sand at the new shore;
  biome tints (dark forest, dry meadow, cliff grey, moist valley).
  Four new freshwater bodies (east pond, highland tarn, valley pond,
  meadow pond, all 1.37 m deep) and a second stream from the east
  pond toward the northeast lake with the same below-sea-level bed.
- Outer ring is alive, not decoration: +100 gather nodes (18 palms,
  18 leafy, 16 rocks, 8 ore, 18 hemp, 12 berry, 10 mushroom patches,
  biome-weighted), +8 palms/+8 leafy/+36 bushes decor-gather, +2,600
  grass, +300 ferns, +200 flowers, +450 litter, all instanced and
  density-scaled by auto-quality. Animals 5 of each species (20
  total), fifth homes in the outer ring; stalker spawns and animal
  fallback scatter widened to the new island. Terrain mesh 264 m /
  216 segments; day fog far 245 -> 285.
- Sun now rises in the east, crosses the southern sky, sets in the
  west. Bigger crisp disc + hot core + corona; horizon fire, pink
  shelf, violet band and counter-glow at low sun — orange at sunrise,
  pink/red at sunset, easing across the day. Clouds toward the sun
  catch orange/pink light, opposite clouds stay dusky. Sea and
  freshwater glitter broadens into a molten reflection streak at low
  sun. Directional light stays on from just below the horizon with
  warm colour for long shadows. Lens flare (soft glow, streaks, ghost
  rings) appears when looking near the sun, occluded by terrain and
  building walls, under the HUD and capped so UI stays readable;
  ghosts off at the lowest quality tier.
- Validation: module `node --check` OK, 205 IDs, no duplicates.
  Terrain harness on real code: size/extent above, inner-island
  identity, all 8 freshwater centres 1.37 m deep, both stream beds
  -0.78 m, slope p50 0.18 / p90 0.52 / p99 1.47 (steepest = intended
  cliffs), outer-node placement 100/100 across 5 seeds, fifth animal
  homes on valid ground, sun path east->south->west.
- No in-game screenshot obtained (headless Chrome policy-blocked) —
  Maa's Pixel check: base/save intact, walk the new east meadow, NW
  highlands, SW valley and south beach, new ponds/stream, nodes and
  animals in the outer ring, sunrise in the east (orange) and sunset
  in the west (pink/red), sun disc, lens flare looking at the sun,
  lit clouds, water glitter, long shadows, UI readability,
  performance, v82 label.
- `BUILD_VERSION = 82`, labels v82, asset tags `?v=82`,
  `version.json` = 82.

## v83 — smooth sunrise/sunset (2026-12-17)
- Maa's screenshot: sunrise was pink before the sun appeared, then
  switched suddenly to orange; asked for a smooth dark -> red/orange
  dawn and the same in reverse at dusk.
- Root cause: `dawnT` (orange sunrise vs pink/red sunset palette)
  was held at 0 all night and snapped to 1 when the cycle wrapped
  to p=0, while the twilight glow was already up -- pink, then
  suddenly orange.
- `dawnBlendForCycle(p)` is now continuous over the whole cycle:
  1 at sunrise, easing to 0 across the day, then easing back to 1
  through deep night while `duskT` is 0, so the palette cross-fade
  itself is invisible. New deep-twilight stage
  (`twilightDeepForElev`, sky `deepI` uniform): below the horizon
  every twilight consumer -- sky gradient, horizon fire/pink band,
  fog, sea/freshwater (via fog/sun/horizon colours), clouds,
  sun/rim light, flare hue -- blends through deep reds, so dawn
  runs dark -> deep red -> orange and dusk runs pink/red -> deep
  red -> dark. No consumer switches colour at any boundary.
- Validation: continuity harness on the real helpers/palette,
  sampling the full 900 s cycle every 1 s and every frame (1/30 s):
  worst 1 s colour step 0.049 RGB (horizon, just before sunrise),
  worst frame step 0.0023; dawnT continuous at wrap and sunset;
  stage samples -- 05:20 glow deep red (200,62,37), 06:00 sunrise
  orange (244,118,40), 18:30 sunset pink (255,92,107), 19:40 deep
  red (200,53,53), 20:30 dark. Module + both bundles
  `node --check` OK, no duplicate IDs.
- No in-game screenshot obtained (headless Chrome policy-blocked) --
  Maa's Pixel check: watch a full sunrise (dark -> deep red ->
  orange, no pink-then-switch) and sunset (pink/red -> deep red ->
  dark), clouds/water/flare following smoothly, v83 label.
- `BUILD_VERSION = 83`, labels v83, asset tags `?v=83`,
  `version.json` = 83.

## v84 — weather, beach turtles, rainwater collector (2026-12-17)
- Maa chose "Ilm: vihm ja äike", then added beach turtles whose
  shell crafts a rainwater collector (shell + fiber + wood), with
  drink / fill-waterskin (pläsku) use.
- Dynamic weather clear/cloudy/rain/storm with eased cloud/rain/
  wind/wet parameters (no switches): grey sky/clouds, dimmed sun/
  moon/stars/flare, nearer fog, cooler air, rain streaks +
  splashes (quality-scaled 900/675/450/270), wet terrain and
  materials darken, vegetation sway and cloud drift strengthen
  with wind, storm lightning bolt + capped flash + delayed
  procedural thunder. Durations: clear 170-320 s, cloudy
  90-190 s, rain 100-200 s, storm 70-140 s; transitions weighted
  (e.g. rain -> cloudy/storm/clear). Weather state autosaves;
  old v83 saves load as clear. HUD air row shows the weather.
- Survival: exposed rain drains hunger x1.35 and lowers warmth
  target 0.55 deg; under a roof/floor (even with the door open)
  you stay dry. Open campfire flames/light/warmth scale down in
  rain (x0.55 in storm) but it still cooks and still keeps night
  stalkers off; under cover it burns normally. Rain/wind audio
  is procedural and follows the Music ambience toggle (muffled
  under a roof, muted in the mushroom trip); thunder is an
  effect under the Sound toggle. Birds/crickets fade in rain.
- Sea turtles: 4 on beaches (south/east/west shores), Polyfork
  sea-turtle-base (CC BY 4.0, modified; same smooth family as
  pig/chicken/dog/cat -- stylized low-poly, not photorealistic;
  no free photorealistic rigged turtle with a redistribution-safe
  licence was found). ~1.0 m long, 6 HP, slow crawl, drops
  1 turtle shell + 2 raw meat, respawns 45-80 s at its beach;
  Buddy helps fight it like any animal; death flip + trip-hostile
  lunge procedural (no Death/Attack clip shipped). Shell is a
  top-bar resource (16 resources now).
- Rainwater Collector: 1 turtle shell + 6 wood + 4 fiber, in
  Craft and Build menus. Ghost placement like the pet house
  (0.5 m calm aim, screen-relative arrows, Rotate, Level +/-,
  Place/Cancel, charged only on valid Place; whole footprint on
  foundation/floor/dry gentle ground, not in water/on stairs/
  inside props). Shell funnel on lashed legs over a storage
  shell; holds 6 drinks, fills only under open sky while raining
  (~168 s to full in rain, ~110 s in storm; ghost warns when
  placed under cover). USE drinks (+55 thirst per unit) and/or
  fills the waterskin (0.5 unit per charge); level drops and
  refills in rain; prompt shows the level. Demolish refunds
  3 wood + 2 fiber (shell 0). Collectors + water level autosave
  (max 24); old saves load with none.
- Validation: module + bundles `node --check` OK, no duplicate
  IDs/functions, logic harness 43/43 (weather transitions/easing,
  collector fill/drink/fill/refund math, turtle hits, campfire
  factor, quality rain counts, static wiring), bundle entries
  byte-identical to local GLBs, turtle GLB parsed (clips
  Idle/Swim/Swim fast, copyright credit, bounds ~1.66 m raw).
- No in-game screenshot obtained (headless Chrome policy-blocked)
  -- Maa's Pixel check: weather transitions, rain streaks/
  splashes, wet ground, grey clouds, stronger sway, lightning/
  thunder, dry under roof vs wet outside, campfire in rain,
  turtle on beach (size/animation/death/loot), collector ghost/
  place/fill/drink/fill waterskin, top bar with shell, v84 label.
- `BUILD_VERSION = 84`, labels v84, asset tags `?v=84`,
  `version.json` = 84. `assets-animals.js` regenerated with the
  turtle (2,861,595 B); index 4,321,860 B at build time.

## v85 rainbow dragon companion (2026-12-17)

Maa's design: eating a psychedelic mushroom turns the companion
(cat or dog) into a dragon that spits rainbows instead of fire
for the whole trip; Maa then required the dragon to be BIG like
a real dragon, licensed redistribution-safe, with thorough
self-checks before hand-off.

- Model: Polyfork red fire dragon (CC BY 4.0, modified; credit in
  Help, docs/asset-credits.md and GLB copyright). Honest limit:
  no free photorealistic rigged dragon with a redistribution-safe
  licence was found; this is the smooth stylized Polyfork family
  like pig/chicken/dog/cat/turtle, not photoreal. Raw GLB was
  1.99 x 2.86 x 3.66 m with wings folded up (despite the asset
  page's 13 m claim); wings are spread/flapped in code from the
  real wing bones and the model is scaled 2.75, giving about
  10.1 m nose-to-tail, 7.9 m tall and 11.5-11.8 m wingspan.
  3,572 triangles, one mesh/material, Idle/Run/FireBreath clips.
- Transformation at trip onset (25% mushroom, 50 s trip): rainbow
  burst + transform shimmer/roar, toast names the companion.
  Exactly one layer visible: dragon XOR dog/cat GLB XOR fallback.
  Same name (label floats above the dragon), same hunger (drains
  at the normal rate; cannot be hand-fed until it turns back),
  same species/breed/coat/size/house. Eating another mushroom
  mid-trip does not retrigger or reset it.
- Flight: hovers beside/behind/above the player (feet ~4.6 m up,
  offset so it does not cover the centre screen/HUD), banks,
  pitches and bobs, wings flap continuously. Indoors it circles
  above the roof instead of clipping through the house.
- Combat: same Buddy rules -- attacks what the player hits or
  what attacks the player, no separate health, dies only with
  the player. Rainbow breath: cone stream of additive rainbow
  particles from the jaw to the target, 3 damage per pulse,
  1.15 s cooldown, 11 m range, delayed hit, rainbow burst and
  knockback on impact; roar + chime-whoosh sounds (no fire).
- Revert: trip end returns the dog/cat on the ground beside the
  player with a rainbow burst; death ends the trip and the
  normal pet lies beside the corpse; respawn is always dog/cat.
  Character customization during a trip previews the normal
  dog/cat; closing it restores the dragon if the trip remains.
- Save: `tripT` now autosaves (it did not before v85), so saving
  or reloading mid-trip resumes the remaining trip with the
  dragon; old saves load with no trip; dead saves force trip 0.
  Startup rebuilds the pet with the saved species before syncing
  the dragon form.
- Performance: dedicated rainbow particle pool capped at 420,
  spawn 115/88/62/40 per second by quality tier, dragon shadow
  off at quality tier >= 2, one extra draw call.
- Validation: module + bundles `node --check` OK, no duplicate
  IDs/functions; logic harness 29/29 on the real extracted code
  (cat + dog onset, exactly-one-layer, identity/hunger preserved,
  feed blocked as dragon and working after revert, preview
  hide/restore, rainbow combat damage/cooldown/kill/no friendly
  fire, death/respawn revert, sheltered anchor, quality spawn
  rates) plus static save/version wiring checks; bundle dragon
  entry byte-identical to the optimized GLB; GLB parsed with the
  game's own GLTFLoader (clips, 33 bones, wing/head/jaw present);
  software render of the real optimized GLB in FireBreath pose
  at scale 2.75 beside a 1.8 m player silhouette.
- No in-game screenshot obtained (headless Chrome policy-blocked)
  -- Maa's Pixel check: eat mushrooms until the trip starts,
  dragon size vs player/house, wings spread/flap, follow anchor
  not covering centre/HUD, rainbow breath origin/target/damage,
  name/hunger preserved, revert at trip end, death/respawn,
  reload mid-trip, customization preview then dragon returns,
  indoor circling above the roof, cat and dog forms, FPS,
  v85 label.
- `BUILD_VERSION = 85`, labels v85, asset tags `?v=85`,
  `version.json` = 85. `assets-animals.js` regenerated with the
  dragon (3,058,035 B); index 4,344,901 B at build time.

## v86 ground-walking dragon (2026-12-17)

Maa's v85 screenshot showed the flying dragon filling the whole
screen; Maa: it should walk on the ground beside the player, not
fly in the sky.

- Dragon now walks on the ground beside the player: feet track
  terrain/foundation/floor height (footprint-sampled, smoothed
  over slopes), anchor ~6.9 m to the player's side away from the
  camera so the big body never sits between camera and player or
  covers the centre/HUD. Side switches only with hysteresis when
  the camera clearly moves to the dragon's side; it then walks
  around behind the player. Walls/pillars block it (1.6 m radius,
  slides along them).
- Still big: scale 2.45, about 9.0 m nose-to-tail and 7.0 m tall
  (was 2.75 / ~10.1 m flying). Wings folded while walking, with
  an occasional ~1.7 s half-open stretch every 8-14 s (sometimes
  when breath starts), never continuous flapping.
- Locomotion: Run clip slowed reads as a heavy walk, full speed
  as a run; speed grows with distance so it ambles beside a
  walking player and keeps up with a sprint (harness lag ~2.0 m
  at 7.6 m/s), Idle when settled, feet planted while breathing.
- Combat unchanged from the ground: rainbow breath 3 damage,
  1.15 s cooldown, 11 m range, delayed hit; stands off ~6.8 m
  from the target on its current side. Indoors it waits on the
  ground outside the house (ring anchor widening for big houses,
  dry/unsheltered) and does not breathe through walls.
- Onset grows in place on the ground beside the player (appears
  at the ground/outside anchor if the pet was far or the player
  is indoors); revert/death/respawn/preview/save behaviour as
  v85. Help text updated (walking, wings folded, waits outside).
- Validation: module + bundles `node --check` OK, 211 IDs / 391
  functions, no duplicates, no `?v=85` tags. Harness on the real
  extracted anchor/update/sync code 17/17 PASS: anchor ground
  height + ~6.9 m lateral at all player/camera angles, dragon
  centre min 6.15 m from the camera-player line, onset grounded,
  exactly one layer, sprint follow, feet track ground, Run/Idle
  clips, wings folded 89% of idle time with occasional stretch,
  ground rainbow combat kill, indoor outside anchor, no breath
  through wall, revert grounded. No in-game screenshot obtained
  (headless Chrome policy-blocked) -- Maa's Pixel check: dragon
  walking beside (not flying/filling screen), size vs player,
  walk/run legs, folded wings + occasional stretch, rainbow
  breath from ground, indoors waiting outside, revert, v86 label.
- `BUILD_VERSION = 86`, labels v86, asset tags `?v=86`,
  `version.json` = 86. Assets unchanged (animals 3,058,035 B,
  textures 930,825 B); index 4,349,651 B at build time.

## v87 -- every placeable uses the ghost flow

Maa: workbench and bed placement had no ghost and dropped the item
where she was looking; make ALL buildable/placeable things place
like the rest of building, with move/rotate.

- Inventory of placeables: campfire, furnace, workbench, anvil,
  bed, sleeping bag (new in this flow), plus pet house (v79) and
  rainwater collector (v84), plus the building pieces
  (foundation/wall/window/door/floor/stairs/roof). No other
  placeable exists in the craft/build menus.
- All eight props now open the same buildMode ghost: green/red
  preview built by the same mesh maker as the real object (one
  geometry source, ghost material swap, no light/embers on the
  campfire/furnace ghost), reason on the build bar, screen-relative
  arrow pad in 0.5 m steps (calm v71/v72 aim), Rotate in 90-degree
  steps, Level +/-, Place/Cancel. Cost is charged only on a valid
  Place (revalidated at Place time); Cancel/invalid charges
  nothing. Multiple-item props (campfire/furnace/workbench/anvil,
  collector) stay in build mode to place another; singletons
  (bed/bag/pet house) exit after Place so it cannot charge twice,
  and choosing them again moves them for the same cost, with the
  old one untouched until Place succeeds (moving onto its own
  spot is allowed).
- Support: whole footprint on dry gentle terrain, a foundation
  deck (level 0) or an upper floor slab (Level +/-; stair opening
  under any part is invalid), indoors or outdoors. Workbench
  keeps its rule, now as a red-ghost reason: wholly on a
  foundation or floor, never bare terrain (old ground workbenches
  from earlier saves still load and work). Walls/windows/doors/
  stairs on that storey, every other placed prop (including
  collector and pet house, whose mutual overlap check was also
  added), resource nodes, fresh water, steep ground and the
  player standing in the footprint all block with a reason.
- Demolish now targets every placed prop as well as building
  pieces, pet house and collector (nearest to the aim point
  wins), highlights its footprint, refunds half materials
  (floor), and checks refund slot room first. A furnace with a
  smelting queue refuses demolish until it finishes. Demolishing
  bed/bag clears the respawn point.
- Save format preserved: bed/bag/pet house/collector/stations
  unchanged; campfires gain an optional 4th yaw value (old
  3-value saves load with yaw 0). Existing bases/props load
  exactly where they were.
- Validation: module + both bundles `node --check` OK, 211 IDs,
  no duplicates, no `?v=86` tags. Harness on the real extracted
  placement code 57/57 PASS: every prop valid on terrain (workbench
  refused there with reason), foundation and upper-floor placement,
  partial foundation and stair-opening refusal, wall/stairs/prop/
  collector/pet-house/node/player/cost/water/steep refusal,
  singleton move onto own spot, rotate footprint swap, demolish
  candidate + half refunds + bed/bag respawn clearing, and static
  checks that every craft/build button opens the ghost without
  paying, Place validates before paying, and no instant
  front-placement code remains. No in-game screenshot obtained
  (headless Chrome policy-blocked) -- Maa's Pixel check: ghost for
  workbench and bed first (green/red + reason), arrows/Rotate/
  Level on each prop indoors and on an upper floor, Place/Cancel
  cost behaviour, moving bed/bag, demolishing each prop, v87 label.
- `BUILD_VERSION = 87`, labels v87, asset tags `?v=87`,
  `version.json` = 87. Assets unchanged (animals 3,058,035 B,
  textures 930,825 B).

## v88 — collector demolish fix

- Maa bug: demolishing a rainwater collector left it in place and
  refunded 3 wood + 2 fiber on every repeat, farming wood. Root
  cause: demolish targeting returns an aim wrapper
  `{collector, dist, x, z, y}`, and `buildMode.collectorRef` stored
  that wrapper instead of the real collector, so `removeCollector`
  filtered state by an object that was never in `state.collectors`
  and removed no mesh. Targeting now stores `colRef.collector`
  (and carries `yaw` for the highlight).
- Single-use refund audit for every demolishable thing: collector,
  campfire, furnace, workbench, anvil, bed, sleeping bag, pet
  house and building pieces. Removal functions identity-check the
  live state/array first and return false without refunding for a
  stale or repeated target (including a replaced bed/bag
  singleton); confirm honours that and retargets instead of
  bursting/toasting/saving a phantom demolish. Collector removal
  splices `state.collectors` (the same source save, prompt,
  collision/overlap and placed-props read) and removes/clears its
  mesh and water mesh.
- Validation: module + both bundles `node --check` OK, 211 IDs no
  duplicates, no `?v=87` tags. Harness on the real extracted
  removal/targeting code 21/21 PASS: collector candidate identity,
  first demolish removes state/mesh and refunds exactly once
  (3 wood + 2 fiber, 0 shell), repeat and wrapper demolish refund
  nothing and it is no longer targeted; campfire/furnace/
  workbench/anvil/bed/bag/pet house/building piece first-vs-repeat
  and stale-bed identity. No in-game screenshot obtained
  (headless Chrome policy-blocked) -- Maa's Pixel check: demolish
  the collector once, it disappears, second demolish finds
  nothing there, v88 label.
- `BUILD_VERSION = 88`, labels v88, asset tags `?v=88`,
  `version.json` = 88. Assets unchanged.

## v89 — backpack fit (female screenshot)

- Maa's v88 screenshot showed the makeshift backpack on the female
  character as a tall narrow sack reaching the head, hanging behind
  the back, with two big green torus rings floating beside the
  shoulders instead of straps. Root cause: the pack was designed in
  male procedural torso coordinates (0.65 m tall body + bedroll at
  neck/head height, strap rings of 0.15 m radius) and attach()-
  preserved onto Spine2 with a shrink fit, so the shorter female
  torso wore it at head height.
- Rebuilt: group origin is the pack centre; one measured size
  (0.32 wide, 0.46 tall incl. pocket, 0.185 deep body) placed
  explicitly on Spine2 (local y +0.035, no shrink fit), whose origin
  sits lower on the female skeleton, so the top ends below the neck
  and the bottom at the hips on both genders. Procedural fallback
  keeps the same pack at torso-local y 0.26. Flap top is flush with
  the pack body; the bedroll and torus rings are gone.
- Straps are real tubes following the body: pack top -> shoulder
  blade -> over the shoulder/trap slope -> down the chest -> ribs
  -> under the arm -> pack bottom, with chest buckles; closure
  straps and buckles lie on the outer face. Muted fiber colour.
- `updateBackpackFit()` (called from applyLook, glbApplyLook and
  refreshViewmodel) parks the pack front ~4 mm behind the measured
  back surface for skin / fiber shirt / armor cuirass, widens and
  deepens the straps over shirt and armor (pauldrons included), and
  accounts for the male chest sitting further from Spine2. GLB body
  shapes scale the skeleton and pack together; the procedural
  fallback scales straps with the torso and the pack body part-way.
  Exactly one pack layer; no old sack/ring layer remains.
- Validation: module + both bundles `node --check` OK, 211 IDs no
  duplicates, no `?v=88` tags. Harness on the real extracted pack
  code 253/253 PASS: measured size, no torus geometry, two tube
  straps, and the full fit matrix (GLB/procedural x male/female x
  4 body shapes x skin/shirt/armor) with the pack front 4 mm behind
  the back surface and strap top/bottom in range; armor pushes the
  pack back and widens straps vs bare on both genders. Animation
  check on both GLBs (Idle/Walk/Run/Jump/Pick up/Sword slash, 21
  samples each): pack top stays below the neck bone in every clip
  (worst -0.012 m female Pick up, -0.013 m male), bottom stays at
  the hips. No in-game screenshot obtained (headless Chrome
  policy-blocked) -- Maa's Pixel check: female and male from
  side/back/front, straps over shoulders and chest, shirt and
  armor tiers, walking/running/jumping/slashing, customization
  rotate, v89 label.
- `BUILD_VERSION = 89`, labels v89, asset tags `?v=89`,
  `version.json` = 89. Assets unchanged.

## v90 — secret cave treasure, Alpha Stalker boss, Ancient Greatsword

- Maa's design: a hidden cave in the NW highland cliff (bones +
  crystal glint at the mouth), crystal-lit tunnel, night stalkers
  inside, and an especially big scary boss guarding a treasure
  chest with a strong big sword. Hint for Maa: rocky northwest
  highlands, look for bones and a faint crystal glint.
- Interior is a sealed tunnel (3.4 m wide) + chamber (17x15 m,
  6.8 m ceiling) far from the island, entered by USE at the mouth,
  so terrain, base and saves are untouched. Daylight dies with
  depth (sun/hemi/moon/rim/fog/exposure scaled in updateSky);
  torch, 3 crystal point lights and the chest glow carry it.
  Rain/weather sheltered, ambience muffled, building disabled,
  camera boom capped inside, cave-wall clamp with sliding.
- Cave pack per loot cycle: 3 night stalkers (tunnel + chamber)
  and the Alpha Stalker boss. Boss model: Polyfork Wolf CC BY 4.0
  modified (welded, smooth normals, shadow repaint, resampled/
  quantized, 2,874 tris, Idle/Walk/Run; glowing red eyes + bone
  spine spikes in code), scaled x2.45 (~2.6 m head height, 3.3 m
  long), 60 HP, 16 dmg before armor, procedural lunge, big health
  bar, drops 3 metal bars + 2 leather + 2 fat. Honest limit:
  smooth stylized low-poly like the other Polyfork animals, not
  photorealistic; no free photorealistic rigged monster with a
  redistribution-safe licence was found (Quaternius CC0 monsters
  are blocky, Sketchfab CC BY monsters need account download and
  are far heavier).
- Treasure chest: first open grants the Ancient Greatsword
  (1.62 m, broad rune blade, crystal guard; 8 damage, 3.4 m reach,
  0.48 s swing, held straight in the fist in third + first person,
  auto-switch prefers it) + 4 metal bars + 2 bandages + 3 leather.
  Chest refills every 3 in-game days (resources only after the
  sword) and the pack + boss return with it; dead pack stays dead
  until refill, fleeing/dying heals the boss, full pack never
  loses treasure (checked before opening). State saved in
  state.cave; old saves default to an unlooted cave. Greatsword
  survives save/load and drops on the corpse like other tools.
- Buddy follows into the cave and fights the pack/boss; the
  rainbow dragon waits on the ground outside the entrance and
  cannot breathe through cave rock. Outside night stalkers pace
  around the entrance instead of following underground; a night
  starting underground spawns its pack on exit.
- `BUILD_VERSION = 90`, labels v90, asset tags `?v=90`,
  `version.json` = 90. Boss GLB added to assets-animals.js.
- Validation (Maa asked to test everything before upload): module +
  both bundles `node --check` OK, 211 IDs no duplicates, no `?v=89`
  tags. Logic harness on the real extracted cave code 36/36 PASS
  (entrance prompt/enter/exit, tunnel+chamber clamp, darkness,
  pack spawn/no duplicates, stalker aggro+attack, boss chamber
  aggro, chest locked while boss alive, flee heals boss, pet in/out,
  greatsword 8 dmg = 8 hits, full-pack no-loss, loot+auto-equip,
  cooldown, day+3 refill pack+boss+resources, death reset, dragon
  waits outside; harness caught and fixed a refill-cycle bug and a
  clamp edge). Asset/geometry check 19/19 PASS (boss GLB in bundle,
  Idle/Walk/Run, skin, CC BY copyright in GLB, 2.62 m scaled head
  height; greatsword 2.08 m overall measured, grip at origin blade
  +Y; version/hooks/Help present). No in-game screenshot obtained
  (headless Chrome policy-blocked) -- Maa's Pixel check: find the
  NW highland mouth (bones/crystal glint), enter/exit, tunnel and
  chamber dark with/without torch, crystals, 3 stalkers, boss
  fight + Buddy inside, dragon waits outside, chest loot/cooldown,
  greatsword held first/third person male/female, camera in tunnel
  and chamber, save/reload inside cave, death/respawn, v90 label.

## v91 — walk-through cave mouth, cave camera, torch grip

Maa's v90 screenshots: a white rectangle at the cave mouth, the
camera inside the cave wall, and the torch held the wrong way.

- The cave mouth is a walk-through portal: walking into the arch
  enters, walking to the tunnel's daylight end exits; USE is only
  the treasure chest now. Portal checks the facade axis (crossing
  the mouth plane inside the arch, at entrance height), so side or
  cliff-top approaches do not trigger it, and a 1 s cooldown stops
  bounce. Prompts read "walk in" / "walk out to leave".
- The flat 1.7x2.7 daylight plane is an arched opening with rock
  jambs and muted blue-grey daylight, not a white rectangle.
- Cave camera: the boom point is projected into the tunnel box /
  chamber ellipse with wall margin and slid along the tunnel (or
  swept around the chamber wall) when projection would end too
  close to the survivor; the lerped camera position is re-projected
  every frame, and enter/exit snap the camera instead of lerping it
  through rock from the other side of the map.
- Torch grip: GLB LeftHand +Z is up/forward in Idle, so the old
  rot.x=-PI/2 pointed the flame down and back through the arm
  (measured on both GLBs). Socket rotation is now 1.95 rad and
  `updateTorchGrip()` keeps the torch world-upright with a forward
  lean every frame, so arm swing cannot dip the flame sideways;
  grip stays in the fist, male and female. First-person torch
  tilts forward (-0.30). Held-tool audit: axe/pick blade forward
  with handle upright, sword/greatsword tip forward/up, spear and
  rod tip forward/up (WeaponR axes measured in v44/v90) -- only
  the torch was wrong.
- `BUILD_VERSION = 91`, labels v91, asset tags `?v=91`,
  `version.json` = 91.
- Validation: module + both bundles `node --check` OK, 211 IDs no
  duplicates, no `?v=90` tags. Harness on the real extracted
  portal/camera code 8465/8465 PASS (enter only crossing the arch,
  side/cliff-top approaches rejected, exit only at the daylight
  end through the arch width, cooldown; camera point inside the
  tunnel/chamber free space at 11 spots x 24 yaws x 4 pitches,
  framing distance 2.39-6.20 m, re-projected lerp path inside).
  Torch direction measured from both GLBs' LeftHand axes
  (Idle flame dir y 0.73-0.76, z 0.64-0.68 before the per-frame
  upright lock). No in-game screenshot obtained (headless Chrome
  policy-blocked) -- Maa's Pixel check: walk in/out without USE,
  arch instead of white rectangle, camera in tunnel and chamber
  at all angles, torch flame up/forward male/female first/third
  person walking and running, v91 label.

## v92 — red flap on the armor butt (Maa screenshot)

- What it was: the rust-red fiber-pants seat. The armor set had a
  fauld skirt and cuisse leg guards but no seat piece, and the pants
  seatBall back (-0.135 in hips space) sits behind the cuisse back
  (-0.111) in the centre gap, so the pants colour bulged out between
  fauld and cuisses as a stray red diamond on the butt.
- Fix: armor seat guard -- the measured trouser seat inflated
  (r 0.182, back -0.150, bottom -0.311, half-width 0.204, all beyond
  the pants seat), in the tier armor material, riding the Hips bone
  like the trousers so it follows the pelvis in every animation,
  male/female and body shapes (fallback scales with the trousers).
  Without armor the pants seat shows as before.
- Audit finds fixed: the pants seat cylinder scale and the thigh
  piece `leg.hip.add()` were swallowed by trailing comments on their
  lines (seat poked through the fauld back; procedural-fallback
  trouser thighs were never added). No other comment-swallowed code
  in the file. GLB loincloth now also hides under armor, bikini top
  hides under shirt/cuirass, procedural loincloth hides under armor.
- `BUILD_VERSION = 92`, labels v92, asset tags `?v=92`,
  `version.json` = 92.
- Validation: module + both bundles `node --check` OK, 211 IDs no
  duplicates, no `?v=91` tags. Geometry harness PASS (seat cylinder
  back inside fauld, seatBall protrusion confirmed, guard covers it
  on back/bottom/width). No in-game screenshot obtained (headless
  Chrome policy-blocked) -- Maa's Pixel check: fiber/leather/metal
  armor from behind walking/running, pants without armor unchanged,
  male/female, v92 label.

## v93 — cave movement + camera aim (Maa: cannot move, cannot aim deeper)

- Three stacked causes, all in the cave path Maa actually walks:
  1. Movement refused every step inside: the inline step check
     sampled `terrainH` at the cave interior's far-away coords
     (0,190 -- open sea) and the cave floor (-24) never beat
     `terrainH + 0.3`. New `movementXZAllowed`: a step inside the
     cave union is allowed and `clampToCave` slides the body along
     the walls; a step clean out of the union still hits the sea
     check, so the mouth portal stays the only way out.
  2. The tunnel/chamber junction was sealed: `clampToCave` clamped
     `lz >= z0 + r` in the tunnel branch, pinning the player at
     z = -2.14. The deep end of the tunnel is now open into the
     chamber; side walls, exit end and chamber ellipse still clamp,
     and the corridor back out stays open. Boss/stalker/pet pass
     the junction both ways.
  3. Camera flipped in front: v91 projected the boom into the
     tunnel and, when that was closer than 2.35 m (at the mouth
     aiming deeper, exit wall ~1.9 m behind), slid along the tunnel
     to regain distance -- onto the deeper side, looking back at
     the daylight. `caveCamPoint` now searches candidate points in
     the cave free space (`caveCamFree`: tunnel corridor incl. the
     mouth flare + chamber ellipse) and only accepts the desired
     side of the survivor (boom angle <= ~69 deg, never in front),
     scoring aim alignment first, then framing distance, with a
     small continuity preference for where the camera already is.
     At the mouth the camera stays behind, close over the shoulder
     (1.35 m), and `caveAimPoint` aims a little past the survivor
     when forced close so the deeper cave stays visible; further
     in the boom opens to 4.4 m (tunnel) / 6.2 m (chamber).
     Opposite-side look swings snap only on a big swing (>2.5 m),
     small moves glide; the lerped point is re-projected inside.
- `resolveCollisions` decides cave membership before collider
  pushes (or by cave height) and re-clamps after them with a force
  flag, so a boss/stalker separation push can never leave the
  player outside the walls at cave height.
- `BUILD_VERSION = 93`, labels v93, asset tags `?v=93`,
  `version.json` = 93.
- Validation: harness on the real extracted portal/movement/clamp/
  camera code 35/35 PASS -- walk in through the mouth, full-speed
  walk (4.9 m/s) and sprint (7.6 m/s) tunnel -> junction ->
  chamber -> boss -> chest (boss body present), chamber walls
  sprint-contained, tunnel diagonal slide, side-wall clamp, boss
  push and ejected-body recovery, walk out through the portal,
  sea still blocked outside, camera free/behind/distance at
  13 spots x 24 yaw x 4 pitch, mouth camera behind with view
  aiming deeper, chamber boom opens up, joystick-up at entry =
  deeper, boss/stalker/pet junction both ways, camera follow
  glide + lerped point stays in free space. Module + both bundles
  `node --check` OK, IDs no duplicates, no `?v=92` tags. No
  in-game screenshot obtained (headless Chrome policy-blocked) --
  Maa's Pixel check: walk in, joystick deeper through tunnel and
  junction to boss/chest, drag look deeper at the mouth and in the
  tunnel/chamber (camera stays behind, character visible), walk
  back out, v93 label.

## v94 — cave torch light + Lantern Helmet (Maa design)

- Maa: the cave worked, but with a torch she could see nothing in
  the dark, and a torch means no sword (metal sword damage matters
  against the cave pack/boss). Two fixes:
  1. Torch light rebuilt: intensity 11 -> 26, distance 15 -> 27 m,
     decay 1.8 -> 1.55, positioned up and a step toward facing.
     Illuminance at 5 m is ~3.5x the old torch (2.15 vs 0.61 in
     intensity/d^decay terms), still ~1.04 at 8 m. Cave fog/exposure
     no longer crush it (fog 10-60 m, exposure cut 22% -> 8% at full
     depth) and the crystal guide lights are brighter.
  2. New craftable **Lantern Helmet** — Maa's recipe:
     **2 metal bars + 2 low-grade fuel + 4 fiber**. Worn on the head
     over hair, fiber hat and every armor helmet (open metal frame,
     forehead lantern cage with glowing core, side fuel tanks, fiber
     straps), so both hands stay free and the sword/greatsword stays
     equipped and usable in the cave. Light = warm point glow
     (14, 17 m) + forward spot down the facing direction (44, 32 m,
     no shadows); ahead illuminance ~5.4 at 5 m, ~2.7 at 8 m,
     ~1.5 at 12 m. Crafted lit with a full 15-minute tank; burns
     fuel only while lit in play, warns at 1 minute, goes out at
     zero. Refill in Craft: 1 low-grade fuel = +7.5 minutes (cap
     15). Toggle with the shared Torch/Lantern pill or T (torch in
     hand -> pill toggles the torch; otherwise it toggles the
     lantern). Worn like clothes/armor/backpack: stays on through
     death/beach respawn. Owned/on/fuel seconds autosave; old saves
     load with no lantern.
- `BUILD_VERSION = 94`, labels v94, asset tags `?v=94`,
  `version.json` = 94.
- Validation: module + both bundles `node --check` OK, 213 IDs no
  duplicates, no `?v=93` tags. Harness on the real extracted model /
  craft / toggle / lighting code 33/33 PASS: model bounds clear the
  hat brim (front z 0.283), armor dome and crest, sane scaled size
  on male/female head fits; exact recipe paid once, crafted lit at
  900 s with sword still equipped, toggle on/off hands-free, fuel
  burn/refill/full/empty rules, craft refused when a bar is
  missing, torch-in-hand pill still toggles the torch; lighting
  values above parsed from the shipped code; save/load/applyLook/
  burn wiring present. No in-game screenshot obtained (headless
  Chrome policy-blocked) -- Maa's Pixel check: cave visibility with
  torch alone, craft the Lantern Helmet, sword + lantern in the
  tunnel/chamber/boss fight, model over hair/hat/armor male/female,
  toggle pill/T, fuel drain/refill, v94 label.

## v95 — storage chests (Maa design)

- Two new ghost deployables, placed exactly like every other
  placeable (arrows/Rotate/Level/Place, green/red with reason, cost
  only on Place, indoors on foundation/floor and upper storeys
  included, solid collision, overlap checks both ways):
  - **Small Storage Chest** — Maa's recipe, wood + fiber only:
    **12 wood + 6 fiber**, **12 slots, stacks of 250**.
  - **Large Storage Chest** — metal bars + wood + fiber:
    **4 metal bars + 20 wood + 8 fiber**, **24 slots, stacks of
    500**, iron straps and a brass lock.
  Up to 48 chests. Plank body with battens, corner posts, feet,
  side handles and a lid that swings open while the panel is up
  (and shuts when Maa walks away). One mesh source for ghost and
  placed chest; no old/second layer.
- **USE at a chest opens the transfer panel** (corner X and Close,
  Escape closes, walking away auto-closes): your hotbar/backpack
  items on top, chest slots below, **Move 1 / 10 / all** amount
  toggle, tap yours to store, tap a chest slot to take, plus
  Deposit all / Take all. Resources (food and bandages included)
  stack and split across slots at the stack cap; depositing tops
  up existing stacks first. Taking a new stack needs a free
  hotbar/backpack slot, exactly like gathering; taking into an
  existing carried stack always works.
- **Unique tools are storable too** and really leave Maa's
  ownership while stored, freeing their carried slot: metal
  axe/pickaxe tier and waterskin charges are kept in the slot and
  restored on withdrawal; an equipped tool goes back to bare
  hands, a stored torch goes out, storing the rod cancels
  fishing, and a duplicate tool cannot be withdrawn while Maa
  already carries one. Worn clothes, armor, backpack and Lantern
  Helmet stay on the body. Chest contents autosave with each
  chest (sanitized on load; old saves have no chests) and survive
  death/beach respawn.
- **Move chest** in its own menu repositions it through the same
  ghost with contents inside and no charge; the old spot stays
  until Place succeeds, and it may overlap its own current spot.
  **Demolish works only once a chest is empty** (ghost shows the
  reason, contents are never silently destroyed) and refunds half
  — small 6 wood + 3 fiber, large 2 metal bars + 10 wood + 4
  fiber — single-use like every other demolish (v88 rule).
- `BUILD_VERSION = 95`, labels v95, asset tags `?v=95`,
  `version.json` = 95.
- Validation: module + both bundles `node --check` OK, 228 IDs no
  duplicates, 473 functions no duplicates, no `?v=94` tags.
  Harness on the real extracted transfer code 54/54 PASS: recipes
  and capacities, 600 wood splitting 250/250/100 in a small chest
  and 500/500/200 in a large, partial Move-10 deposit topping up
  the partial stack first, partial/full withdrawal, withdrawal
  blocked with no carried slot for a new stack, metal axe deposit
  clearing ownership/equipped slot and restoring tier, pickaxe
  tier and waterskin charges preserved, duplicate-tool guard,
  full chest rejecting a new item but topping up, Deposit all /
  Take all, save-slot sanitizing (bad item, stack clamp, tool
  meta clamps), demolish refused non-empty with no refund, empty
  demolish half refund exactly once for both sizes. Placement
  harness 10/10 PASS: terrain, rotated large, upper-floor deck,
  missing floor, unaffordable, overlap with another chest, move
  onto own spot and elsewhere with no materials, 48-chest cap.
  Static wiring checks PASS (craft/build buttons both panels,
  panel X/amount/Deposit/Take/Move bindings, save/load/attach,
  USE + prompt priority after loot, demolish guard, collision,
  collector/pet-house overlap, Help, exports, version). No
  in-game screenshot obtained (headless Chrome policy-blocked) --
  Maa's Pixel check: craft and ghost-place both chests indoors
  and out (arrows/Rotate/Level), USE opens panel with lid swing,
  Move 1/10/all both ways, Deposit/Take all, store a metal tool
  and waterskin and take them back, walk-away auto-close, Move
  chest with contents, demolish refused non-empty then half
  refund empty, reload keeps contents, v95 label.

## v96 -- wolf pack + foxes (Maa chose wolf and fox)

- **Wolves move as a pack of 4** in the northwest forest/highlands:
  the leader picks the route (roaming waypoints, waiting for
  stragglers) and the others hold formation slots around it.
  **The pack leader is clearly distinguishable and stronger**:
  about 28% bigger, silver mane and amber eyes (code-added over
  the model), 16 HP (wolf 10), bite 10 (wolf 7), gold health bar,
  and richer loot (3 raw meat + 3 leather + 2 fat; wolf 2/2/1).
- **Wolves hunt pigs** (Maa's design): the pack spots the nearest
  pig, flanks and chases it (the pig flees the wolves), bites it
  down (leader 5, wolf 3 per bite), eats one raw-meat drop on the
  spot and feeds for a few seconds before hunting again. **If the
  player stands in the chase line** (or close beside a hunting
  wolf, or hits a wolf), **the whole pack turns on the player**;
  campfire light holds them off unless the player started it.
  Buddy helps against the pack like any enemy; a dead wolf
  respawns back with the pack near the leader.
- **4 shy foxes** in meadow/forest habitats flee the player early
  and fast, and **snatch loose raw meat or berries** off the
  ground, carry the prize home and eat it there; hitting the fox
  makes it drop the prize. Fox loot 1 raw meat + 1 leather.
- Models: Polyfork wolf-base and fox-base, CC BY 4.0 modified
  (welded, smooth normals, quantized, animations resampled to
  15 fps; natural colours), credited in Help and
  `docs/asset-credits.md`. Smooth stylized models like the other
  animals -- no free photorealistic rigged wolf/fox with a
  redistribution-safe licence exists. Procedural howl/growl and
  fox yip sounds; procedural canid fallback if a GLB fails.
- `BUILD_VERSION = 96`, labels v96, asset tags `?v=96`,
  `version.json` = 96.
- Validation: module + both bundles `node --check` OK; bundle
  wolf/fox entries byte-identical to the optimized GLBs with
  Idle/Walk/Run clips and CC BY copyright. Harness on the real
  extracted `updateAnimals`/`hitAnimal` code 17/17 PASS (3 runs):
  all five homes dry, pack formation converges and leader waits
  for stragglers, leader 16 HP / 1.28 scale, pack hunts and kills
  a pig and eats one meat drop, player in the chase line turns
  the pack (leader bites 10, wolves 7), Buddy aggro fires,
  hitting one wolf aggros the whole pack, leader loot 3/3/2,
  fox steals loose raw meat, drops it when hit, flees the player,
  wolf respawns near the leader. No in-game screenshot obtained
  (headless Chrome policy-blocked) -- Maa's Pixel check: find the
  pack in the northwest forest, spot the bigger silver-maned
  leader, watch them hunt a pig, stand in their way (pack turns
  on you; campfire holds them off), hit one wolf (whole pack
  attacks, Buddy helps), fox fleeing and snatching dropped raw
  meat, loot, respawn, v96 label.

## v97 -- loading fix (Maa: game does not load, blank title)

- Root cause found in the v96 loader: `animalGlbLoad` cached a
  species only after parsing finished and kept no in-flight
  promise. Spawning 32 animals therefore started repeated
  concurrent parses of the same species GLBs (5 crabs, 5 chickens,
  5 pigs, 5 cows, 4 turtles, 4 wolves, 4 foxes), on top of the
  blocking 3.78 MB `assets-animals.js` script and a fully
  synchronous world build before the first frame. Maa's screenshot
  showed the static title with the initial `v96 · GLB...` label
  and no island behind it.
- The animal bundle is no longer a blocking script tag. It loads
  after the first rendered frame; animals use their procedural
  fallback until their model lands, exactly as before if the
  bundle fails. In-flight loads are deduped per species (32 spawn
  calls -> 7 species parses) and all GLB parsing (character,
  Buddy, dragon, boss, wild animals) is serialized through one
  priority queue, character first, then Buddy, then dragon/boss.
  Parsed species release their base64 copy. GLB parse timeouts
  are 9 s with the existing textureless/procedural fallbacks.
- Visible boot progress on the title (stage text + bar), PLAY
  stays disabled as LOADING until the first frame renders, world
  construction yields between major stages so the title can
  paint, and a boot error or 20 s stall shows the reason/still-
  loading note with a RELOAD GAME button instead of a blank
  gradient. Save format and gameplay are unchanged.
- `BUILD_VERSION = 97`, labels v97, texture tag `?v=97`, animal
  bundle requested as `assets-animals.js?v=97` after first frame,
  `version.json` = 97.
- Validation: module + both bundles `node --check` OK, 233 IDs
  no duplicates, no `?v=96` tags. Harness on the real extracted
  boot/loader code PASS: boot stage/ready/error states, animal
  bundle waits for the first-frame gate, 32 concurrent spawn
  calls produce 1 bundle download and 7 serialized parses
  (max 1 active), bundle failure rejects and a later retry
  succeeds. No in-game screenshot obtained (headless Chrome
  policy-blocked) -- Maa's Pixel check: title shows loading
  stages then the island, PLAY enables, Continue loads the save,
  animals/Buddy swap from fallback to smooth models, v97 label.

## v98 -- boot TDZ fix (Maa: LOAD FAILED, Cannot access 'fg')

- Root cause: the v96 pack-leader gold health bar set
  `fg.material.color` before the `const fg` declaration in
  `spawnAnimal`. Spawning the first wolf during the animals boot
  stage threw `ReferenceError: Cannot access 'fg' before
  initialization`, and the v97 boot error handler correctly
  surfaced it as LOAD FAILED instead of a blank title. The gold
  bar is now applied after `fg` is created; leader scale/HP/loot
  unchanged.
- Boot-order audit (TypeScript AST over the whole module):
  immediate use-before-initialization, top-level immediate calls
  transitively referencing later `let`/`const`/`class`
  declarations, and synchronous callback/IIFE references. The
  audit found one more latent class: `camYaw`/`camPitch`/`started`
  were declared in the main-loop section (~line 14903) while
  touch/mouse handlers, the update-check timer and `dragonAnchor`
  can touch them during `bootYield` awaits. They now live at the
  top of the module with a new `bootDone` flag.
- Gameplay input (keyboard, touch, mouse, bound buttons, hold
  buttons) is ignored until `bootDone` is set just before
  `animate()`, so a key/tap during loading cannot reach
  half-initialized systems and trip the boot error handler.
  Title/PLAY flow, save format and gameplay are unchanged.
- `BUILD_VERSION = 98`, labels v98, texture tag `?v=98`, animal
  bundle requested as `assets-animals.js?v=98` after first frame,
  `version.json` = 98.
- Validation: module + both bundles `node --check` OK, 233 IDs
  no duplicates, no `?v=97` tags. AST audit after the fix:
  0 immediate TDZ, 0 top-level-call TDZ, 0 sync-callback TDZ.
  Harness on the real extracted `spawnAnimal`: pack leader spawns
  with gold bar (scale 1.45, colour 0xf2b84b, 16 HP), second wolf
  normal bar/10 HP, boss and stalker bars OK; boot stage order
  14..96 ascending with animal spawn inside the animals stage,
  `bootDone` set before `animate()`. No in-game screenshot
  obtained (headless Chrome policy-blocked) -- Maa's Pixel check:
  title loading stages complete, island appears, PLAY enables,
  Continue loads the save, wolf pack leader has the gold bar,
  v98 label.

## v99 -- farming / gardening (Maa design)

- Maa approved the design before building: potato, carrot and
  pumpkin; first seeds found gathering in nature, harvest gives
  new seeds; small plot 1 plant + large plot 4 plants, ghost
  placed; rain waters + manual watering; eat raw + campfire cook.
- Seeds: gathering a berry bush (60%), hemp plant (45%) or
  mushroom patch (35%) to depletion may drop 1 random potato /
  carrot / pumpkin seed (toast + top-bar seed counts, shown only
  while owned; the resource row scrolls if everything is carried).
  Seed counts live in `state.seeds` (no hotbar slot), autosaved.
- Plots are ordinary ghost deployables (`PROP_DEFS`
  plotSmall/plotLarge): Small 4 wood + 2 fiber (1 plant), Large
  10 wood + 4 fiber (4 plants), Craft + Build menus, arrows /
  Rotate / Place, cost only on valid Place, open soil outdoors
  at Level 0 only (refused on foundation/floor with reason),
  overlap vs walls/stairs/props/collector/pet house/chests/plots,
  cap 64. Demolish half back only when empty -- a planted plot
  refuses ("harvest it first"), refund single-use (v88 rule).
- USE at a plot opens the farm panel (corner X + Close, walk-away
  auto-close): per-spot status + growth bar, Plant potato/carrot/
  pumpkin with seed counts, Water plot, Harvest ripe. Prompt
  shows empty / growing % + wet-dry / ripe count.
- Growth: carrot 180 s, potato 240 s, pumpkin 360 s at full
  (wet) speed; dry soil grows at quarter speed. Moisture drains
  over ~5 min; rain raises moisture on open-sky plots (sheltered
  plots stay dry); manual watering consumes a waterskin charge
  (hotbar), 0.5 collector rainwater, or fresh water nearby.
  Soil visibly darkens when wet; plants have sprout / growing /
  ripe stages with the crop itself visible (potato tubers, carrot
  shoulders, ribbed pumpkins) -- one mesh builder for ghost+real.
- Harvest: potato +3, carrot +2, pumpkin +2, each +2 seeds back
  (self-sustaining); refused with nothing lost if the pack has no
  room for a new stack. Raw eat from hotbar/top bar (potato +12,
  carrot +15 +thirst, pumpkin +10); Craft Cook Potato/Carrot/
  Pumpkin at a campfire (also USE at a campfire) for +35/+28/+45
  hunger plus health. Crops are normal resources: hotbar/backpack
  stacks, chest storage, corpse drop.
- Save: `seeds` + `plots` (type/pos/yaw/y/moisture/slots)
  autosave; old saves load with no seeds/plots. Help updated.
- `BUILD_VERSION = 99`, labels v99, texture tag `?v=99`, animal
  bundle requested as `assets-animals.js?v=99` after first frame,
  `version.json` = 99.
- Validation: module + both bundles `node --check` OK, 272 IDs
  no duplicates, no `?v=98` tags. Harness on the real extracted
  farm code 48/48 PASS: plant meshes all crops x stages, ghost
  one material layer, placement terrain/foundation/level/overlap,
  plant consumes seed, manual watering waterskin/collector/fresh
  + refusals, rain waters open plot, sheltered drains, potato/
  carrot ripe timing, harvest yield + seeds back, full-pack
  harvest refused lossless, cook at/away campfire, raw/cooked
  eat values, demolish planted refused / empty refund once /
  repeat none, save sanitize roundtrip. Static UI checks 38/38.
  No in-game screenshot obtained (headless Chrome
  policy-blocked) -- Maa's Pixel check: find seeds gathering,
  ghost-place small+large plots outdoors, plant each crop, water
  by hand and watch rain, growth stages + wet soil, harvest +
  seeds back, cook/eat each, reload save, v99 label.

## v100 -- seed inventory, chest name signs, craft categories, demolish confirm (Maa design)

- Seeds are ordinary inventory items now (`potatoSeed` /
  `carrotSeed` / `pumpkinSeed` in `state.inv` + `RESOURCE_KEYS` +
  `ITEM_DEFS`): they take a hotbar/backpack stack slot, show in
  the top bar while carried, drop on the corpse, and can be
  stored in a chest separately (Move 1 / 10 / all, Deposit/Take
  all) like any resource. Gathering a seed with every slot full
  lands it in overflow instead of losing it; planting consumes
  the carried stack (chest seeds must be taken out first);
  harvest checks room for both the crop and the seed stack and
  refuses lossless when full. Save migration: a v99 save's
  `seeds` counts move into the inventory only when the saved
  `inv` has no seed keys, so v100 saves never double-count; the
  derived `seeds` copy is still written for downgrade reads.
- Chest name signs: the chest panel has a name field + Set name
  (max 24 chars, sanitized). The name is painted on a wooden
  sign on the chest front AND back (canvas texture, auto-fit
  text between the battens), shows in the panel title and the
  USE prompt, survives Move (the moved ghost keeps the sign
  readable) and autosaves as the 7th chest array element; old
  saves load unnamed. Clearing the field removes the sign.
  Typing in a name field no longer drives gameplay keys.
- Craft menu categories (Maa): the one long column is now 7
  category dropdowns -- Tools (4), Stations & Metal (8),
  Light & Fire (3), Food & Water (7), Clothes, Armor & Healing
  (7), Home & Storage (6), Farming (2); all 37 recipes
  preserved with their ids/handlers. Tap a category to drop its
  recipes down, tap again to close; one open at a time, none
  open until picked. Flows that send Maa to Craft (missing
  torch/tool, lantern refill) open the right category first.
  Corner X + Close unchanged.
- Demolish moved out of the Build list into the ghost placement
  bar: a red Demolish button is visible in every placement menu
  (building pieces, props, collector, pet house). Tapping it
  switches to demolish aiming; tapping Demolish on a target
  only asks "Are you sure?" with Yes, demolish / No in the bar
  -- nothing is removed on the first tap, No (or Escape) keeps
  aiming, and moving the aim to a different target cancels the
  confirmation. Building-piece buttons always open their ghost
  (cost/reason shown, Place still gated) so Demolish stays
  reachable with empty pockets. All previous demolish guards
  unchanged (load-bearing, smelting furnace, non-empty chest,
  planted plot, refund room, single-use refund).
- Help updated (seed inventory/chest storage, chest names,
  craft categories, demolish confirm). `BUILD_VERSION = 100`,
  labels v100, texture tag `?v=100`, animal bundle requested as
  `assets-animals.js?v=100` after first frame,
  `version.json` = 100.
- Validation: module + both bundles `node --check` OK, 288 IDs
  no duplicates, no `?v=99` tags, no `state.seeds`, no
  `buildDemolish` list entry. Harness on the real extracted
  code 35/35 PASS: seed slot/deposit 3/withdraw 2/deposit-all
  separate/take back, chest sanitize seed stacks, plant
  consumes carried seed, no-seed refusal, harvest crop+seeds,
  full-pack harvest refused lossless, v99 seed migration +
  no-double-count guard, name sanitize/cap/set/clear, sign
  front+back with texture text and readable size, ghost sign
  readable, unnamed chest has no sign, 7 categories
  open/switch/close, demolish first tap only asks (no removal),
  confirm key, Yes/No bar shape, second tap demolishes once,
  bar restored, invalid target never asks. Static checks
  36/36 PASS (category structure/counts, all recipes inside
  dropdowns, demolish placement-bar wiring, save/load name,
  version). No in-game screenshot obtained (headless Chrome
  policy-blocked; live browser not available to this builder)
  -- Maa's Pixel check: gather a seed and see it in Pack, store
  seeds in a chest and take them back, name a chest and read
  the sign front/back + prompt, open Craft and drop each
  category down, ghost-place anything and use the red Demolish
  button + Are you sure? Yes/No, reload save (seeds, chest
  name), v100 label.

## v101 -- furniture and interior (Maa design)

- Table (8 wood + 2 fiber), Chair (5 wood + 2 fiber), Rug
  (8 fiber), Fireplace (18 stone + 6 wood + 2 fuel) and
  Armchair (10 wood + 6 fiber + 2 leather) in Craft -> Home &
  Storage (now 11 recipes) and in Build. All five are ordinary
  ghost deployables: green/red reason, screen-relative arrows,
  Rotate, Level +/-, Place/Cancel, cost only on valid Place,
  demolish from the placement bar with the Are-you-sure confirm
  for half materials back (single-use refund). Cap 64 pieces.
- Rug is flat: no collision, furniture and props may stand on
  it, it may slide under them; rug-on-rug stacking refused.
  Table/chair/fireplace/armchair are solid (floor-aware).
- Chair/armchair: USE sits and rests -- health recovers
  (chair 1.15/s, armchair 1.8/s) and hunger drains at 55%
  while seated; USE, jump, swing or movement stands up;
  taking an attack hit stands you up. Sit pose is a procedural
  overlay (GLB bone overlay + procedural rig), no sit clip.
- Fireplace burns fuel: built lit with 600 s (10 min), USE
  adds 1 wood for +180 s up to 900 s. While lit it gives
  light and warmth, keeps night stalkers off within 6 m like
  a campfire, holds wolves off, and cooks meat/fish/crops
  (nearestCookFireDist = campfire or lit fireplace). Burned
  out: flames/light off, no protection, no cooking until fed.
- Save: `furniture` array (type/x/z/yaw/y/fuel) autosaves;
  old saves load with none. Help updated. `BUILD_VERSION =
  101`, labels v101, texture tag `?v=101`, animal bundle
  requested as `assets-animals.js?v=101`, `version.json` = 101.
- Validation: module + both bundles `node --check` OK, 298 IDs
  no duplicates, no `?v=100` tags. Harness on the real
  extracted code 29/29 PASS: each furniture ghost one material
  layer, placement validation, table-on-rug allowed, rug-on-rug
  refused, overlap refused, placedProps registry, rug walkable
  vs table solid, nearest seat, sit position, chair/armchair
  rest rates, stand-up, fireplace lit on place, cooking via
  fireplace, stalker protection lit vs unlit, add-wood fuel,
  burn-down and burn-out visual off, unlit cannot cook,
  demolish half refund exactly once. Static checks 12/12 PASS
  (Home count, craft/build buttons, listeners, save/load,
  Help, demolish confirm, version). No in-game screenshot
  obtained (headless Chrome policy-blocked; live browser not
  available to this builder) -- Maa's Pixel check: ghost-place
  all five indoors/outdoors (arrows/Rotate/Level), table on
  rug, sit on chair and armchair (pose, rest prompt, stand
  with USE/movement), fireplace light/warmth, cook at it,
  add wood, night-stalker protection, demolish with Are you
  sure?, reload save (furniture + fireplace fuel), v101 label.

## Update v102: gnome raid (Maa design)
- Every few days (first raid day 3, then every 2-4 days) a horn
  warns in the morning and a boat with a red-striped sail lands
  about 10 gnomes on a beach. They spend the day chopping trees,
  smashing rocks/bushes/hemp/mushrooms, killing animals and
  attacking the player up close; everything they gather goes in
  their sacks. Survivors flee back to the boat in the evening
  and sail away; killing all of them sends the boat away empty.
- Gnome model is original procedural geometry from Maa's preview
  (tall red pointed hat, big beard, leather vest, pickaxe, loot
  sack), smooth capsules/spheres, shared materials, no GLB.
  8 HP, 5 damage; Buddy/dragon fight them like any animal, and
  hitting one enrages its neighbours.
- Killing a gnome drops its whole sack as counted loot piles.
  Special drops are luck, never guaranteed (~11% gnome hat,
  ~10% gnome pickaxe, ~10% gnome axe per gnome): the hat is worn
  at once (armor +3, warmth, replaces the fiber hat visual),
  the gnome kirka (pickaxe tier 3) and gnome axe beat metal for
  gathering and damage, gold-tinted in hand. Duplicates melt
  into 2 metal bars. Tools keep their tier in chests (axe meta
  2, pickaxe meta 3) and on the corpse; the hat stays worn like
  clothes. GNOMES row in the HUD counts the raid.
- Save: `gnomeRaid` schedule + `gnomeAxe`/`gnomeHat` autosave;
  old saves default to first raid day 3, and a reload mid-raid
  brings back only the gnomes still alive. Help updated.
  `BUILD_VERSION = 102`, labels v102, texture tag `?v=102`,
  animal bundle requested as `assets-animals.js?v=102`,
  `version.json` = 102.
- Validation: module + both bundles `node --check` OK, 299 IDs
  no duplicates, no `?v=101` tags. Harness on the real extracted
  code 21/21 PASS: model parts/red hat, boat, schedule (no raid
  day 2 / before warn, horn + arrival day 3), boat lands, 10
  ashore, gnomes chop a tree down and sack wood, kill a pig and
  sack meat/leather, attack the player with Buddy aggro, hit
  enrages neighbours, death drops sack counts + special on luck
  roll and none when unlucky, left decrements, collect counted
  loot + hat worn, duplicate hat melts to bars, pickaxe tier 3,
  gnome axe, evening flee/board/sail with next raid in 2-4
  days, reload resumes only survivors. Static checks 17/17
  PASS. No in-game screenshot obtained (headless Chrome
  policy-blocked; live browser not available to this builder)
  -- Maa's Pixel check: horn + boat arrival on day 3, gnome
  look (hat/beard/sack/pickaxe) vs the preview, chopping and
  animal kills, fight with Buddy, sack loot + special drop
  luck, hat worn/armor, evening boat departure, GNOMES row,
  reload mid-raid, v102 label.

## v103 Rust triangles, fence/gate, gnomes break the base

- Triangle Foundation (3 wood + 2 stone), Triangle Floor (4 wood),
  Triangle Roof (3 wood + 2 fiber): equilateral, side = the 3 m
  square side. The ghost snaps a triangle flush onto any slab edge
  of the same kind/level, and a square slab aimed at a triangle
  side snaps onto it rotated -- square-triangle-square honeycomb
  rings around a base, exactly the Rust socket idea. Arrows move
  the aim cell, Rotate prefers an apex direction, Level +/- as
  usual, cost only on valid Place, demolish from the placement bar
  with Are you sure? and half materials back. Triangle slabs are
  walkable, collide at their edges, shelter from rain (roof/floor),
  fade for the indoor camera, and props can stand on them.
  Socket pieces save cx/cz/rot/hp appended to the building row;
  old saves load unchanged. Honest geometry note: walls/doors/
  windows still only stand on axis-aligned square edges, so a
  triangle's free sides take slabs, not walls; triangle floors/
  roofs need a neighbouring slab edge or a wall below.
- Fence (4 wood) and Gate (5 wood + 1 fiber) in the Build menu,
  same ghost/arrows/Rotate/Place flow as everything else. Fence
  stands on bare ground or a foundation/floor edge; gate opens/
  closes with USE, blocks movement/animals/gnomes when closed.
- Gnomes break the base (Maa): fence 60 / gate 70 / window 70 /
  door 80 / wall 120 HP, gnome hits 4 per swing; about half the
  raid targets the base, and a gnome blocked by a wall/fence from
  reaching you chews through it. Warning toast when they start,
  toast + wood in the sack when a piece breaks, no refund. Only
  pieces whose loss orphans nothing are targeted, so raids never
  leave a floating roof. Honeycomb ring + fence is the extra
  protection layer. Piece HP autosaves.
- `BUILD_VERSION = 103`, labels v103, texture tag `?v=103`,
  `version.json` = 103.
- Validation: module + both bundles `node --check` OK, 304 IDs
  no duplicates, no `?v=102` tags. Harness on the real extracted
  geometry/gnome code 18/18 PASS: triangle candidate flush on a
  square edge, shared-edge detection both ways, point-in-triangle
  walk/shelter, square snapped onto a triangle side (square-
  triangle-square), overlap rejected, 4-triangle honeycomb ring
  around one square, triangle floor/roof attach, standalone
  triangle floor without support rejected, gnome picks fence,
  fence breaks after 15 hits and sacks wood, repeat damage no-op,
  wall survives 15 hits at half HP. No in-game screenshot
  obtained (headless Chrome policy-blocked) -- Maa's Pixel check:
  triangle ghost snap on each square side, square on triangle
  side, walk the honeycomb, triangle roof in rain, fence/gate
  ghost on ground + foundation, gate USE open/close, demolish
  Are you sure?, gnome raid chewing fence/wall, reload save
  (triangles, fence, piece HP), v103 label.

## v104 walls on triangle edges

- Wall / Window Wall / Door now snap onto the **free edges of
  triangle foundations and floors** (and rotated-square slabs),
  not only axis-aligned square edges -- Maa asked for walls on
  triangles so the base itself can be designed around them. The
  ghost snaps to the free edge nearest the aim, Rotate chooses
  which side when aiming at the centre, arrows move the aim,
  Level +/- stacks the next storey on the wall below. Shared
  edges (triangle against square/triangle) refuse with a reason;
  cost only on valid Place, demolish from the placement bar with
  Are you sure? and half materials back, load-bearing pieces
  refuse demolish as before.
- A socket wall is the usual 3 m wall mesh turned along the edge
  (cx/cz = edge midpoint, rot = edge direction, same save row as
  v103 socket slabs; old saves load unchanged). It collides,
  blocks line of sight, opens/closes (door, USE), fades for the
  indoor camera (window glass and open doorway stay see-through),
  carries triangle/square floors and roofs above it, and has the
  same gnome health as a grid wall (wall 120 / window 70 /
  door 80) -- gnomes pick, chew and break it the same way.
- A closed triangle house shelters like a square one: enclosed
  slab region (square + triangle slabs flood-filled over shared
  edges), every boundary edge walled, ceiling overhead and a
  closed door in the boundary keeps night stalkers out; an open
  door breaks the protection. Triangle roof/floor overhead keeps
  rain off as before.
- `BUILD_VERSION = 104`, labels v104, texture tag `?v=104`,
  `version.json` = 104.
- Validation: module + both bundles `node --check` OK, 304 IDs
  no duplicates, no `?v=103` tags. Harness on the real extracted
  building/gnome/camera code 43/43 PASS: shared edge refused,
  3 free-edge candidates on a triangle, wall/window/door placed
  on all three edges, duplicate refused, closed wall/door
  collision + line-of-sight, open door passes, nearestDoor,
  stacking on the wall below, load-bearing demolish refusal,
  triRoof carried by triangle-edge walls, rain shelter, closed
  triangle house protection on/off with the door, camera through
  window glass/open doorway vs blocked beside them, save
  roundtrip + no duplicates, gnome picks/damages/breaks a socket
  wall (repeat no-op), demolish refund exactly once, foundation
  demolish blocked by its socket wall, honeycomb square+triangle
  with walls on both free outer edges, grid floor carried by a
  socket wall. No in-game screenshot obtained (headless Chrome
  policy-blocked) -- Maa's Pixel check: wall/window/door ghost
  snap on each triangle side (Rotate at the centre, arrows to
  move), Place + cost, walk into each, door USE open/close,
  stack a second storey, triRoof on top, rain/stalker shelter
  inside a closed triangle house, demolish Are you sure?,
  gnome raid chewing a triangle-edge wall, reload save, v104
  label.

## v105 boot crash + stale-cache fix

- Root cause of Maa's LOAD FAILED screenshot ("Cannot read
  properties of undefined (reading 'toFixed')", label still
  showing the stale static v100): the v102 gnome-specials edit
  put a `//` comment in the middle of two long lines, so
  everything after it on those lines was commented out -- the
  state defaults for sword/greatsword/spear/backpack/torch/
  lantern/rod/waterskin/health/hunger/thirst/**warmth** and the
  matching save-load assignments (plus `state.view` behind a v85
  comment). `state.warmth` was therefore undefined (warmth was
  never saved either) and the first `refreshHUD()` after
  `load()` crashed boot on every load of v102-v104. The static
  HTML labels had also not been bumped since v100, which made
  the crashing build look like a cached v100.
- Fix: comment-swallowed code restored on its own lines (audit:
  no other code hides behind a `//` comment), warmth now saved
  and loaded, health/hunger/thirst/warmth/day/yaw/cycle and all
  inventory counts are finite-sanitized on load, and every
  formatted number goes through `fmt()` so a missing/NaN field
  can never crash on `toFixed` again (the only remaining
  `toFixed` in the game code is inside `fmt`).
- Cache/version escape: the tiny pre-module boot script now
  fetches `version.json` (no-store + cache-busting query)
  **before** textures/world/save boot, sets the version labels
  itself, and if a newer build exists it replaces the URL with
  `?v=<latest>&cb=<now>` (sessionStorage loop guard) -- a stale
  cached page that knows this check escapes on its own even if
  the game module would crash. RELOAD GAME also cache-busts
  instead of a plain reload, the module update check does the
  same, and no-cache meta tags ask the browser to revalidate
  the HTML. Note: a page cached from before v105 cannot learn
  the new check; it needs one cache-busting link
  (`?v=105&cb=...`) or the GitHub Pages 10-minute cache to
  expire.
- `BUILD_VERSION = 105`, static + boot-set labels v105,
  texture tag `?v=105`, `version.json` = 105.

## v106 roof on one wall

- Maa: a roof over the walls of a triangle foundation was refused
  with "Needs walls below (at least 2 sides)". Roofs now follow the
  v75 floor rule -- **one support wall below is enough**, square
  and triangle roofs alike; no wall at all is still unsupported,
  even next to another roof, so roofs cannot cantilever into the
  air. Blocked reason reads "Needs one wall below".
- `wallBelowSlab` also counts a triangle-edge wall running
  diagonally under a square slab's footprint (segment clipped
  against the convex footprint, > 0.1 m inside), not only walls
  coinciding with a slab edge -- that is the exact triangle-
  foundation case, where the diagonal walls never match a square
  roof edge. Floors share the helper, so a square/triangle floor
  over a diagonal wall works the same way.
- Demolish follows the support rule through `canDemolish`: the
  sole wall under a roof cannot be demolished (and gnomes only
  target pieces whose loss orphans nothing), one of two walls can.
  Rain shelter unchanged: square roof grid cell and triangle roof
  footprint both keep the player dry via `shelteredAt`.
- Help and build-menu roof text updated. `BUILD_VERSION = 106`,
  static + boot-set labels v106, texture tag `?v=106`,
  `version.json` = 106. Save format unchanged.

## v107 simple co-op (up to 4 players)

- Maa approved: simple co-op first, up to 4 players, host shares a
  code, everyone keeps their own inventory/character, shared base
  and world on the host's device.
- Title screen HOST CO-OP / JOIN CO-OP (always visible, also for a
  brand-new guest), name field, 6-letter code, invite link
  `?join=CODE`, player roster, co-op pill in game, pause-menu Co-op
  entry, Leave (guest reloads back to their own island; host ends
  the session and keeps playing singleplayer).
- Signalling: free PeerJS public broker (0.peerjs.com, no account,
  no paid server), library loaded lazily from unpkg/jsdelivr only
  when co-op is opened. The broker is a community service with no
  SLA and manual peer IDs can collide (host retries with a new
  code). Fallback: manual invite/answer code exchange over raw
  WebRTC with no broker at all. STUN only, no TURN relay -- strict
  NAT / some mobile carriers can still block a direct connection;
  the UI says so and suggests Wi-Fi or the manual invite.
- Host-authoritative sync: player transforms 10 Hz with name-label
  avatars (simple stylized figures, not the full GLB character),
  static world snapshot (buildings incl. triangles/fence/gate,
  campfires, furnaces, anvils, workbenches, collectors, furniture,
  chests with contents/names, garden plots, bed/bag) on change,
  animals/loot/time/weather 5 Hz, gather nodes 1 Hz. Guest building,
  demolish, chest/farm edits sync through the static snapshot
  (simultaneous edits are last-writer-wins); guest combat, gathering
  and loot pickup are intents the host validates and applies, loot
  is granted only on host confirmation.
- Guest save protection: a guest never writes the host's world into
  their own singleplayer save -- save() merges only personal fields
  (inventory, tools, health, look, pet) into the pre-join backup, so
  gains are kept and the guest's own island/base is untouched. A
  brand-new guest gets an empty own island plus their gains.
- Limits (first version, stated in Help): animals hunt the host
  (hostile ones can still bite a guest standing next to them),
  guest pet/cave/stalker/gnome simulation runs on the host only,
  remote avatars are simple figures, no chat, no host migration --
  if the host leaves, co-op ends.
- Validation: module + boot script + both bundles `node --check`
  OK, 327 element IDs no duplicates, no `?v=106` tags. Simulated
  two-peer harness on the real extracted co-op code 20/20 PASS:
  join + id assignment, guest sees host base, spawn near host,
  roster, transform both ways with avatar, guest building adopted
  by host with no echo loop, guest sword hit (pig 10 -> 6), gather
  node damage, loot mirror + host-confirmed grant, guest save keeps
  own base while inventory gains persist, 5th player refused,
  manual code encode/decode, code alphabet, damage table. No
  in-game screenshot (headless Chrome policy-blocked) and no real
  two-device WebRTC session was run -- Maa's Pixel + a friend's
  phone is the real test: host code, join, see each other move,
  build/demolish, chest, fight/loot, leave, v107 label.
- `BUILD_VERSION = 107` (both scripts), static + boot-set labels
  v107, texture tag `?v=107`, `version.json` = 107. Save format
  unchanged for singleplayer.

## v108 readable How to Play + first tools from ground pickups

- Maa approved: How to Play restructured into headed categories
  (Start here / Controls / Inventory / Survive / Animals & dangers /
  Armor / Building / Furniture-storage-farming / Companion / Metal &
  cave / Death / Co-op / Sound & credits) with short bullet lines
  instead of long paragraphs. Credits retained in Help.
- Bare hands can no longer break trees or rocks: trees need an axe
  equipped (auto-switch from hotbar), rocks need a pickaxe (kirka);
  clear toast + context prompt say what is needed and where the
  first materials come from. Axe/kirka owned but in the backpack
  prompts to put it on the hotbar. Soft gathering (berries, hemp,
  mushrooms) still works by hand. Existing players with tools are
  unaffected; save format unchanged.
- New ground pickups (instanced, own seeded RNG appended after all
  existing nodes so world generation, old node indices and co-op
  sync order do not shift; both v108 peers generate identical
  pickups and the host node broadcast covers them): 70 stick piles
  (+2 wood), 60 small-stone piles (+2 stone), 28 beach driftwood
  (+3 wood, sun-bleached logs), guaranteed piles near the
  south-beach spawn, hand-gathered with SWING, respawn 90 s
  (driftwood 120 s), no collision, prompt shows yield, pickups win
  the prompt over a trunk/rock behind them and never auto-equip a
  tool. Gnomes skip pickups. Guest gather intents carry slot/tool
  flags and the host validates the tool rule.
- New-player path: sticks/driftwood + small stones + hemp ->
  Stone Axe (3 stone + 2 wood + 1 fiber) -> chop trees; same for
  the stone kirka -> mine rocks.
- Validation: module + boot script + both bundles `node --check`
  OK, 328 element IDs no duplicates. Harness on the real extracted
  `doGather` 22/22 PASS: bare-hand tree/rock blocked with hp and
  inventory unchanged, sticks +2, 2x small stones +4, hemp/berry/
  mushroom by hand, shipped axe recipe, crafted axe auto-equips
  and chops (+2), driftwood +3 by hand, kirka auto-equips and
  mines, backpack-axe hotbar message, help categories/short lines/
  credits, co-op flags + host validation, gnome skip, version
  labels. No in-game screenshot (headless Chrome policy-blocked)
  and boot to first frame not executed -- Maa's Pixel check: v108
  label, How to Play readability, sticks/stones/driftwood look and
  prompt near spawn, bare-hand tree/rock message, craft first axe.
- `BUILD_VERSION = 108` (both scripts), static + boot-set labels
  v108, texture tag `?v=108`, `version.json` = 108.

## v109 ground pickups crouch-reach like berries

- Maa: driftwood and the other ground pickups (sticks, small
  stones) must animate like berry gathering -- crouch and reach
  down to pick from the ground, not a hand hit. Root cause: the
  pickup nodes carry type wood/stone, and `doGather` chose the
  'chop' GLB action by node type, so sticks/driftwood/pebbles got
  the overhead chop while berries (type berry) got 'pick'
  (Pick up (ground) clip). Fix: a `gatherKind` ('pick' | 'chop')
  set in `doGather` -- pickups and soft nodes (berry/fiber/
  mushroom) are 'pick', trees/rocks/ore stay 'chop' -- and passed
  to `playGlbAction`, so all three pickups now play the same
  Pick up (ground) clip as berries, with no chop overlay.
- Same pose in the other views: the procedural fallback rig
  crouches (hips dip 0.34 m, knees bend, torso leans, right arm
  reaches down-forward) instead of the overhead chop arc, and the
  first-person viewmodel reaches down-forward instead of chopping.
  `gatherKind` resets to 'chop' when the gather anim ends;
  doSwing (animals/air) and fishing cast/reel set 'chop'
  explicitly, so no pick pose leaks into combat or drinking.
- Input unchanged: pickups still gather with SWING, prompt still
  "Gather sticks (+2 wood) by hand - SWING". Gains, respawn,
  bare-hand tree/rock block and save format unchanged. Co-op
  remote avatars never showed a gather animation (berries
  included) and still do not.
- Validation: boot script + module + both bundles `node --check`
  OK (inline script 0 is the importmap JSON), 328 element IDs no
  duplicates. Harness on the real extracted `doGather` 24/24
  PASS: sticks/small stones/driftwood glb 'pick' + gatherKind
  'pick' with gains +2/+2/+3 and depletion, berry/fiber/mushroom
  unchanged 'pick' +2/+1/+3, bare-hand tree/rock still blocked
  (hp/inventory unchanged, chop-kind attempt), axe tree chops
  +2, ore without kirka blocked, procedural crouch + viewmodel
  reach branches present, kind reset, SWING prompt kept, version
  labels. No in-game screenshot (headless Chrome policy-blocked)
  and boot to first frame not executed -- Maa's Pixel check: v109
  label, sticks/stones/driftwood crouch-reach like berries in
  third person (and first person), berries unchanged, bare-hand
  tree still refused.
- `BUILD_VERSION = 109` (both scripts), static labels v109,
  texture tag `?v=109`, `version.json` = 109.

## v110 Help categories dropdown like Craft

- Maa: the Help (How to Play) categories get the same drop-down
  menu as the Craft categories. The 13 v108 categories (Start
  here, Controls, Inventory & crafting, Survive, Animals &
  dangers, Armor & healing, Building & home, Furniture/storage/
  farming, Companion, Metal & cave, Death & respawn, Co-op,
  Sound & credits) are now full-width category buttons with a
  tip count and chevron, mirroring `.craftCatBtn` styling with a
  52 px minimum tap target. Tap a category and its tips drop
  down; tap it again to close; one open at a time; none open
  until Maa picks one -- exactly the v100 Craft behaviour
  (`openHelpCategory` mirrors `openCraftCategory`, aria-expanded/
  aria-controls wired the same way).
- Content preserved verbatim: all 112 short bullet tips, the
  Sound & credits lines (Freesound CC0, Poly Haven CC0,
  Quaternius CC0, Polyfork CC BY 4.0) and the character
  diagnostic line (now inside the Sound & credits dropdown).
  Only additions are the "Tap a category to drop its tips down"
  hint and per-category tip counts. Corner X and Close button
  unchanged; panel width/max-height unchanged, so the closed
  category list is far shorter than the old full text wall.
- Validation: boot script + module + both bundles `node --check`
  OK (inline script 0 is the importmap JSON), 354 element IDs no
  duplicates. Harness 25/25 PASS: help text byte-identical to
  v109 apart from the hint/counts, 112 tips and credits present,
  13 buttons/bodies all closed with aria-expanded=false
  initially, extracted toggle code driven through stub DOM --
  tap opens only that category, tapping another switches (one
  open), tapping the open one closes it, every category opens
  alone, invalid key closes all; Craft categories untouched;
  version labels. No in-game screenshot (headless Chrome
  policy-blocked) and boot to first frame not executed -- Maa's
  Pixel check: v110 label, Help opens with all categories
  closed, tap each category open/closed, Sound & credits
  readable, corner X closes.
- `BUILD_VERSION = 110` (both scripts), static labels v110,
  texture tag `?v=110`, `version.json` = 110.

## v111 trees & nature manual detailing

- Maa approved detailing trees/nature toward the preview picture
  (AI preview, in-game simpler): palms get 16 fronds in three
  tiers (spear fronds up, mid crown out, lower skirt drooping,
  skirt shorter) with a longer droop arc and wider leaflets;
  leafy trees get five branches and six varied canopy lobes
  (was three/four) with a lumpier displaced silhouette; bushes
  get denser rosettes of bigger leaves (8-10 per cluster, was
  5-7); grass 7200 -> 9000 tufts with a fuller blade texture
  and wider tufts; ferns 820 -> 1050 with 11-frond crowns
  (was 8). Distinct species tones, wind sway, gather nodes,
  collision, depletion/respawn and save format unchanged --
  every tree/bush is still a real gather node, no fake decor.
- Performance measured, not guessed: frond 134 -> 144 tris,
  canopy 180 tris, bush 2961 -> 2288 tris (2-triangle kite
  leaves and cheaper hidden twigs pay for the extra leaves).
  Allocated vegetation total ~658,916 -> ~652,228 tris
  (-1.0%) despite more fronds/lobes/grass/ferns. Auto-quality
  density steps strengthened (1/0.7/0.45/0.28) and foliage
  (frond/canopy/bush leaf) stops casting shadows from tier 2;
  gatherable trees/bushes are never density-hidden.
- Validation: boot script + module + both bundles
  `node --check` OK (inline script 0 is the importmap JSON;
  a comment-hidden `.forEach` in the six-lobe edit was caught
  by this check and fixed), 354 element IDs no duplicates.
  Harness 25/25 PASS: geometry triangle census and totals,
  bush bounding box, all three palm/leafy sites allocate and
  index 16 fronds / 6 lobes / 5 branches with no stale x13,
  grass/fern counts, density tiers 0/2/3 incl. foliage shadow
  off at tier 2, extracted `doGather` (axe palm chop +2,
  depletion hides + respawn, bush hand-gather +1/360 s,
  berry +2) and extracted collision (alive trunk pushes the
  player out to collR+PLAYER_R, depleted node does not
  collide). No in-game screenshot (headless Chrome
  policy-blocked) and boot to first frame not executed --
  Maa's Pixel check: v111 label, palm crown tiers/drooping
  skirt, leafy crown fullness, bush leafiness, grass/fern
  density, smoothness in the densest forest view, chopping a
  palm and a leafy tree, gathering a bush.
- `BUILD_VERSION = 111` (both scripts), static labels v111,
  texture tag `?v=111`, `version.json` = 111.

## v112 -- Blender trees (own models)

- Palm, leafy tree, bush and rock modelled by Badman in Blender
  (Maa approved the render preview first), LOD1 GLBs base64 in
  `assets-trees.js` (4,106,760 B), loaded lazily after the first
  frame like the animals; procedural vegetation is the far LOD
  and the load-failure fallback, never rendered beside the
  Blender model (setNodeVisible renders one part set or the
  other via node.blenderActive).
- Distance/quality LOD: nearest nodes per species swap to the
  Blender model every 0.5 s -- caps palm/leafy/bush/rock
  14/12/10/10 at tier 0 down to 3/3/3/3 at tier 3, range
  42 m down to 22 m with 6 m hysteresis. Tier-0 Blender
  triangle estimate ~388k (palm 10,253 / leafy 7,014 /
  bush 13,687 / rock 2,350 tris per model); foliage stops
  casting shadows from tier 2.
- Alpha-cutout leaf cards (no transparent sorting), wind/trip
  sway shader on foliage, v56 species tones as instance
  colours; fiber bushes do not wear the berry submesh.
  Gather/collision/depletion/respawn/save unchanged.
- Validation: node --check on boot script, module and all
  three bundles; 354 IDs no duplicates; harness 18/18 PASS on
  extracted setNodeVisible/LOD manager (caps, no double
  render, depleted hides both, respawn/shake restore Blender,
  far = all old LOD, tier-3 caps, hemp/ore/pickups untouched,
  transform scales, tri estimate); bundle base64 verified
  byte-identical to the source GLBs. No in-game screenshot
  (headless Chrome policy-blocked), boot to first frame not
  executed -- Maa's Pixel check: v112 label, Blender palm/
  leafy/bush/rock up close, swap smoothness walking through
  forest, chopping/gathering each, smoothness in densest view.
- `BUILD_VERSION = 112` (both scripts), static labels v112,
  texture tag `?v=112`, `version.json` = 112.

## v113 -- Blender-only trees, grey canopy fix, performance

- Maa screenshot v112: suspicious grey slabs in tree canopies.
  Cause: Maa's Pixel does not decode embedded GLB textures (label
  'GLB male (no tex)'); the alpha leaf-cluster cards lost their
  alpha map and rendered as solid grey/white plates. Fix: game
  GLBs are now textureless (explicit material colours + vertex
  colours, `make_game_bundle.py`), and the leaf-cluster alpha
  texture is generated on a canvas in index.html -- cards can
  never render as grey slabs. Alpha proof: 53% fully transparent.
- Maa approved removing the old procedural palm/leafy/bush/rock
  models completely: no fallback layer. Every such node renders
  Blender near LOD1 or far LOD2 (new, `make_lod2.py`: palm 1,405 /
  leafy 1,196 / bush 480 / rock 784 tris; individual leaf cards
  and berry/coconut spheres dropped far away). Seeded layout
  preserved (RNG calls kept), gather/collision/save unchanged.
- Maa reported low FPS in v112; smoothness over detail distance:
  near caps palm/leafy/bush/rock 7/6/5/5 at tier 0 down to 2/2/2/2
  at tier 3 (was 14/12/10/10), near radius 24 m down to 15 m
  (was 42-22 m), far LOD2 hidden past 85/65/50 m on tiers 1-3,
  foliage and far LOD never cast shadows (near trunks/rocks only,
  tier < 2), alphaTest 0.5, auto-quality reacts in 2 s below
  48 fps (two tiers below 28 fps), pixel ratio capped 1.75.
- Estimates (all 312 nodes, worst case): vegetation tris tier 0
  ~441k, tier 1 ~393k, tier 2 ~305k, tier 3 ~233k; instanced
  draw calls ~22 for all trees/bushes/rocks. Bundle
  assets-trees.js 3,493,327 B (LOD1+LOD2, was 4,106,760 B LOD1
  only with dead texture bytes).
- Validation: node --check boot/module/bundles; 354 IDs no
  duplicates; harness 12/12 PASS (caps per tier, tri budgets,
  depleted hidden, canvas alpha, foliage shadow off, old
  procedural models gone, v113 labels); LOD2 Cycles preview
  inspected. No in-game screenshot (headless Chrome
  policy-blocked), boot to first frame not executed -- Maa's
  Pixel check: v113 label, no grey slabs in canopies, FPS in
  forest, near/far swap pop-in, chopping/gathering each species.
- `BUILD_VERSION = 113` (both scripts), static labels v113,
  texture tag `?v=113`, `version.json` = 113.

## v114 -- boot crash fix (O_PALMS)

- Maa screenshot v113: LOAD FAILED, `O_PALMS is not defined`.
  Cause: v113 removed the old procedural instanced meshes and
  their count constants, but the outer-ring node loops still read
  O_PALMS/O_LEAFY/O_ROCKS/O_BUSH. Counts restored (18/18/16/12,
  seeded layout unchanged); stray `vidx` references in the bush
  colour code and a stray `def.rug` in pet-house validation also
  removed.
- Audit: ESLint no-undef over boot script + game module = 0
  (browser globals declared); node --check boot/module/all
  bundles OK.
- Boot executed in a jsdom harness (fake WebGL renderer/canvas,
  real shipped code order: boot script, textures bundle, module
  top-level await through animate()): completed, title label
  v114, 564 gather nodes (palm 68, leafy 62, rock 42, ore 18,
  hemp 48, berry 32, bush 108, mushroom 28, sticks 70, small
  stones 60, driftwood 28), outer ring placed 18/18 palms/leafy.
  Character GLB fell back in jsdom only (atob difference), not a
  game defect. No in-game screenshot (headless Chrome
  policy-blocked) -- Maa's Pixel check: game opens past title,
  v114 label, no grey slabs, FPS in forest.
- `BUILD_VERSION = 114` (both scripts), static labels v114,
  texture tag `?v=114`, `version.json` = 114.

## v115 -- Blender trees stop looking plasticine

- Maa screenshot v114: Blender palm/leafy/bush/rock looked pale,
  smooth and plasticine. Cause: textureless game GLBs with flat
  colours -- the baseColorFactors were linear values that display
  pale, instance tones multiplied above 1, and low roughness
  (0.58-0.68 foliage) gave a plastic sheen.
- Fix: canvas-generated surface detail in index.html (Maa's Pixel
  does not decode embedded GLB textures, same reason as the v113
  leaf-cluster alpha): 512px bark (deep vertical fissures, ridge
  plates, knots, moss flecks), palm trunk (ring bands ~18 cm apart,
  diamond leaf scars, fibres), rock (mineral patches, cracks with
  lit edges, moss cushions), 256px leaf/dead-frond vein detail.
  Assigned by material name with bump from the same canvas, repeat
  scaled to the tube UVs (palm trunk v~26), roughness 0.92-1.0,
  low envMapIntensity, rock flatShading (faceted, not a blob),
  instance tones capped below 1, leaf-cluster leaves darkened.
  Game GLB factors darkened too (linear values) and roughness
  raised in make_game_bundle.py; bundle rebuilt, geometry and
  tri counts unchanged (draw calls 22, caps/LOD/FPS work from
  v113 untouched; five small shared canvas textures generated once).
- Preview: renders/preview-v115.png (Blender Cycles, game LOD1 GLBs
  with the same canvas textures rasterised to
  renders/v115-textures/*.png) inspected -- dark fissured bark,
  ringed palm trunk, faceted mossy rock, deep-green foliage.
  Cluster cards still read as shards in Cycles dithered alpha;
  in game they are alphaTest cutout as before.
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 354 IDs, no duplicates; jsdom boot harness executed
  shipped order to ready title (v115 label, 564 nodes) and drove
  initBlenderTrees with the real assets-trees.js: ready, 22 draw
  calls, every bark/palm/rock/leaf/frond/dead/cluster material
  has a map (bump on all but cluster), rock flat, roughness
  0.92-1.0. No in-game screenshot (headless Chrome policy-blocked)
  -- Maa's Pixel check: v115 label, trunks/rock/foliage no longer
  pale plasticine, FPS in forest unchanged.
- `BUILD_VERSION = 115` (both scripts), static labels v115,
  texture tag `?v=115`, `version.json` = 115.

## v116 -- Drop items, grey canopy shards fixed, leaner FPS profile

Maa (v115 screenshot): "Lisa aga oleks vaja voimalust ka hotbarilt
asju droppida, puud on jalle hallide asjadega ja mang ei jookse
vaga hasti, fps tundub endiselt madal" -- add dropping, including
from the hotbar; trees again have grey things; FPS still low.

- Drop items: long-press a hotbar item (450 ms, plain tap still
  uses/equips/eats) or select an item in Pack and tap "Drop
  selected item"; a compact bar above the hotbar offers Drop 1 /
  Drop 10 / Drop all (tools: Drop it). The pile lands 1.15 m in
  front of the player, merges into a nearby dropped pile of the
  same item, and USE picks it back up (prompt shows the count).
  Tools drop too and keep tier/charges via the chest meta pattern
  (metal axe stays metal, waterskin keeps charges); a duplicate
  tool stays on the ground with a toast. Dropped piles persist in
  the save (30 min life) and sync in co-op: a guest sends a
  dropItem intent, the host validates and spawns the authoritative
  pile; dynamic loot rows and grants carry tool meta. Help gained
  a Drop tip (Inventory 8 tips).
- Grey canopy shards, root cause: glTF materials without
  metallicFactor default to metalness 1 in Three.js. v115 set
  metalness 0 on bark/leaf/rock detail materials but the
  leaf-cluster alpha cards (and berries) kept metalness 1, so the
  cards mirrored the grey sky environment map -- the pale grey
  shards in Maa's screenshot. v116 forces metalness 0 on every
  Blender tree material at clone time, tints cluster cards
  leaf-green with envMapIntensity 0.1, denser cluster texture
  (680 leaves, alphaTest 0.4, anisotropy 8).
- Performance (aggressive): start pixel ratio 1.5 (was 2), quality
  tiers 1.5/1.25/1.0/0.85; auto-quality checks every 1.5 s, drops
  a tier below 50 fps and two tiers below 30; phone shadow map
  1024 (was 1536), shadow camera +-30 m, tier shadow sizes
  768/640/512; grass 9000 -> 5200, ferns 1050 -> 700, vegetation
  density factors 1/0.6/0.35/0.2; Blender near caps palm/leafy/
  bush/rock 5/4/3/4 (was 7/6/5/5), near range 20 m (was 24), far
  LOD cutoff 70 m at tier 0 (was unlimited); water/sky shader
  quality lowered per tier. Worst-case near vegetation triangles
  ~194k -> ~130k (-33%) before the far cutoff.
- Validation: node --check all inline scripts and bundles; ESLint
  no-undef 0 (boot + module); jsdom harness executed boot in
  shipped order to ready title (v116, 564 nodes, pixel ratio 1.5),
  parsed the real tree bundle (all materials metalness 0, cluster
  map present), and drove drop 10/merge/all, USE pickup, metal
  axe and waterskin drop/pickup with meta, duplicate-tool stays,
  save contains dropped piles, drop-bar buttons, co-op loot rows:
  26/26 PASS. No in-game screenshot (headless Chrome
  policy-blocked) -- Maa's Pixel check: v116 label, canopy without
  grey shards, FPS in forest, long-press hotbar drop + Pack drop,
  pile prompt/USE pickup, near/far pop-in.
- `BUILD_VERSION = 116` (both scripts), static labels v116,
  texture tag `?v=116`, `version.json` = 116.

## v117 -- Grey canopy shards, real root cause: white sheen

Maa (v116 screenshot): pale grey shards still at canopy edges and
on palm fronds. The v116 metalness theory was wrong/incomplete:
the Blender leaf materials (Leaves, PalmFronds, LeafClusterAlpha)
carry `KHR_materials_sheen` with a WHITE sheen colour, so
GLTFLoader built MeshPhysicalMaterial with sheen 1 and
grazing-angle foliage lit up pale grey-white. Fixes, layered:
- `make_game_bundle.py` strips all `KHR_materials_*` extensions
  from the game GLBs (assets-trees.js rebuilt, 3,491,737 B) and
  raises the cluster alpha cutoff to 0.58.
- Runtime rebuilds every tree material fresh instead of cloning
  the GLB material: foliage is plain MeshLambertMaterial (diffuse
  only -- no sheen, specular, env map or metalness can exist),
  bark/rock/berries/coconut fresh MeshStandardMaterial,
  metalness 0, low env.
- Foliage classified by material name: the old mesh-name regex
  missed "Leaves" (no "leaf" substring, so solid leaves kept
  env/specular Standard material and cast shadows) and matched
  "LeafyTrunk" (leafy bark lost its bump).
- Cluster canvas texture darker (no pale leaves, dark outline
  dilation so mipmapped rims bleed dark), alphaTest 0.58, near-
  uniform smaller leaves (centre-dense texture made solid opaque
  triangles); near-LOD cluster cards (single huge GLB triangles)
  are broken at runtime into 4 shrunk sub-triangles each so the
  silhouette reads as foliage, not shards (leafy near 7,014 ->
  8,802 tris, bush 13,687 -> 14,227; far LOD unchanged); leaf
  detail texture darker (pale vein streaks gone); foliage
  instance tones slightly up so the canopy is not black in rain.
- Performance: Lambert foliage is cheaper than Physical; solid
  leaves no longer cast shadows. Caps/LOD/pixel ratio unchanged.
- Validation: node --check all scripts/bundles; ESLint no-undef
  0; 361 IDs, no dupes; jsdom boot executed in shipped order to
  ready title (v117, 564 nodes), real tree bundle parsed: 22
  materials, zero MeshPhysicalMaterial, sheen 0 everywhere,
  foliage Lambert, cluster alphaTest 0.58, bark/rock Standard
  with bump; drop regression 29/29 PASS (spawn tree tris 232,328). Close Blender preview
  render: ~/workspace/blender-models/trees/renders/preview-v117.png.
  No in-game screenshot (headless Chrome policy-blocked) -- Maa's
  Pixel check: v117 label, canopy/frond edges without pale grey
  shards in sun and rain, FPS in forest.
- `BUILD_VERSION = 117` (both scripts), static labels v117,
  texture tag `?v=117`, `version.json` = 117.

## v118 -- Black canopies in rain brightened, no grey sheen back

Maa (v117 screenshot, rainy midday): "Puud on mustad" -- the trees
are black. Root cause was stacked dark multipliers: very dark green
vertex colours (solid-leaf mean g ~0.16 linear) x dark canvas maps
(cluster leaves g 31-74) x below-1 instance tones x rain-dimmed sun/
hemisphere, with half of every canopy facing away from the light.
Fixes, layered, foliage stays plain Lambert (no sheen/specular/env/
metalness path back to pale grey shards):
- Cluster canvas leaves brightened to saturated mid greens
  (r 24-58, g 82-146, b 22-48) with a dark-green outline so mipmapped
  rims bleed green; single-leaf detail map brightened green-dominant
  (the v117 darkening was unnecessary once white sheen was removed).
- Foliage instance tones raised to around 1 (green dominant), and
  material colour multipliers restore albedo over the dark vertex
  colours: solid leaves/fronds 1.55/1.85/1.35, cluster cards
  1.08/1.12/1.02, dead fronds 1.25/1.2/1.1.
- Slight green Lambert emissive (0x1d3d16, dead fronds 0x2a1d0c)
  scaled by daylight and cloud in updateSky -- 0.68 at rainy midday,
  0.33 clear midday, exactly 0 at night and in the cave -- faking
  leaf translucency under overcast sky without night glow.
- Foliage normals blended toward world up at load (cluster 0.55,
  leaves 0.42, palm fronds 0.38, dead fronds 0.3), the classic
  sky-lit canopy trick; geometry/tri counts/draw calls unchanged.
- Rain lighting gentler: sun cloud dimming 0.72 -> 0.58, hemisphere
  (0.34 + dayT*0.48) with cloud dimming 0.22 -> 0.05 and a green
  ground bounce (0x71865a by day), exposure cloud penalty 0.07 ->
  0.02. Rainy midday now sun 1.28, hemi 0.78, exposure 1.12.
- Preview: ~/workspace/blender-models/trees/renders/preview-v118.png
  (Blender Cycles, game LOD1 GLBs, v118 textures/tints/emission/
  normals-up mirrored, rain-diffused sun + grey overcast world),
  inspected -- palm, leafy canopy and bush read green, not black
  and not grey. Lighting differs from the game; not a screenshot.
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes, no stale v117 labels/tags; jsdom
  boot executed in shipped order to ready title (v118 label, 564
  nodes), real tree bundle parsed (22 materials, zero
  MeshPhysicalMaterial, sheen 0, foliage Lambert, cluster alphaTest
  0.58), rain/clear/night updateSky checks PASS (emissive 0.68 rain
  midday, 0 at night; foliage mean normal Y 0.73-0.94). No in-game
  screenshot (headless Chrome policy-blocked) -- Maa's Pixel check:
  v118 label, canopies green in rain and sun without grey shards,
  no foliage glow at night, FPS unchanged.
- `BUILD_VERSION = 118` (both scripts), static labels v118,
  texture tag `?v=118`, `version.json` = 118.

## v119 -- Cartoon trees made natural: olive palette, canopy depth

Maa's v118 rain screenshot: trees read as flat saturated cartoon
green. The v118 black-canopy rescue stacked pure-green texture x
>1 green instance tones x 1.85 green material boost x strong
emissive (0.68 rain) x up-blended normals, erasing all modelling.
v119 keeps the no-grey/no-black floor but desaturates and adds
depth, foliage still plain Lambert (no sheen/specular/env/
metalness path back to grey shards):
- Cluster canvas palette: deep moss / olive / yellow-olive / muted
  sage / occasional dry leaf (mean RGB 60/86/38, saturation proxy
  0.55 vs v118 35/91/30 at 0.67), shaded half + lit tip per leaf,
  fine mottling, more twiggy branchlets, fewer airier leaves
  (840 attempts, coverage 0.68). Single-leaf map olive/khaki with
  muted vein and brown flecks.
- Instance tones desaturated olive/yellow-olive with per-tree
  luminance spread (leafy three families: olive, yellow-olive,
  deep moss); trunk/rock tones darker warm-cool variation.
- Baked canopy depth AO in vertex colours at load
  (applyFoliageDepthAO): inner/low 0.70 -> outer/high 1.14 with
  warm lit rim / cool shade, 10 foliage meshes; geometry, tri
  counts and draw calls unchanged.
- Material multipliers gentler and less green-skewed (solid
  1.48/1.60/1.26, cluster 1.08/1.12/1.0); emissive reduced
  (rain midday 0.38, clear 0.16, night/cave 0); normals up-blend
  reduced (cluster 0.38, leaves 0.30, palm 0.27, dead 0.22).
- Trunk contrast: darker greyer bark with lit ridge edges, deeper
  palm ring grooves; grading a touch deeper (rain sun cloud
  dimming 0.62, desaturated ground bounce 0x667354, exposure
  0.92 + dayT*0.18 - cloud*0.03; rain midday sun 1.16, hemi 0.78,
  exposure 1.07).
- Previews: ~/workspace/blender-models/trees/renders/
  preview-v119-rain.png and preview-v119-sun.png (Blender Cycles,
  game LOD1 GLBs, v119 canvas textures rasterised to
  renders/v119-textures/, tints/AO/emissive/normals mirrored),
  inspected -- olive canopies with inner shade and lit rim in
  rain and sun, not cartoon, not black, no grey. Lighting differs
  from the game; not screenshots.
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes, no stale v118 labels/tags; jsdom
  boot executed in shipped order to ready title (v119 label, 564
  nodes), real tree bundle parsed (22 materials, zero
  MeshPhysicalMaterial, sheen 0, foliage Lambert, cluster
  alphaTest 0.58, foliageAO 0.70-1.14 over 10 meshes), rain/
  clear/night updateSky checks PASS (emissive 0.38 rain, 0.16
  clear, 0 night). No in-game screenshot (headless Chrome
  policy-blocked) -- Maa's Pixel check: v119 label, trees natural
  olive in rain and sun (not cartoon, not black, no grey shards),
  trunk contrast, FPS unchanged.
- `BUILD_VERSION = 119` (both scripts), static labels v119,
  texture tag `?v=119`, `version.json` = 119.

## v120 -- Hemp plants leafy again: bushy olive, not mint sticks

Maa's v119 screenshot: hemp read as tall sparse mint sticks. Root
cause: hemp nodes only ever received their stem instanced part --
the leaf part was never added (inner and outer ring alike), so only
bare stalks rendered. The old leaf geometry was also ~5,000
tris/plant (~7,600 with stems), too heavy to restore as-is with FPS
already low, so the plant is rebuilt bushy and cheap:
- Every hemp node (48: 30 inner + 18 outer) now carries BOTH stem
  and leaf parts at the same transform, so gather/deplete/respawn/
  shake move the whole plant together. Outer-ring instance tones
  are actually set now too (they were computed and discarded).
- Six leaning stems, fans from low nodes (t=0.14) to a top fan,
  54 palmate fans / ~348 broad olive leaflets per plant overlapping
  so no bare stick shows; ~1.72-1.80 m tall, ~2.13-2.19 m wide
  before instance scale (0.92-1.0 x/z, 0.94-1.02 y).
- Natural yellow-olive/sage palette: darker olive canvas leaf
  texture, vertex hue ~0.24, warm instance tones (blue channel
  well below green), brown-olive stems, matte materials with low
  env intensity -- distinct from yellow-green grass, emerald
  bushes and dark-teal ferns, never mint.
- Performance: 2,022 tris/plant worst variant (630 stem + 1,392
  leaf), 97,056 tris for all 48 plants, 12 instanced draw calls,
  no shadow pass -- vs ~363k tris if the old geometry had simply
  been re-attached.
- Preview: ~/workspace/blender-models/trees/renders/
  preview-v120-hemp.png (Blender Cycles render of the three shipped
  procedural variants, vertex colours x texture-mean tint, inspected
  -- dense palmate olive clumps, leafy to the base; lighting differs
  from the game, not a screenshot).
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes; jsdom boot executed in shipped
  order to ready title (v120 label, 564 nodes) with hemp checks:
  48 hemp nodes, 2 parts each (HempStalk+HempLeaf, same transform),
  54 fans/~348 leaflets, height/width in range, olive vertex and
  instance tones, no shadow casting. No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v120
  label, hemp bushy olive and leafy from the base, gather by hand
  hides the whole plant, FPS in meadow.
- `BUILD_VERSION = 120` (both scripts), static labels v120,
  texture tag `?v=120`, `version.json` = 120.

## v121 -- Blender pig in game (own model, Maa approved)

- The approved Blender pig (LOD1, 11,544 tris) replaces the
  Polyfork pig completely: the old GLB is gone from
  `assets-animals.js`, the procedural pig only shows until the GLB
  lands (never beside it), and the Polyfork pig credit is removed
  from Help/`docs/asset-credits.md` (own-model credit added).
- Game GLB (`~/workspace/blender-models/animals/pig/glb/pig-game.glb`,
  built by `make_game_pig.py`): embedded skin texture stripped
  (Maa's Pixel does not decode GLB textures -- v112 grey slabs),
  constant animation channels pruned (51 -> 3-12 per clip), long
  clips resampled, normals/UVs/weights quantized, UVs only on the
  skin primitive. 1,184,984 B LOD1 -> 369,576 B game GLB (old pig
  was 432,192 B); bundle 3,781,045 -> 3,697,693 B.
- Canvas skin texture in game (`pigSkinTexture`): pink mottled
  skin, grain/bristle speckle, wrinkle creases, mud low on the
  body, bump from the same canvas; all pig materials matte
  (metalness 0, low env) so no grey sky-mirror sheen. Tiny parts
  (eyes/nostrils/bristles) cast no shadow.
- Scale 0.85 (~0.84 m high, ~1.52 m long, like the old pig);
  collision radius, HP, speed, flee/hostile behaviour, drops
  (2 raw meat + 1 leather + 1 fat), wolf-pack pig hunting and
  co-op animal sync unchanged (same type/def/state paths).
- Clips wired: Idle, Graze (graze mode, was Idle), Walk, Run,
  Attack, Hit (hit reaction, was none), Death; respawn resets to
  Idle upright via the existing `animalResetPose`.
- Performance: 11,544 tris x 5 pigs = 57,720 tris (old pig
  2,890 x 5 = 14,450), 8 primitives/pig; bundle smaller than
  before. Maa's Pixel FPS check still needed.
- Validation: node --check boot/module/all bundles OK (script 0
  is importmap JSON); ESLint no-undef 0; 361 IDs, no dupes; no
  v120 labels/tags. Boot executed in jsdom harness in shipped
  order (boot script -> textures -> animals bundle -> module,
  fake WebGL, real THREE + real GLB parse) to ready title v121,
  no boot errors: all 5 pigs GLB-attached at scale 0.85 with all
  7 actions, procedural parts hidden, canvas skin map present,
  metalness 0 everywhere; every clip played through
  `animalPlay` + mixer update; reset pose upright Idle;
  `killAnimal` dropped rawMeat x2 + leather + fat; animal census
  crab/chicken/pig/cow 5, turtle/wolf/fox 4, all species GLB.
  No in-game screenshot (headless Chrome policy-blocked) -- Maa's
  Pixel check: v121 label, pig looks pink/natural (not grey, not
  plasticine), legs/rounded rump in motion, graze head-down,
  hit flinch, death + respawn upright, FPS near pigs.
- `BUILD_VERSION = 121` (both scripts), static labels v121,
  texture tag `?v=121`, `version.json` = 121.

## v122 — pigs findable again (Maa: ran the whole island, saw no pig)
- Investigation (jsdom harness, shipped order, real GLB parse):
  v121 pigs DID spawn (5, at their homes), GLB attached, skinned
  bounding boxes at the group position, feet on terrain, height
  ~0.85 m, all clips sane, live build byte-identical to local.
  So no invisible/underground pig: 5 pigs over the doubled island,
  homes only south/west, a 26 m home leash checked only on mode
  rolls, fleeing ahead of the player, and a wolf pack that could
  cross 38 m to hunt, one-bite-kill (leader 5 dmg = pig HP) and
  re-hunt after 25-45 s against a 45-80 s pig respawn made pigs
  genuinely scarce on a real route.
- Fix: 8 pigs with east/central/north homes added ([54,28],
  [24,-28], [8,8], terrain/water checked); GLB scale 0.85 -> 0.92;
  pig skin DoubleSide + root.visible explicit (defensive);
  continuous 22 m home leash; pig respawn 22-40 s and 12 m from
  player; wolves wait 45 s before first hunt, hunt range 38 -> 26 m,
  bite 4/2 (no one-bite kill), re-hunt cooldown 90-140 s.
- Encounter guarantee: every 14 s, if no living pig is within
  42 m of the player, the farthest pig (or a dead one, revived) is
  quietly placed on valid grass 24-30 m away behind the player's
  facing (never pops in on screen) with that as its new home.
  Host/single-player only (co-op guests sync from host).
- Validation: node --check boot/module/all bundles OK (a `// v122`
  comment initially ate a closing brace -- caught by the check and
  fixed); ESLint no-undef 0; 361 IDs, no dupes; no v121 labels/tags.
  Boot executed in jsdom harness to ready title v122: 8 pigs GLB,
  skinned boxes at group positions, feet on terrain. Route sim
  (sprint loop around the island): 7 of 8 pigs within 25 m, min
  distance ~1 m, 8 alive throughout. Encounter test: all pigs moved
  128 m away -> nearest pig 24.7 m within 20 s; kill all 8 ->
  8 alive, nearest 26 m after 60 s. No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v122 label,
  pigs visible roaming/grazing on a run around the island, FPS
  with 8 pigs (11,544 tris each).
- `BUILD_VERSION = 122` (both scripts), static labels v122,
  texture tag `?v=122`, `version.json` = 122.

## v123 -- pig flank line removed (Maa: line nose-to-tail along the side)

- Root cause, three stacked defects on the exact line Maa saw:
  the body/head loft UV seam started at angle 0, i.e. dead centre
  of the flank, running nose-to-tail; the in-game canvas skin was
  not periodic, so its left/right edges met there as a dark line
  sharpened by bumpScale 0.6; and the head loft's V went negative
  and was clamped flat by the game-GLB quantizer, streaking the
  texture longitudinally. The belly-flatten formula also had a
  derivative break (a crease along each lower flank), skin was
  DoubleSide (inside of overlapping muscle masses showed), and
  normals were quantized to 8 bits.
- Model (`build_pig.py`, rebuilt + re-rendered, side view inspected:
  no longitudinal line): loft/tube rings start at the belly;
  belly flatten is a smoothstep; every skin part gets one
  cylindrical UV layout (angle around the longitudinal axis, the
  only U discontinuity under the belly, V nose-to-tail in 0..1).
  Shipped game GLB seam analysis: UV-jump triangles now sit at
  |x| <= 0.13 around the underside centreline (was x ~ +0.30 at
  flank height), none on either flank.
- Game (`make_game_pig.py` + `pigSkinTexture`): UVs wrap modulo 1
  instead of clamping; normals 16-bit; canvas is exactly periodic
  (every mark drawn at all nine wrapped offsets, draw-call counted:
  8,910 arcs / 23,401 rects / 414 strokes); mud is sparse all-over
  (cylindrical V is longitudinal); bumpScale 0.6 -> 0.18; skin
  FrontSide, thin parts stay double-sided. Pig game GLB
  369,576 -> 390,596 B, still 11,544 tris / 8 primitives;
  `assets-animals.js` 3,697,693 -> 3,725,815 B (only the pig entry
  changed, verified byte-wise against the v122 bundle).
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes; no stale v122 labels/tags. Boot
  executed in jsdom harness in shipped order (boot script ->
  textures -> module, fake WebGL/canvas, real THREE + real GLB
  parse) to ready title v123, 564 nodes: 8 pigs GLB-attached,
  procedural parts hidden, all 7 actions on every pig, skin
  FrontSide / bump 0.18 / metalness 0 / repeat-wrapped map;
  every clip played, reset pose upright. Blender Cycles side
  render inspected (no flank line; shoulder/ham intersection
  curves remain, reading as muscle). No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v123
  label, pig flank nose-to-tail with no line in sun and shade,
  both sides, graze/walk/run, FPS near pigs.
- `BUILD_VERSION = 123` (both scripts), static labels v123,
  texture tag `?v=123`, `version.json` = 123.

## v124 -- spotted Blender pig

- Maa approved the reference-based spotted pig from renders
  (black patches, coarse bristles, floppy ears, anatomy-refined
  torso: ribcage, hanging belly, topline, shoulder/hip muscles,
  leg joints) and asked for it in game. LOD1 (12,886 tris,
  bristles removed) replaces the v121 pink pig completely;
  8 pigs, scale 0.92, behaviour/loot/wolf hunting/co-op unchanged.
- Game GLB (`make_game_pig.py`): embedded texture stripped
  (Pixel GLB texture decode), constant channels pruned, clips
  resampled, UVs wrapped modulo 1, 16-bit normals. 644,700 ->
  327,456 B; `assets-animals.js` 3,725,815 -> 3,641,655 B
  (only the pig entry changed).
- Spotted coat regenerated on a canvas in game (`pigSkinTexture`)
  in body UV space (u around the body, 0.5 spine, seam under the
  belly; v nose -> tail): same patch layout as the approved
  render, domain-warped lobed edges, cream base, mud toward the
  belly, ~22,000 hair strokes coloured from the patch mask.
  Exactly periodic in u, so no flank seam (v123 lesson);
  bumpScale 0.18 -> 0.10 so patch edges do not emboss.
- Animations Idle/Graze/Walk/Run/Attack/Hit/Death all wired as
  before (Graze roots with the snout down, ears flop).
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes; no stale v123 labels/tags.
  Boot executed in jsdom harness in shipped order to ready title
  v124, 564 nodes: 8 pigs GLB-attached (12,886 tris each,
  103,088 total), procedural parts hidden, all 7 actions on
  every pig, skin FrontSide / bump 0.10 / metalness 0 /
  repeat-wrapped canvas map; every clip played, reset pose
  upright; animal census crab/chicken/cow 5, pig 8,
  turtle/wolf/fox 4. Canvas texture generated standalone in
  Node and inspected: 22.5% dark patch coverage, patches on
  both flanks and spine, u-periodic (seam columns match).
  No in-game screenshot (headless Chrome policy-blocked) --
  Maa's Pixel check: v124 label, spotted pigs visible roaming/
  grazing, no flank seam, ears flop, FPS near 8 pigs.
- `BUILD_VERSION = 124` (both scripts), static labels v124,
  texture tag `?v=124`, `version.json` = 124.

## v125 -- Blender Holstein cow

- Maa approved the reference-based Holstein cow from renders
  (black-and-white patches, horns, udder, tail tuft, anatomy:
  ribcage, hanging belly, shoulder/hip muscles, leg joints) and
  asked for it in game. LOD1 (14,800 tris) replaces the
  Quaternius cow completely; 5 cows, scale 0.95 (~1.48 m tall,
  ~2.39 m long), behaviour/loot/co-op unchanged (hp 8, drops
  3 raw meat + 2 leather + 1 fat).
- Game GLB (`make_game_cow.py`): embedded texture stripped
  (Pixel GLB texture decode), constant channels pruned
  (51 -> 3-13 per clip), clips resampled, UVs wrapped modulo 1,
  16-bit normals. 694,436 -> 372,752 B; `assets-animals.js`
  3,641,655 -> 3,517,885 B (only the cow entry changed).
- Holstein coat regenerated on a canvas in game
  (`cowCoatTexture`) in body UV space (u around the body, 0.5
  spine, seam under the belly; v nose -> tail): same patch
  layout as the approved render, domain-warped torn edges,
  warm-white base, white forehead blaze, mud toward the belly,
  ~20,000 hair strokes coloured from the patch mask. Exactly
  periodic in u, so no flank seam (v123 lesson); bumpScale 0.08
  so patch edges do not emboss. Coat FrontSide, thin parts
  double-sided, metalness 0 everywhere.
- Animations Idle/Graze/Walk/Run/Attack/Hit/Death all wired
  (replacing Eating/Gallop/Attack_Headbutt/Idle_HitReact_Left).
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes; no stale v124 labels/tags.
  Boot executed in jsdom harness in shipped order (boot script
  -> textures -> module, fake WebGL/canvas, real THREE + real
  GLB parse) to ready title v125, 564 nodes: 5 cows GLB-attached
  (14,800 tris each, 74,000 total, 10 primitives), procedural
  parts hidden, all 7 actions on every cow, coat FrontSide /
  bump 0.08 / metalness 0 / repeat-wrapped canvas map; every
  clip played, reset pose upright; killAnimal gave rawMeat x3 +
  leather x2 + fat; animal census crab/chicken/cow 5, pig 8,
  turtle/wolf/fox 4. Canvas coat generated standalone: 32.5%
  dark patch coverage, u-periodic by construction; GLB seam
  analysis: UV-jump triangles at |x| <= 0.09 around the underside
  centreline, none on either flank. No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v125
  label, Holstein cows roaming/grazing, no flank seam, horns/
  udder read, FPS near cows.
- `BUILD_VERSION = 125` (both scripts), static labels v125,
  texture tag `?v=125`, `version.json` = 125.

## v126 -- horned improved Blender cow

- Maa approved the further-refined Holstein cow from renders
  (face profile fixed over several rounds: visible glossy brown
  layered eyes with pale orbit halos, integrated muzzle of proper
  size, poll/head above the ears, then curved horns starting
  higher on the poll) and asked for it in game. LOD1 (17,790
  tris, 15 primitives) replaces the v125 cow completely; 5 cows,
  scale 0.95, behaviour/loot/co-op unchanged (hp 8, drops 3 raw
  meat + 2 leather + 1 fat).
- Game GLB (`make_game_cow.py`): embedded textures stripped
  (Pixel GLB texture decode), constant channels pruned
  (51 -> 3-13 per clip), clips resampled, UVs wrapped modulo 1,
  16-bit normals; UVs kept for coat, leg coat and horn canvas
  textures. 829,996 -> 447,528 B; `assets-animals.js`
  3,517,885 -> 3,617,601 B (only the cow entry changed).
  Horn vertices are 100% Head-weighted, so horns follow the head
  in Graze/Attack/Hit/Idle/Death (Head channels) and the body in
  Walk/Run (Hips/Chest channels).
- Canvas textures in game: Holstein coat (`cowCoatTexture`)
  mirrors the approved render's patch layout (jaw/eye/cheek
  patches, narrow white blaze + nasal bridge, pale orbit halos
  at u 0.435/0.565 so eyes read in profile), gentler warp/edge
  noise on the head, domain-warped torn body patches, ~20,000
  hair strokes from the patch mask; noise grids now wrap in u
  for exact periodicity (belly seam invisible, v123 lesson).
  Leg coat (knee/hock smudges, dusty cannon) and horn keratin
  (base->tip gradient, subtle growth rings) also canvas-made.
  Coat FrontSide, thin parts double-sided, metalness 0, eye
  roughness 0.05, highlight emissive 0.55, bump coat 0.08 /
  leg 0.05 / horn 0.04.
- Performance: 17,790 x 5 = 88,950 cow tris (v125: 74,000),
  15 primitives per cow; FPS on Maa's Pixel to check.
- Validation: node --check boot/module/all bundles OK; ESLint
  no-undef 0; 361 IDs, no dupes; no stale v125 labels/tags.
  Boot executed in jsdom harness in shipped order (boot script
  -> textures -> module, fake WebGL/canvas/PMREM, real THREE +
  real GLB parse, animal/tree bundles preloaded locally because
  jsdom cannot fetch file: script inserts) to ready title v126,
  564 nodes: 5 cows GLB-attached at scale 0.95, procedural parts
  hidden, all 7 actions on every cow, coat/leg/horn canvas maps
  repeat-wrapped, metalness 0; every clip played; killAnimal
  drops rawMeat x3 + leather x2 + fat; census crab/chicken/cow
  5, pig 8, turtle/wolf/fox 4. Coat texture generated
  standalone: 32.8% dark patches, seam-column mean diff 0.99,
  eye-halo luminance 131/200 vs flank patch 18, blaze 217.
  GLB seam analysis: 93 UV-jump triangles at |x| <= 0.067 on
  the underside centreline, none on either flank. Character
  GLB textured load timed out in jsdom only and fell back to
  textureless (known harness limit). No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v126
  label, horned cows roaming/grazing, eyes visible in profile,
  horns above ears, no flank seam, FPS near cows.
- `BUILD_VERSION = 126` (both scripts), static labels v126,
  texture tag `?v=126`, `version.json` = 126.

## v127 -- Blender wolf

- Maa approved the Blender wolf from renders (face approved;
  hindquarters moved forward over the hind legs after her
  side-profile comparison) and asked for it in game. LOD1
  (12,656 tris, 13 primitives) replaces the Polyfork wolf pack
  completely; 4 wolves, scale 0.92 (leader baseScale 1.28,
  16 HP, gold bar), behaviour/loot/co-op unchanged (wolf hp
  10, drops 2 raw meat + 2 leather + 1 fat; leader 3/3/2;
  pack hunts pigs, campfire holds them off unless Maa started
  it). Cave Alpha Stalker boss unchanged (Polyfork wolf).
- Game GLB (`make_game_wolf.py`): embedded textures stripped
  (Pixel GLB texture decode), constant channels pruned
  (51 -> 5-14 per clip), clips resampled, UVs wrapped modulo 1,
  16-bit normals; UVs kept for coat and leg/tail canvas
  textures. 803,096 -> 349,016 B; `assets-animals.js`
  3,617,601 -> 3,807,915 B (only the wolf entry changed).
- Canvas textures in game: agouti coat (`wolfCoatTexture`)
  mirrors the approved render (dark grizzled saddle, cream
  belly/cheeks, tan bridge, shoulder/hip patches, ~20,000
  guard-hair strokes), noise grids wrap in u for exact
  periodicity (belly seam invisible, v123 lesson); pack leader
  gets the silver variant with a silver mane band at the
  neck/shoulders, replacing the v96 code tufts on the GLB
  (fallback tufts remain only until the GLB lands, then are
  removed -- exactly one visible layer). Leg/tail coat canvas
  (dark top to pale paw/tip). Coat/leg-tail FrontSide, thin
  parts double-sided, metalness 0, amber eye roughness 0.05,
  highlight emissive 0.55, bump coat 0.06 / leg-tail 0.05.
  Materials cloned per wolf so the leader coat does not leak
  onto the pack.
- Clips: Idle/Graze (sniffing)/Walk/Run/Attack/Hit/Death all
  wired; Attack plays on player and pig bites, Death clip
  replaces the v96 procedural topple/lunge for wolves (fox
  keeps its procedural topple/lunge).
- Performance: 12,656 x 4 = 50,624 wolf tris, 13 primitives
  per wolf; FPS on Maa's Pixel to check.
- Validation: node --check boot/module/all bundles OK (script
  0 is importmap JSON); ESLint no-undef 0 with browser globals
  declared; 361 IDs, no dupes; no stale v126 labels/tags.
  Boot executed in jsdom harness in shipped order (boot script
  -> textures -> module, fake WebGL/canvas, real THREE + real
  GLB parse, animal/tree bundles preloaded locally because
  jsdom cannot fetch file: script inserts) to ready title
  v127, 564 nodes: 4 wolves GLB-attached at scale 0.92,
  procedural parts hidden, leader markings removed, all 7
  actions on every wolf, coat/leg-tail canvas maps
  repeat-wrapped, metalness 0, leader coat texture distinct
  from the pack's; every clip played on leader + normal wolf;
  killAnimal drops rawMeat x2 + leather x2 + fat (leader
  x3/x3/+fat), Death animCurrent; forced respawn upright,
  hp restored, Idle. Census crab/chicken/cow 5, pig 8,
  turtle/wolf/fox 4. Coat texture generated standalone:
  seam-column mean diff 1.15 (normal) / 0.49 (leader), spine
  dark vs cream belly, leader mane luminance 138 vs 43.
  GLB seam analysis: 32 UV-jump triangles at |x| <= 0.027 on
  the underside centreline, none on either flank. Character
  GLB textured load timed out in jsdom only and fell back to
  textureless (known harness limit). No in-game screenshot
  (headless Chrome policy-blocked) -- Maa's Pixel check: v127
  label, wolves roaming/hunting, silver-maned leader, amber
  eyes, no flank seam, Attack/Death clips, FPS near pack.
- `BUILD_VERSION = 127` (both scripts), static labels v127,
  texture tag `?v=127`, `version.json` = 127.

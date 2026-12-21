# Asset credits — textures & models

All photo textures below are from **Poly Haven** (https://polyhaven.com),
licensed **CC0 1.0** (public domain dedication,
https://polyhaven.com/license): free for any purpose including
commercial, no attribution required, redistribution allowed. Credit is
given anyway for provenance. Files in `assets/textures/` are the 1K
diffuse + OpenGL normal JPGs downscaled to 512 px and re-encoded
(CC0 permits this) to keep the mobile download small (~0.7 MB total).

| File(s) | Asset | Author | Used for |
|---|---|---|---|
| `coast_sand_01_diff/nor.jpg` | Coast Sand 01 | Rob Tuytel | terrain sand splat |
| `leafy_grass_diff/nor.jpg` | Leafy Grass | Charlotte Baglioni | terrain grass splat + normal |
| `mossy_rock_diff/nor.jpg` | Mossy Rock | Rob Tuytel | terrain rock splat, rock nodes |
| `bark_brown_02_diff/nor.jpg` | Bark Brown 02 | Rob Tuytel | leafy tree trunks |
| `palm_tree_bark_diff/nor.jpg` | Palm Tree Bark | Dimitrios Savva (photography), Rico Cilliers (processing) | palm trunks |
| `brown_planks_09_diff/nor.jpg` | Brown Planks 09 | Rob Tuytel | building walls/floors |

Source pages: https://polyhaven.com/a/<asset-slug> (e.g.
https://polyhaven.com/a/coast_sand_01). Downloaded via the Poly Haven
API (`api.polyhaven.com/files/<slug>`).

## Character model (integrated in v41)

- **Mixamo** characters/animations: royalty-free inside a finished
  game, but Adobe prohibits distributing the raw files — a public
  GitHub repo serving the model file is exactly that. Not usable here.
- **Ready Player Me**: shut down 31 Jan 2026; avatars were
  CC BY-NC-SA. Not usable.
- **Ara 3D Gen / MakeHuman (integrated v41)**: male + female bodies
  generated 2026-12-14 with `npx ara3d export` (ara3d 0.28.0,
  Athletic man/woman presets, loincloth, female bikini top, low
  detail, game-lite rig, clips Idle/Walk/Run/Jump/Pick up/Sword
  slash/Lie down). The export ZIP's `LICENSE.txt` states verbatim:
  "Character assets derive from MakeHuman (makehumancommunity.org),
  released as CC0 1.0 (public domain) by Data Collection AB, Joel
  Palmius and Jonas Hauquier. Free for commercial and non-commercial
  use, no attribution required." Walk/Run/Jump clips are retargeted
  from the CMU Graphics Lab Motion Capture Database (usable in
  commercial and non-commercial products; motion data itself may not
  be resold on its own — embedding in this free game is fine).
  Ara docs (https://www.ara3dgen.com/docs/cli/) confirm: tool MIT,
  characters CC0 MakeHuman, animations CMU mocap, commercial use OK.
  Raw GLBs 4,054,304 / 4,652,668 bytes optimized to 804,872 /
  1,062,616 bytes (normal maps dropped, textures downscaled,
  unreferenced bufferViews pruned) and embedded base64 in index.html.
  GLTFLoader is three.js r160 (MIT, three.js authors), bundled inline.
- Poly Haven scanned trees are film-scale (hundreds of MB) — not
  shippable raw; procedural trees + CC0 bark stay. A decimated
  CC0 rock set (e.g. Rock Moss Set 01) is a candidate prop upgrade.

## Animal models (integrated in v45)

All by **Quaternius**, **CC0 1.0** (public domain; pack/model pages state
CC0 / "free for personal and commercial use"), downloaded 2026-12-14 via
Poly Pizza model pages, optimized by pruning duplicate/unused animation
clips and unreferenced accessors/bufferViews, embedded base64 in
index.html (source copies in `assets/animals/`, not pushed — binary).

| Animal | Source | Page | Raw → optimized | Clips kept |
|---|---|---|---|---|
| Chicken | Farm Animal Pack | https://poly.pizza/m/Z3RCoCYss4 | 172,692 → 170,608 B | Idle, Idle_Peck, Run, Attack, Death |
| Pig | Farm Animal Pack | https://poly.pizza/m/u35l6uP5vj | 300,940 → 290,812 B | Idle, Idle_Eating, Walk, Run, Headbutt, Death |
| Cow | Ultimate Animated Animals | https://poly.pizza/m/26zM1outCr | 1,028,584 → 465,648 B | Idle, Eating, Walk, Gallop, Attack_Headbutt, Idle_HitReact_Left, Death |
| Crab | Crab Enemy (Ultimate Monsters) | https://poly.pizza/m/Gs3yfsV5lB | 219,448 → 192,368 B | Idle, Walk, Bite_Front, HitRecieve, Death |

Pack pages: https://quaternius.com/packs/ultimateanimatedanimals.html
(CC0 stated). Procedural animal models remain as load-failure fallback.

## v46 vegetation note
Trees/rocks/ore/hemp geometry is procedural (rebuilt in v46) skinned with
the CC0 Poly Haven photo textures above (bark, palm bark, mossy rock,
leafy grass). No new external models were added in v46; the Quaternius /
Kenney CC0 vegetation packs in docs/model-research.md remain the future
option. Animal GLBs and textures now ship as assets-animals.js /
assets-textures.js (same CC0 assets, split for push size).

## v48 pig/chicken replacement (Polyfork, CC BY 4.0)

Maa's v47 playtest: the Quaternius Farm Animal Pack pig/chicken read as
blocky "Minecraft" models next to the Ultimate Animated Animals cow
(that pack has no pig/chicken). Replaced with rounded smooth models:

- Pig by Polyfork (https://polyfork.dev/asset/pig-base), CC BY 4.0,
  modified: keyframes resampled (~120 fps → ~15 fps), vertex attributes
  quantized/welded, synthesized Death (roll to side) and Attack (lunge)
  clips added. Raw 1,524,340 B → optimized 432,192 B.
- Chicken by Polyfork (https://polyfork.dev/asset/chicken-base),
  CC BY 4.0, modified the same way. Raw 1,184,564 B → 368,936 B.
- Licence: Polyfork free-model mesh files are CC BY 4.0 (share/modify/
  re-upload allowed with credit and change note) per
  https://polyfork.dev/licensing; credit also in the in-game Help panel
  and in each GLB's `asset.copyright`. Cow/crab remain Quaternius CC0
  as above. Source copies in `assets/animals/` (not pushed — binary);
  shipped base64 in `assets-animals.js`.

## v51 crab replacement (Grab3D, CC0)

Maa asked for a realistic crab. The Quaternius Crab Enemy is replaced
by the Grab3D red rock crab (Sally Lightfoot), low-poly game version
derived from their high-detail scan:

- Source: https://grab3d.com/models/animals/low-poly-crab/
  (high-detail original: https://grab3d.com/models/animals/crab/)
- Licence: CC0 1.0 public domain, stated on the model page
  ("Free under CC0 for personal and commercial use, no attribution")
  and in the GLB node extras (`license: CC0-1.0`, source grab3d.com).
- 5,994 triangles, palette texture, 0.20 x 0.13 x 0.07 m native;
  scaled x2.3 in game (~0.46 m across). Static pose, no rig:
  walk/attack/death are procedural overlays (sideways scuttle rock,
  claw-raise tilt + lunge, death flip).
- Optimized with glTF-Transform weld + quantize:
  613,364 B raw -> ~397 KB; shipped base64 in assets-animals.js,
  source copy in `assets/animals/crab.glb` (not pushed - binary).

## Hair/beards (v59): procedural, no external model
CC0/CC-BY hair GLBs checked 2026-12-15 (Mint CC0 hair library,
1.3-2.1 MB stylized whole-head meshes; MakeHuman system assets,
267 MB pack of low-poly card hair, CC0) do not fit per-style on
the character head, so hairstyles and beards are original
procedural strand/clump geometry generated in code. No external
hair asset is shipped; nothing to credit.

## v63 companion pet models (superseded in v66)

The Quaternius CC0 dog/cat integrated in v63 were replaced in v66
(see below) after Maa's playtest showed the dog as a blocky
"Minecraft" model. They are no longer shipped.

## v66 companion pet models (Polyfork, CC BY 4.0)

- Dog by Polyfork (https://polyfork.dev/asset/dog-base), CC BY 4.0,
  modified: welded, smooth normals recomputed, keyframes resampled
  (~120 fps -> ~15 fps), vertex attributes quantized. Rigged
  Idle/Walk/Run, 2,204 triangles. Raw 1,386,132 B -> optimized
  146,860 B.
- Cat by Polyfork (https://polyfork.dev/asset/cat-option-b-base),
  CC BY 4.0, modified the same way. Rigged Idle/Walk/Run,
  3,176 triangles. Raw 1,536,956 B -> optimized 177,252 B.
- Licence: Polyfork free-model mesh files are CC BY 4.0 (share/
  modify/re-upload allowed with credit and change note) per
  https://polyfork.dev/licensing; credit also in the in-game Help
  panel and in each GLB's `asset.copyright`.
- Source copies in `assets/pets/` (not pushed - binary); shipped
  base64 in `assets-animals.js`. Breeds (German Shepherd/Labrador/
  Husky/Corgi/Dalmatian; Tabby/Siamese/Maine Coon/British
  Shorthair/Black Cat) are original in-code proportions and coat
  patterns painted as vertex colours over these base models, with
  the models' eye/nose/tongue detail colours preserved; no external
  breed assets.

## v78 night stalker (procedural, no external asset)

The night stalker is original procedural geometry generated in
code (low-segment smooth capsules/spheres/cones, dark shadow
materials, emissive red eyes) with procedural WebAudio
growl/hiss sounds. No external model or sound asset is shipped;
nothing to credit.

## v84 sea turtle (Polyfork, CC BY 4.0)

- Sea turtle by Polyfork (https://polyfork.dev/asset/sea-turtle-base),
  CC BY 4.0, modified: welded by position/colour/joints/weights,
  smooth normals recomputed (shell plate seams stay crisp via vertex
  colours), animations resampled to 12 fps with constant channels
  dropped, hips grounded per clip so the swim model crawls on the
  beach, vertex attributes quantized. Rigged Idle/Swim/Swim fast,
  3,998 triangles. Raw 1,419,752 B -> optimized 156,908 B.
- Licence: Polyfork free-model mesh files are CC BY 4.0 (share/
  modify/re-upload allowed with credit and change note) per
  https://polyfork.dev/licensing; credit also in the in-game Help
  panel and in the GLB's `asset.copyright`.
- Source copy in `assets/animals/turtle.glb` (not pushed - binary);
  shipped base64 in `assets-animals.js`. Honest limit: smooth
  stylized low-poly like the other Polyfork animals, not
  photorealistic; no free photorealistic rigged turtle with a
  redistribution-safe licence was found.
- Weather (rain/wind/thunder/lightning) and the rainwater collector
  are original procedural code/audio -- no external asset or credit.

## v85 rainbow dragon (Polyfork, CC BY 4.0)

- Red fire dragon by Polyfork
  (https://polyfork.dev/asset/red-fire-dragon-base), CC BY 4.0,
  modified: welded by position/colour/joints/weights (10,716 ->
  2,960 verts), smooth normals recomputed, Idle/Run/FireBreath
  animations resampled to 15 fps with constant channels dropped,
  Walk clip pruned, vertex attributes quantized (colour uint8,
  normal int8, joints/weights uint8, rotation int16). Rigged
  neck/head/jaw, four legs, tail and two three-segment wings;
  3,572 triangles, one material, vertex colours, no textures.
  Raw 2,513,124 B -> optimized 147,156 B.
- Licence: Polyfork free-model mesh files are CC BY 4.0 (share/
  modify/re-upload allowed with credit and change note) per
  https://polyfork.dev/licensing; credit also in the in-game
  Help panel and in the GLB's `asset.copyright`.
- Wing spread/flap, flight, rainbow-breath particles and dragon
  sounds are original code/audio. The raw model measures
  1.99 x 2.86 x 3.66 m with wings folded up; in game it is
  scaled 2.75 (about 10.1 m long, 11.5-11.8 m wingspan spread).
- Source copies in `assets/pets/dragon.glb` (raw) and
  `assets/pets/dragon-opt.glb` (optimized), not pushed (binary);
  shipped base64 in `assets-animals.js`.
- Honest limit: smooth stylized low-poly like the other Polyfork
  animals, not photorealistic. Alternatives rejected 2026-12-17:
  Grab3D CC0 dragons are static 400k-800k-triangle scans with no
  rig; Vinish.dev CC BY dragons are 64k-159k triangles each;
  Ashwing Drake Lite forbids re-uploading the asset itself;
  several itch.io dragons forbid redistributing the files, which
  the public GitHub repo would do; Quaternius dragon is CC0 but
  blocky. No free photorealistic rigged dragon with a
  redistribution-safe licence was found.

## v90 cave boss (Polyfork, CC BY 4.0)

- Wolf by Polyfork (https://polyfork.dev/asset/wolf-base), CC BY 4.0,
  modified: welded by position/colour/joints/weights (8,622 ->
  2,572 verts), smooth normals recomputed, vertex colours repainted
  to shadow blue-black (bone teeth, dark-red mouth kept),
  Idle/Walk/Run animations resampled to 15 fps with constant
  channels dropped, vertex attributes quantized. Rigged head/jaw/
  ears, four legs, tail; 2,874 triangles, one material, vertex
  colours, no textures. Raw 1,451,672 B -> optimized 177,356 B.
- Licence: Polyfork free-model mesh files are CC BY 4.0 (share/
  modify/re-upload allowed with credit and change note) per
  https://polyfork.dev/licensing; credit also in the in-game
  Help panel and in the GLB's `asset.copyright`.
- In game it is the Alpha Stalker: scaled x2.45 (about 2.6 m head
  height, 3.3 m nose-to-tail), glowing red eyes and bone spine
  spikes added in code, procedural lunge/death over the Run clip.
- Source copies in `assets/boss/wolf-raw.glb` (raw) and
  `assets/boss/boss-wolf.glb` (optimized), not pushed (binary);
  shipped base64 in `assets-animals.js`.
- Honest limit: smooth stylized low-poly like the other Polyfork
  animals, not photorealistic. No free photorealistic rigged
  monster with a redistribution-safe licence was found:
  Quaternius Ultimate Monsters are CC0 and animated but blocky
  (Maa rejected that style); Sketchfab CC BY rigged monsters
  exist but downloads need an account and models run 15k-100k+
  triangles; several itch.io boss packs forbid redistributing
  the files, which the public GitHub repo would do.
- Cave entrance/interior, crystals, chest and the Ancient
  Greatsword are original procedural code; rock surfaces reuse
  the CC0 Poly Haven mossy-rock texture above.

## v96 -- wolf pack + foxes

- Wolf: "Wolf by Polyfork (https://polyfork.dev/asset/wolf-base),
  CC BY 4.0", modified (welded, smooth normals, quantized,
  animations resampled; natural colours kept). The pack leader's
  silver mane and amber eyes are code-added in game.
- Fox: "Fox by Polyfork (https://polyfork.dev/asset/fox-base),
  CC BY 4.0", modified the same way.
- Both are smooth stylized models, not photorealistic; no free
  photorealistic rigged wolf/fox with a redistribution-safe
  licence was found. Credit also shown in the in-game Help.

## v112 -- Blender trees (own models)

- Palm, leafy tree, bush and rock: original models made by
  Badman in Blender for Island Boy (procedural geometry and
  textures, no third-party assets), LOD1 GLBs in
  `assets-trees.js`. No external licence or attribution needed.

## v121 -- Blender pig (own model)

- Pig: original model made by Badman in Blender for Island Boy
  (procedural geometry, rig and Idle/Graze/Walk/Run/Attack/Hit/
  Death animations, no third-party assets), approved by Maa from
  renders before integration. Replaces the Polyfork pig (v48)
  completely; that credit no longer applies to the pig. Game GLB
  is textureless (skin texture generated on a canvas in game,
  Maa's Pixel does not decode embedded GLB textures). v124:
  reference-based spotted pig (Maa approved from renders),
  LOD1 12,886 tris, 327,456 B shipped base64 in
  `assets-animals.js`, spotted coat regenerated on a canvas in
  body UV space, seam under the belly (v123 flank-seam fix).
  No external licence or attribution needed.

## v125 -- Blender cow (own model)

- Cow: original model made by Badman in Blender for Island Boy
  (procedural geometry, rig and Idle/Graze/Walk/Run/Attack/Hit/
  Death animations, no third-party assets), approved by Maa from
  renders before integration. Replaces the Quaternius cow (v45)
  completely; that credit no longer applies to the cow (crab
  remains Quaternius CC0). Game GLB is textureless (Holstein
  coat generated on a canvas in game, Maa's Pixel does not
  decode embedded GLB textures), LOD1 14,800 tris, 372,752 B
  shipped base64 in `assets-animals.js`, seam under the belly.
  No external licence or attribution needed.

## v126 -- horned improved Blender cow (own model)

- Cow: original model made by Badman in Blender for Island Boy
  (procedural geometry, rig and Idle/Graze/Walk/Run/Attack/Hit/
  Death animations, no third-party assets; Maa's reference
  photos used for proportions/markings only, no pixels or
  watermarks copied, no ear tags/collar/numbers), approved by
  Maa from renders before integration. Replaces the v125 cow
  completely. Game GLB is textureless (Holstein coat with eye
  halos, leg coat and horn keratin generated on canvases in
  game, Maa's Pixel does not decode embedded GLB textures),
  LOD1 17,790 tris, 447,528 B shipped base64 in
  `assets-animals.js`, seam under the belly.
  No external licence or attribution needed.

## v127 -- Blender wolf (own model)

- Wolf: original model made by Badman in Blender for Island Boy
  (procedural geometry, rig and Idle/Graze/Walk/Run/Attack/Hit/
  Death animations, no third-party assets; Maa's reference
  photos used for proportions/markings only, no pixels or
  watermarks copied), approved by Maa from renders before
  integration (face approved, hindquarters aligned over the
  hind legs). Replaces the Polyfork wolf pack (v96) completely;
  that credit no longer applies to the pack wolf (the cave
  Alpha Stalker boss remains the Polyfork wolf, v90). Game GLB
  is textureless (agouti coat, silver-mane leader variant and
  leg/tail coat generated on canvases in game, Maa's Pixel does
  not decode embedded GLB textures), LOD1 12,656 tris,
  349,016 B shipped base64 in `assets-animals.js`, seam under
  the belly. No external licence or attribution needed.

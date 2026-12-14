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

## Character model research (not yet integrated)

- **Mixamo** characters/animations: royalty-free inside a finished
  game, but Adobe prohibits distributing the raw files — a public
  GitHub repo serving the model file is exactly that. Not usable here.
- **Ready Player Me**: shut down 31 Jan 2026; avatars were
  CC BY-NC-SA. Not usable.
- **Ara 3D Gen / MakeHuman**: CC0 character data, rigged (Mixamo bone
  names, WeaponR socket), GLB export with idle/walk/run. Raw export is
  ~5–7 MB per character, so it needs an optimization pass (strip morph
  targets, 512–1024 textures, shared clips) targeting ~1–1.5 MB per
  sex before it can ship. This is the planned next graphics step;
  the current procedural character stays until Maa approves the look
  on the Pixel.
- Poly Haven scanned trees are film-scale (hundreds of MB) — not
  shippable raw; procedural trees + CC0 bark stay. A decimated
  CC0 rock set (e.g. Rock Moss Set 01) is a candidate prop upgrade.

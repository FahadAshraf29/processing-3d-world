# Assets Setup (Textures + 3D Model)

This repository intentionally **does not include** third-party textures or 3D models to avoid redistribution and licensing issues.

The sketch expects (optional) assets at these paths:

## Textures (optional)
Place these files into:

`processing_3d_world/assets/`

Expected filenames (you can substitute your own, but keep the same names unless you also update the `.pde`):
- `TexturesCom_FloorsMarble0034_1_S.jpg`  (floor)
- `TexturesCom_BrickOldRounded0310_1_seamless_S.jpg` (walls)
- `TexturesCom_ConcreteBunker0244_8_seamless_S.jpg`  (obstacle)
- `shiny.jpg` (optional accent texture)

## 3D Model (optional)
Place the model files into:

`processing_3d_world/data/`

Expected filename:
- `Only_Spider_with_Animations_Export.obj`
(and any related `.mtl` / texture files referenced by the model)

## Recommended: use permissive assets
If you plan to make your GitHub repo public, prefer assets with **CC0 / permissive** licenses, such as:
- Poly Haven (CC0 textures)
- ambientCG (CC0 textures)

After you add assets, restart Processing and run the sketch again.

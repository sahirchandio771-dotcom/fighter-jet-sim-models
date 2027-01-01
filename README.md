# 3D Fighter Jet Flight Simulator — Models Repository

Upload your 3D models (`.glb` or `.gltf` format with textures embedded) inside the **`models/`** folder using these exact filenames:

| # | Filename | Purpose | Notes |
|---|----------|---------|-------|
| 1 | `models/jet.glb` | Player Jet + 3 Formation Jets | Fictional/unarmed jet recommended; nose pointing along `+Z` or `-Z` (auto-aligned in simulator settings) |
| 2 | `models/mountain_terrain.glb` | River-side Mountain Terrain | Placed on both sides of the blue river/lake |
| 3 | `models/mountain_range.glb` | Distant Snowy Mountain Range | Placed across the far horizon |

## Roman Urdu Guide (Upload karne ka tareeqa)

1. Upar **`models`** folder par click karein.
2. **Add file → Upload files** par click karein.
3. Apne 3D models ko in exact naamon se upload karein:
   - `jet.glb` (Player aur 3 formation jets ke liye)
   - `mountain_terrain.glb` (Nadi ke dono taraf pahaaron ke liye)
   - `mountain_range.glb` (Door background ke barfeely pahaaron ke liye)
4. **Commit changes** dabayein.
5. Simulator ke **Settings → Load Custom Models from GitHub** button se yeh models automatically load ho jayenge!

> Note: Agar models `.glb` format me na hon ya abhi upload na kiye hon, to simulator built-in high-detail procedural erosion-noise mountains, river shaders, volumetric clouds, aur sculpted twin-tail fighter jets ke sath foran play ho jata hai.

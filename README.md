# Processing 3D World (P3D)

An interactive **3D environment built in Processing (Java mode / P3D)** that demonstrates real-time camera control, textured rendering, collision-aware movement, and an optional animated OBJ obstacle.

This repository is intentionally structured like a **portfolio project** (not coursework): clean layout, clear controls, and reproducible run steps.

---

## Highlights

- **First-person / third-person camera** toggle
- **Keyboard movement** with jumping
- **Collision-aware world boundaries** (walls and obstacles)
- **Textured rendering** (floor, walls, obstacles)
- **Optional shading/spotlight mode**
- **Optional animated OBJ obstacle** (model asset is not included in this repo; see `ASSETS.md`)

---

## Demo Controls

### Movement
- **W**: move forward  
- **S**: move backward  
- **A**: move left  
- **D**: move right  
- **Space**: jump

### View / Rendering
- **Enter**: toggle camera mode (first-person ↔ third-person)  
- **Q**: toggle shading mode

---

## Project Structure

```
processing_3d_world/
  processing_3d_world.pde   # main sketch (must match folder name for Processing)
  assets/                   # optional textures (not committed; see ASSETS.md)
  data/                     # optional model files (not committed; see ASSETS.md)
```

Why it’s structured this way:
- Processing requires the sketch folder name to match the `.pde` filename.
- Keeping assets separate makes the project cleaner and avoids redistributing third‑party files.

---

## How to Run

1. Install **Processing** (Java mode).
2. Open Processing.
3. Click **File → Open...**
4. Select `processing_3d_world/processing_3d_world.pde`
5. Click **Run** (▶)

If you run it without the optional assets, the sketch will still run:
- Missing textures will fall back to a neutral placeholder texture.
- Missing model will fall back to a simple placeholder cube.

---

## Notes on Implementation

### Camera modes
The sketch supports two viewpoints:
- **First-person**: camera follows the player closely.
- **Third-person**: camera is pulled back to show the scene and movement.

### Collision & movement
Movement is constrained by:
- world boundaries / walls
- obstacle regions
Jumping is handled with a simple vertical velocity and gravity-like fall behavior.

### Optional model + textures
The original project used external textures and a 3D model.
Because third-party assets often have redistribution restrictions, this repo does **not** include them.
See **ASSETS.md** for how to add them locally.

---

## License
Code: MIT (feel free to use and modify).  
Assets: not included; you must obtain your own compatible assets.

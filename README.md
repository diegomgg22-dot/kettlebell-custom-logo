# Custom Kettlebell Figure — Personalized Gift

A decorative kettlebell character (with arms and legs) that I remixed into a personalized gift: the front now carries a custom "CL" logo, and the back keeps the weight label with the unit corrected from "KG" to "Kg".

| Front | Back |
|---|---|
| ![Front with custom logo](images/after_front.jpg) | ![Back with corrected unit](images/after_back.jpg) |

## What I changed

| Area | Original | Remix |
|---|---|---|
| Front face | Engraved "100 KG" | Engraved custom "CL" logo |
| Back face | Engraved "100 KG" | Engraved "100 Kg" (correct unit abbreviation) |
| Rest of the model | — | Unchanged |

| Original | Remix |
|---|---|
| ![Original front](images/before_front.jpg) | ![Remix front](images/after_front.jpg) |
| ![Original back](images/before_back.jpg) | ![Remix back](images/after_back.jpg) |

## How I approached it

**Problem.** I wanted to turn a decorative print into a personal gift, but the model had "100 KG" engraved on both faces. I design my own parts in CAD (Onshape), but this was a different job: the model was a finished STL, a triangle mesh with no design history, so removing engraved text and adding a new one on a curved surface couldn't be done the usual way. The fastest route was processing the mesh with Python, which I'm not able to do on my own yet.

**Decisions I made.** The person's logo would go on the front, the weight label would stay on the back, and the unit would be corrected to "Kg" (the proper abbreviation, which I noticed was wrong in the original). The engraving depth would match the original so it looks factory-made.

**Process.** An AI assistant (Claude) did the mesh editing in Python, guided by my requirements. It found the flat engraved area on each face, filled the old text, traced the logo image into a vector shape and engraved the new designs about 0.8 mm deep along the curved surface. I reviewed the renders, asked for a second version (logo on the front, corrected weight on the back) and then sliced and printed it myself.

**Note:** I didn't write the mesh-processing code. This project shows how I planned the customization, directed the tools and handled the printing and finishing.

## Print settings

| Setting | Value |
|---|---|
| Printer | Bambu Lab P2S |
| Material | Bambu PLA Basic (Classic), Black |
| Layer height | 0.2 mm |
| Infill | 15% grid |
| Supports | Tree (auto), organic |
| Print time | 1 h 18 min |
| Filament used | ~37 g |

## Finishing

Left as printed in solid black: removed the tree supports and kept the engravings unpainted for a clean, single-color look.

## Video

![Print timelapse](images/timelapse.gif)

Full video (timelapse + finished piece): [kettlebell_video.mp4](kettlebell_video.mp4)

## Credits

Original model: [Merry Liftmas Articulated Kettlebell Fitness](https://makerworld.com/es/models/896382-merry-liftmas-articulated-kettlebell-fitness) by **DanielDesigner** on MakerWorld.

The original is published under MakerWorld's Standard Digital File License, which does not allow sharing derivative files. This repo documents the process only: the modified STL is not included. Please download the original model from the designer's page.

## Tools

Bambu Studio · Bambu Lab P2S · Mesh editing by AI assistant (Python: trimesh, manifold3d, shapely, OpenCV)

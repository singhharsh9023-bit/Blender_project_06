<div align="center">

# Cinematic Highway Drive

**A night-time highway car animation built in Blender and rendered with Cycles**

![Blender](https://img.shields.io/badge/Blender-5.1-orange?logo=blender&logoColor=white)
![Renderer](https://img.shields.io/badge/Renderer-Cycles-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)

![Preview](Frames/frame_0260.png)

**[Watch the full animation](Animation.mp4)**

</div>

---

## Overview

A black BMW drives through evening city traffic, surrounded by concrete flyovers and lit buildings. The project covers camera animation, lighting, materials and render optimisation for a 16 GB Apple M4.

## Features

- **Camera:** tracking shot that follows the hero car
- **Traffic:** multiple cars on a multi-lane highway with barriers and guardrails
- **Environment:** flyovers, city skyline with glowing windows, evening HDRI sky
- **Lighting:** working headlights and tail lights
- **Materials:** weathered PBR concrete on the flyovers
- **Compositing:** bloom glow

## Gallery

| Frame 1 | Frame 130 |
|:---:|:---:|
| ![Frame 1](Frames/frame_0001.png) | ![Frame 130](Frames/frame_0130.png) |
| **Frame 390** | **Frame 520** |
| ![Frame 390](Frames/frame_0390.png) | ![Frame 520](Frames/frame_0520.png) |

All 520 rendered frames are in the [`Frames`](Frames) folder.

## Render Settings

| Setting | Value |
|---|---|
| Software | Blender 5.1 |
| Engine | Cycles (Metal GPU) |
| Resolution | 1920 × 1080 |
| Frame rate | 30 fps |
| Length | 520 frames (about 17 s) |
| Samples | 128 with denoising |
| Hardware | Apple M4, 16 GB |

## Optimisation

The first render ran out of GPU memory. It was fixed by:

1. Removing level 2 subdivision from heavy traffic car parts
2. Reducing the HDRI from 8K to 4K
3. Disabling Persistent Data and an unused distant car

## Project Structure

| Path | Contents |
|---|---|
| `Project/` | Blender project files |
| `HDRI/` | Sky lighting |
| `Frames/` | Rendered PNG sequence |
| `Animation.mp4` | Final video |

Large files may be stored with Git LFS. Run `git lfs pull` after cloning.

## Credits

- **HDRI and concrete material:** [BlenderKit](https://www.blenderkit.com)
- **Car models:** third-party assets, owned by their respective authors
- **Assistance:** scene setup was done with help from Claude (AI assistant) through Blender MCP

## License

Original work is licensed under [CC BY-NC 4.0](LICENSE). Third-party assets keep their own licenses.

## Author

**Harsh Singh**, UI/UX Designer and Frontend Developer
[GitHub](https://github.com/singhharsh9023-bit)

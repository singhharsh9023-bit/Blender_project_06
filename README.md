<div align="center">

# Cinematic Highway Drive

**A night-time highway car animation built in Blender and rendered with Cycles**

![Blender](https://img.shields.io/badge/Blender-5.1-orange?logo=blender&logoColor=white)
![Renderer](https://img.shields.io/badge/Renderer-Cycles-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)

![Preview](xyz.png)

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

## Gallery

| Shot 1 | Shot 2 |
|---|---|
| ![Shot 1](frame_0001.png) | ![Shot 2](xyz.png) |



The `.blend` file and third-party assets are not included.

## Credits

- **HDRI and concrete material:** [BlenderKit](https://www.blenderkit.com)
- **Car models:** _add each model's source and author here_
- **Assistance:** scene setup was done with help from Claude (AI assistant) through Blender MCP

## License

Original work is licensed under [CC BY-NC 4.0](LICENSE). Third-party assets keep their own licenses.

## Author

**Harsh Singh**, UI/UX Designer and Frontend Developer
[GitHub](https://github.com/singhharsh9023-bit)

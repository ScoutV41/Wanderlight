# Wanderlight

An infinite, procedurally generated first -person walking simulator, rendered entirely by a single raymarched WebGL2 fragment shader. No engine, no assets, no dependencies - one HTML file.

Wander through lakes, rivers, forests, fields and mountains under drifting clouds, volumetric mist, light shafts and rippling water, while a slow day/night cycle passes overhead. Calm and atmospheric, in the spirit of a walking sim.

![Rendering](https://img.shields.io/badge/rendering -WebGL2 -blue)

## Features

 - **Infinite procedural terrain** - lakes, rivers, meadows, flower fields, rocky slopes and snow -capped peaks, generated from layered value -noise FBM that is evaluated identically on the GPU (shading) and CPU (walking/collision), so what you see is always what you stand on.
 - **Full raymarched rendering** - the whole world lives in one fragment shader: terrain, sky, water, trees, fog and lighting.
 - **Trees** - birch and pine variants with per -cell traversal over an infinite grid, placed by the same noise field that shapes the forest.
 - **Animated water** - ripple normals, Fresnel reflection of the sky (and terrain at higher settings), depth -tinted shallows, shoreline foam, and ripples around your legs when wading.
 - **Volumetric atmosphere** - multi -sample fog with height falloff, ground mist, sun in -scattering and light shafts; optional terrain shadow rays.
 - **Day/night cycle** - the sun arcs slowly across the sky; sky, fog and light colors shift from dawn through noon to dusk.
 - **Dynamic grass & flowers** - wind -swaying, camera -local grass detail plus scattered flowers, drawn by noise rather than geometry.
 - **Procedural wind audio** - filtered noise with a slowly drifting lowpass, synthesized live with the Web Audio API.
 - **Adaptive performance** - dynamic resolution scaling that auto -lowers when the frame rate drops and recovers when there is headroom.

## Controls

| Input | Action |
|  - - - |  - - - |
| Click | Start / lock the mouse |
| `W` `A` `S` `D` | Move |
| Mouse | Look |
| `Shift` | Run |
| `T` | Advance the time of day |
| `M` | Toggle sound |
| `Esc` | Release the mouse |

**Touch devices:** drag the left half of the screen to walk, drag the right half to look.

## Getting started

No build step and no dependencies. Either:

 - Download the HTML file and open it in any WebGL2 -capable browser, or
 - Serve it locally:

```bash
python3  -m http.server 8000
# open http://localhost:8000
```

Works on desktop and mobile browsers that support WebGL2 (Chrome, Edge, Firefox, Safari 15+).

## Settings

Open the ⚙ button (top right) for four quality presets - **Potato**, **Medium**, **High**, **Ultra** - or fine -tune:

 - Resolution (30%–100%, with optional auto -scaling)
 - View distance (250–1100)
 - Volumetric light (off / low / high / ultra)
 - Water (flat / ripples / reflections)
 - Tree distance (off / near / far / max)
 - Grass & flowers, terrain shadows, clouds

The game starts on **Potato** and adjusts resolution automatically, so it remains playable on modest hardware; raise the preset on stronger GPUs.

## How it works

 - The entire visible world is drawn by one `#version 300 es` fragment shader. A three -vertex fullscreen triangle launches the raymarch.
 - Terrain height `H(p)` combines rotating -domain FBM layers: a base plain, a mountain mask, ridged peaks, a river channel, and lake carving below sea level.
 - Terrain is marched with an adaptive step, refined by bisection; normals come from finite differences; sun shadows are soft ray -marched shadows.
 - Trees use a DDA -style grid walk over 7 m cells, testing an analytic trunk -and -foliage SDF per candidate cell.
 - The identical hash/noise/FBM code is mirrored in JavaScript so the player walks on exactly the terrain the shader renders - no collision mesh needed.
 - Fog is integrated over a few exponential slices with blue -noise dithering to hide banding; tone mapping is ACES -ish with gamma correction and vignette.
 - Rendering resolution scales automatically between 25% and the selected maximum to hold ~55 fps.

## Project layout

```text
.
└── index.html        # everything: CSS, HTML, GLSL fragment shader, and JS
```

## License

MIT - do whatever you like with it.

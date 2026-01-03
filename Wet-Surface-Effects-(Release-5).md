## Overview

Starting in release 5 it is now possible to make layers apply a wet surface effect to surfaces, this includes a shiny/wet look, puddles and animated rain ripples. This works like deferred decals and requires [Deferred](https://github.com/LGhassen/Deferred) to work, if Deferred is not installed, the effects won't load at all.

The effect is handled differently for Terrain surfaces, Scenery surfaces (buildings and statics) and parts. Parts only get a wet effect while static surfaces also get puddles and ripples. The surfaces are distinguished via the [stencil values](https://github.com/LGhassen/Deferred?tab=readme-ov-file#stencil-buffer-usage) set by Deferred, when using custom part/static shaders they need to use the correct stencil values.

Wet surfaces are handled per-planet and are simulated in the background, wetness and puddles will accumulate and dry off-screen at different locations, they also work in time warp and when loading save games to load/simulate the correct state.

![alt](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExdHFiZDlsMXYyNnVueHdxdXAzcHgzaWwzZ291MW1zdzZuNG9nNXAyOCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/WiD9alaju0UagwUF5r/giphy.gif)

![alt](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExMHFuanN5NXBjYTM4aGZmOG14ZWx5MTNiY3Aza2pid280N2ZvbWVjeiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/VXCDejbFgnKUAo9bnE/giphy.gif)

## Configuration

A single wet surfaces config is added per-planet, cloud layers then define (per-type) how much the current cloud type "feeds" the wet surfaces via a [wet surfaces intensity](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Raymarched-cloud-configuration#cloudtypes) setting in the cloud type.
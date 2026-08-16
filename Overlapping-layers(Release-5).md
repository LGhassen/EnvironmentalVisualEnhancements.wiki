## Overview

Starting at release 5, separate layers can now overlap in altitudes or exist at the same altitude ranges. In previous versions, layers had to be in separate altitude ranges or they would render incorrectly on-screen.

This feature allow for more freedom and more complex cloud formations.

Example of overlapping a base layer to create a realistic cumulonimbus cloud with flanking lines

![alt](https://ik.imagekit.io/rybmbao5c/Volumetrics/wiki/68747470733a2f2f696d61676573322e696d67626f782e636f6d2f32352f34652f393842547279544c5f6f2e6a7067.jpg)

The above formation is not possible to recreate in a single layer with the same "chaotic" look especially for where the overhangs are placed.

Overlapping layers will only shadow each other through the [light volume](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Light-volume-(Release-4))

## Configuration and limitations

For performance, a combined volume is not practical so the rendering still happens in separate passes for different layers. The occlusion between different cloud layers that overlap is approximative and it's important to render the layers in order of decreasing density to get the best results. [Raymarching settings](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Raymarched-cloud-configuration#raymarchingsettings) now include an overlap render order for every layer which has to be set manually.

In general for an earth-like config with fog/rain, a main layer and a less dense cumulonimbus layer, the rendering order should be (from densest to thinnest):
Main layer -> cumulonimbus layer -> fog layer

So the overlapRenderOrder values for these layers has to reflect this, they can be set to (0, 1, 2) respectively, or any increasing values like (-1, 10, 120) as long as they are set in the correct order. Setting the same value for different layers is undefined and will cause them to render in a random order if they overlap (if they don't overlap then everything still renders correctly as before release 5).

Example of the impact of rendering order: Left: Thinner layers first, leads to more visible occlusion issue on complex cases. Right: Denser layers first, better results.

![alt](https://ik.imagekit.io/rybmbao5c/Volumetrics/wiki/68747470733a2f2f696d61676573322e696d67626f782e636f6d2f33332f66622f32764a546a686c515f6f2e706e67.png)

Overlapping layers has a small additional performance overhead compared to having layers of the same heights which don't overlap.
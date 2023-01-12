This section describes how the Raymarched clouds work and some key Concepts

- [Overview](#overview)

## Overview

The clouds are modeled using a combination of 2D textures (equirectangular or cubemaps) which define where and how clouds appear, and 3d noise to add detail to the shapes created from the 2D textures. This is done for every cloud layer.

## Coverage map

This map holds the "coverage" value which defines how much cloud over should appear at each point. A value of 0 is a clear sky, a value of 1 is fully overcast, note that values in-between don't make the cloud more or less transparent, instead they make the clouds inflate and deflate in a natural way.

Examples from terragen but the principle is the same:

![](https://planetside.co.uk/wiki/images/8/86/EasyCld_95_MainTab_Coverage0p4.jpg)

![](https://planetside.co.uk/wiki/images/0/02/EasyCld_96_MainTab_Coverage1.jpg)

Satellite cloud maps work well as coverage maps but they can look flat and uniform inside the covered areas.

For this reason I typically layer them with noise generated with software like [TerraNoise](https://www.guruware.at/main/terraNoise/index.html) (a simple perlin noise at the right frequency is enough to start, layer it in with photoshop but set the minimum value of the noise to be a middle value instead of 0 so it doesn't eat your cloud map) or paint over them by hand with the in-game cloud painter.

## Time settings
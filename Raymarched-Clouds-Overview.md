This section describes how the Raymarched clouds work and some key Concepts

## Overview

The clouds are modeled using a combination of 2d textures (equirectangular or cubemaps) which define where and how clouds appear, and 3d noise to add detail to the shapes created from the 2d textures. This is done for every cloud layer.

Volumetric cloud layers should not overlap (in altitudes) as then they will render incorrectly.

## Coverage map

This map holds the "coverage" value which defines how much cloud cover should appear at each point. A value of 0 is a clear sky, a value of 1 is fully overcast, note that values in-between don't make the cloud more or less transparent, instead they make the clouds inflate and deflate in a natural way.

You can get a feel for how this works in-game by using the [painter tool](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/In-game-Cloud-Painter)

Examples from terragen but the principle is the same:

![](https://planetside.co.uk/wiki/images/8/86/EasyCld_95_MainTab_Coverage0p4.jpg)

![](https://planetside.co.uk/wiki/images/0/02/EasyCld_96_MainTab_Coverage1.jpg)

Satellite cloud maps work well as coverage maps but they can look flat and uniform inside the covered areas.

For this reason I typically layer them with noise generated with software like [TerraNoise](https://www.guruware.at/main/terraNoise/index.html) (you can generate a spherical/equirectangular noise directly with the aforementioned software, a simple perlin noise at the right frequency is enough to start, layer it in with photoshop but set the minimum value of the noise to be a middle value instead of 0 so it doesn't eat your cloud map) or paint over them by hand with the [painter tool in-game](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/In-game-Cloud-Painter). For this reason the coverage map used by the raymarched cloud layer can be distinct from the 2d MainTex used by the 2d layer.

Example: Detail of a satellite image layered with noise, this works well in-game and the noise in the 2d texture interacts with the 3d noise to produce a good level of variation:

![](https://i.imgur.com/5sfpXlr.png)

Feel free to experiment.

## Cloud type map

This map is sort of like a "biome map" of the clouds, it controls where specific types of clouds appear.

Once you've configured your cloud types (see related [config section](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Raymarched-cloud-configuration#cloudtypes)), you can paint on this map where they appear.

If you have n cloud types, then each cloud type will be indexed on the map by the value (i-1)/(n-1) * 255 where i is the index of the cloud in the list.

So accordingly if you have 4 cloud types:

* Cloud type 1 is 0
* Cloud type 2 is 85
* Cloud type 3 is 171
* Cloud type 4 is 255

Values in between cloud types are an interpolation of both (note that all the properties are interpolated, vertical profile, noise size etc).

You can have 16 cloud types max per layer, if you need to have more contact me and I can add them, though probably on a 8-bit image you won't get good results anyway with that many types.

Example:

I have 5 cloud types defined, 3 for smaller ones, and 2 for towering clouds. The brightest values on the map will cause the big clouds to appear there.

Therefore by painting this:

![image](https://user-images.githubusercontent.com/11978271/212299942-5c0919b3-6be4-44dc-b2d3-fbe90f14e03c.png)

We get this:

![](https://i.imgur.com/6xvUrKa.png)

This is easiest to understand and manipulate if you use the [painter tool in-game](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/In-game-Cloud-Painter) as then you don't have to mess with intermediate values, you just select the cloud type you want and paint directly.

I typically also use noise as a base to create variation of small size clouds and then paint the big formations in-game.

3 Cloud types were used to make the volcanoes on Laythe

![](https://i.imgur.com/W2L2e0c.png)
## Cloud color map

A color map the cloud at that location will use, if used this color will be multiplied by the configurable color variable of the cloud layer.

## Flowmaps (upcoming in Release 2)

Flowmaps are used to simulate the movement of clouds. They work by encoding directional information in the RGB channels of the texture. This is then used to make the clouds move locally. This can be used to make storms, moving bands on gas giants or other moving features.

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExM2MzZmEzNDM3OTdhNTUwNWViZjQ4NDg3NzA0NmQ1NzRmMjIxNmU1NyZlcD12MV9pbnRlcm5hbF9naWZzX2dpZklkJmN0PWc/7Q4kqjShJRrFHCCbd6/giphy.gif)

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExNWEyODZkOWRhMjc1ZTE1YjcwNDM3ZmJmMDBiNzhhOGRiNTM0ODAxMyZlcD12MV9pbnRlcm5hbF9naWZzX2dpZklkJmN0PWc/PGFq111lqBxqB3ePSv/giphy.gif)

The red channel encodes movement in the tangent direction, green channel in bitangent direction, and blue channel in up/normal direction. Encoded flow can be negative or positive, however [-1,1] has to be stored as [0, 1] in the image file, therefore a value of 0.5 for any channel means zero flow in that direction.

![](https://www.opengl-tutorial.org/assets/images/tuto-13-normal-mapping/NTBFromUVs.png)

Painting a flowmap texture is challenging, think of it like trying to paint a normalmap by hand. For this reason I recommend using the in-game band and vortex tools (see related section [TODO add link when done]). Alternatively, an easy trick is to generate a curl field from a black and white image (for example from a gas giant texture). Generally a curl field will make stuff flow around painted features, so if you paint a soft sphere it will generate a swirl around it.

Generating a curl field is very easy:
* Generate a normalmap using a normalmap generator, you may have to blur the input image if you have a lot of high-frequency detail.
* Rotate the X and Y vectors by 90°, to accomplish this rotation just flip the R and G channels of your image, then you might have to invert either channel depending on how your normalmap was generated. Typically I've used https://cpetry.github.io/NormalMap-Online/ and only had to flip the R and G channels

![From left to right: Input, normal vectors, curl vectors](https://i.imgur.com/t2TIXdR.png)

_From left to right: Input, normal vectors, curl vectors_

For the raymarched volumetric clouds only the noise will be moved, coverage, cloud type and colormap information stays as is.

For the 2d clouds the main texture will be moved, bands can be painted in map view with the appropriate painting mode.

DDS compression will really mess up flowmaps and introduce artifacts, to avoid this rename your *.png file to *.truecolor and it will be loaded in-game without compression. You could also look into compressing them as DXT5_NM but I haven't tested it.

Another thing to keep in mind is that flowmaps and [noise detiling](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Temporal-upscaling-and-noise-detiling#noise-detiling) aren't compatible due to technical and performance reasons, therefore using a flowmap disables detiling by default. However they can be still enabled on a case by case basis but any given area on the cloud layer can only use either flow or detiling, this will cause visible seams between areas with flow and areas without (with have detiling), however this is fine if they are painted on disconnected areas (with empty coverage in-between), so for example I use this on the main layer on Kerbin to make some isolated hurricanes rotate, while the main layer can keep detiling, however on Jool where the bottom layer is all connected I disable detiling to avoid seams.

## Lightning (Added in Release 2)

![](https://i.imgur.com/My6PLSd.png)

Lightning can be added to cloud layers, it's configurable with a bolt texture, emitted light that affects scenery and clouds, as well as near and far sounds.

Check the related config section here: https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Lightning

## Particle fields (Added in Release 2)

## Ambient sounds (Added in Release 2)

## Inter-layer shadows

A volumetric layer can receive shadows from one other layer (which can be configured). The shadows are generated only from the 2d coverage map of the other layer.

![](https://i.imgur.com/LOWVxYv.png)

On thin rain/fog these shadows form godrays.

![](https://i.imgur.com/aY7obkR.png)

## Time settings

This is a new concept to make the clouds appear or disappear at certain points in time. To create things like intermittent rain, fog, cloud layers etc... This also affects the 2d layer so they are consistent  with the volumetrics.

See the relevant config section [here](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Time-settings)

When a cloud fully disappears it is not loaded and will not use any performance.

There are two transition modes:

* Coverage: Changes the coverage value while doing a transition, clouds appear to shrink or inflate while transitioning.
Example of clouds fading in: 

![](https://thumbs.gfycat.com/LeadingImmediateBobcat-size_restricted.gif)

* Density: Clouds slowly become more or less transparent but don't change shape, I typically use this for rain/fog.
Example of fog fading in:

![](https://thumbs.gfycat.com/TinyGrayAvocet-size_restricted.gif)


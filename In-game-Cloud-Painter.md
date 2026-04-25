## Overview

An in-game cloud painter can be accessed from the UI via the CloudPainterManager.

It can paint to cloud coverage, cloud type, cloud color, flowmaps and export textures.

When painting cloud coverage and types in-game, lightning and particles won't be able to "see" the new changes until the textures are saved to disk and reloaded in a game restart.

The stock weather configs are also on a timer (see [time settings](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Time-settings)), if you try to paint them while they are inactive it will look like nothing is happening, this is a common mistake.

## Usage

Open the UI with ctrl + alt + 0, then navigate to CloudPainterManager with the top right arrow.

Now just select the cloud layer you want and press paint.

![image](https://user-images.githubusercontent.com/11978271/212187512-7c62ab38-d16b-4a06-80c8-edb682a4f8b8.png)

Select a mode enter the brush values you want and start painting

When done you can save textures (they will be saved to GameData/EVETextureExports) or you can reset them to how they originally were.

You can also generated [Signed Distance Fields](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Signed-Distance-Fields-(Release-4)) from this screen.

Starting in release 5, a 2d cloud texture and a normalmap can be generated from the volumetric layer, this is used on Kerbin's stock configs.

## A note about editing and saving textures

The game always compresses uncompressed textures when starting up, so if you use the in-game textures to paint and then save them you will accumulate compression artifacts. To avoid this you can rename your .png files to .truecolor and they will be loaded uncompressed, you can then edit them in-game without quality loss. When done you can rename them back to .png or convert to .dds

## Live preview (release 5)

Starting in release 5, the painter renders in realtime what the current brush will paint, before clicking and "committing" to it, which makes it easier to paint complex formations, this works for all painting modes. Previously only a cursor would be shown.

![alt](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExZzFkMzJ2NjBxdzFzbWY2N3J3c3c2amo2eHB4ZmI3dTVqemtjY3RwaCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/vjyJ5oCnxh1vEbLCJ0/giphy.gif)

## Painting modes

* coverageAndCloudType: Paints both coverage and type (separate values)
* coverage: Paints only coverage
* cloudType: Paints only coverage
* colorMap: Paints color (for volumetrics), a colorMap needs to be present before loading the painter for this mode to appear.

* FlowMap paint modes (Release 2):
  * flowMapDirectional: Click and drag to paint flow in a given direction, can be fiddly. A volumetric flowmap needs to be present before loading the painter for the flowmap modes to appear
  * flowMapVortex: Click to paint a flow vortex, can set direction (cw/ccw)
  * flowMapBand: Paints a whole band in a given direction around the planet
  * scaledFlowMapDirectional: Same as flowMapDirectional but for scaledFlowmap, you should use map view to paint this. A scaled flowmap needs to be present before loading the painter for this mode to appear.
  * scaledFlowMapVortex: Same as flowMapDirectional but for scaledFlowmap
  * scaledFlowMapBand: Same as flowMapBand but for scaledFlowmap

* Tile paint modes (Release 5)
  * tile: Paint coverage and cloud type using tiles, see [relevant section](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Painter-tiles-(Release-5))
  * maskedTile: Paint using tiles, only where masks allow, see [relevant section](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Painter-tiles-(Release-5))

## Limitations
* Will create the same resolution textures as the textures you start with
* If a texture type isn't assigned to the layer before painting you will not be able to paint in that mode
* When painting cloud coverage and types in-game, lightning and particles won't be able to "see" the new changes until the textures are saved to disk and reloaded (you can export the textures, unload the painter and asign new textures).
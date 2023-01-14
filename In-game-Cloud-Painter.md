## Overview

An in-game cloud painter can be accessed from the UI via the CloudPainterManager.

It can paint to cloud coverage, cloud type and cloud color and export textures.


## Usage

Open the UI with ctrl + alt + 0, then navigate to CloudPainterManager with the top right arrow.

Now just select the cloud layer you want and press paint.

![image](https://user-images.githubusercontent.com/11978271/212187512-7c62ab38-d16b-4a06-80c8-edb682a4f8b8.png)

Select a mode (coverage, type, coverage+type, color), enter the brush values you want and start painting


See youtube video:
[![See youtube video](https://i.ytimg.com/vi/a96inAa04q4/maxresdefault.jpg)](https://www.youtube.com/watch?v=a96inAa04q4)

When done you can save textures (they will be saved to GameData/EVETextureExports) or you can reset them to how they originally were.

## Limitations
* Doesn't support cubemaps for now
* Doesn't correctly handle any alphamaps apart from alphamap_R
* Will create the same resolution textures as the textures you start with
* If a texture type isn't assigned to the layer before painting you will not be able to paint in that mode
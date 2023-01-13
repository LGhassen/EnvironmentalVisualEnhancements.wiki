This section describes how to configure the raymarched clouds. All configurations can be made in-game.

To add a volumetric layer add a layerRaymarchedVolume node to your clouds Object


# LayerRaymarchedVolume settings

* Color: Color of the volumetric layer, will be multiplied by the value of the color map if used.

* SkylightMultiplier: How much light the clouds receive from the (Scatterer) sky, this ignores tint at the moment.

* ReceiveShadowsFromLayer: Name of a layer on the same planet to receive shadows from, needs to be a layer with raymarched volumetrics, the coverage map of the volumetrics will be used.

* ReceivedShadowsDensity: Density of the received shadows. Adjust to taste

* ScaledFadeStartAltitude and ScaledFadeEndAltitude: Altitudes at which the volumetrics start and end fading into the scaled layer. Needs to be the same for all layers on the same planet (otherwise the min value is used anyway).

* UpwardsCloudSpeed: Speed in m/s at which the noise will be scrolled through the volume upwards. Can have negative values for noise going downwards. Use negative values for rain for example and positive values for clouds.

* DetailNoiseTiling: The size at which the detail noise will be tiled, see the noise section below for explanation.

## Noise

3d noise is used to add detail to the cloud and can be configured here. A small 3d noise texture is generated via these settings.

It will be sampled twice:

* One sample per cloud type (called baseNoise), with size configurable per cloud type.

* One global sample (called detailNoise), with size configurable globally, but strength configured per cloud type.

Settings:

You can add a worley node for worley noise, perlin node for perlin noise, or both for a mix (perlin-worley).

Each nopde will have these settings:

* Octaves: The number of times noise is layered. [Explanation](http://www.campi3d.com/External/MariExtensionPack/userGuide5R4v1/Understandingsomebasicnoiseterms.html#Octaves)
* Periods: How many periods of noise, how fine/small the noise will be. This is the same as [Frequency](http://www.campi3d.com/External/MariExtensionPack/userGuide5R4v1/Understandingsomebasicnoiseterms.html#Frequency)
* Brightness: The brightness
* Contrast: The contrast
* Lift: Raises the lowest values of the generated noise. Use if the  noise has too many gaps and the gaps are eating your cloud texture.

There is no in-game preview of the noise generated but it will be added. For now you can preview it on the clouds themselves.

## CoverageMap

## CloudTypeMap

## CloudColorMap 

## CloudTypes

## RaymarchingSettings
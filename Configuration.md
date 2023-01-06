This page will cover the new additions to the configs, including raymarched volumetrics, in-game editor and time settings

# Raymarched Volumetrics

## Global quality settings

### Temporal upscaling

Temporal upscaling is the main optimization used for raymarched volumetrics, settings can be changed in-game in a specific manager (RaymarchedCloudsQualityManager) and applied immediately. 

### Nontiling noise



## Configuration

Add a layerRaymarchedVolume to an existing CloudsObject. It's a new node at the same level as layer2D or layerVolume.
LayerVolume (the old particle clouds) and the new layerRaymarchedVolume are not compatible, if you add both at the same time the results will be broken and unpredictable.

### CoverageMap

### Noise

### CloudTypes

### Fade to scaledSpace

### RaymarchingSettings

### Color and ColorMap



## Time settings

# In-game volumetrics map editor
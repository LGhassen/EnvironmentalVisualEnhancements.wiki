Time settings is a new node you can add to the Cloud object to enable/disable the layer in time cycles, it applies to the 2d cloud layer and the raymarched volumetrics. It doesn't apply to legacy particle volumetrics (for now).

## Adding time settings

Add the timeSettings node to your cloud layer or add it via the UI: [insert image]

## Variables

[insert diagram explaining time settings here]

* RepeatInterval: How much time before the cycle (clouds being active then inactive) repeats

* Duration: How long the clouds stay active, this is a subset of RepeatInterval

* FadeTime: How long to fade the clouds in when they start being active, and to fade them out. These are subsets of Duration.

* Offset: Offset the time at which the cycle starts. Otherwise the first cycle starts at the game's universal time of 0.

* FadeMode: Coverage or Density. See what they do [here](https://github.com/LGhassen/EnvironmentalVisualEnhancements/wiki/Raymarched-Clouds-Overview#time-settings)
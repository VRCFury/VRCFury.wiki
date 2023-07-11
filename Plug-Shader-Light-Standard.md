This is the compatibility standard for shaders which deform meshes (plugs) toward a target (sockets).

# Lights

Each socket consists of two lights:

## Main Light
* Positioned at entry point of socket
* Color RGBA = (0,0,0,0)
* Range: 0.41 for hole, 0.42 for ring
* Intensity: 1
* Render Mode: Not Important

## Normal Light
* Positioned (approximately) 1cm outside of socket.
  * Minor variation in distance (for instance, when scaling) is acceptable.
  * Try to remain < 5cm in all circumstances to avoid conflicts with other nearby sockets.
* Color RGBA = (0,0,0,0)
* Range: 0.45
* Intensity: 1
* Render Mode: Not Important

# Other Options

## Modern Alt Channel
* Main Light Range shall be 0.47 for hole, 0.48 for ring
* Normal Light Range shall be 0.49
* Trailing 3 bits of BOTH Main AND Normal Light Alpha shall represent the channel number.
  * Example:
  * Alt Channel 1 is represented as alpha `0b00000000`
  * Alt Channel 8 is represented as alpha `0b00000111`
  * Decoding the channel number in shader shall be accomplished with:
    * `channel = int(alpha * 255) & 7 + 1`
* Supported by SPS, TPS. Unsupported by DPS.

## Legacy Alt Channel
* Main Light Range shall be 0.43 for hole, 0.44 for ring
* Normal Light Range shall be 0.46
* Supported by SPS, DPS. Unsupported by TPS.

## Optional Normal Light
* The normal light may optionally be left out. If missing, the main light shall be targeted directly.
* Supported by SPS, TPS. Unsupported by DPS.

## Optional Main Light
* The main light must never be left out, HOWEVER in the case that it is not found due to shader jank,
  the normal light may optionally be used in place of the main light.
* Supported by SPS. Unsupported by DPS, TPS.

## Legacy Alpha
* Socket lights generated in old systems used alpha=255. If the light color ALPHA is `0b11111111`, it should be interpreted as ZERO (0b00000000).

## Alternate Ranges
* For legacy reasons related to the original DPS shader, the range of some extremely old socket lights may have any multiple of 0.1 subtracted.
* This means 0.31 could represent a hole.
* These legacy values should NEVER be used in newly generated lights. Changing the range does not help with conflicting lights!! Always use 0.4x!
* Ranges > 0.5 are INVALID and should never be considered, even if supporting these legacy multiples.
* Supported by DPS, SPS. Unsupported by TPS.

# Examples

Hole on default channel:
```
Main ~ Range=0.41 Alpha=0b00000000
Normal ~ Range = 0.45 Alpha=0b00000000
```

Ring on legacy alt channel:
```
Main ~ Range=0.44 Alpha=0b00000000
Normal ~ Range = 0.46 Alpha=0b00000000
```

Ring on modern alt channel 4:
```
Main ~ Range=0.48 Alpha=0b00000011
Normal ~ Range = 0.49 Alpha=0b00000011
```

Legacy range hole with legacy alpha on default channel:
```
Main ~ Range=0.11 Alpha=0b11111111
Normal ~ Range = 0.15 Alpha=0b11111111
```
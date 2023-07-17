This is the compatibility standard for shaders which deform meshes (plugs) toward a target (sockets).

# Lights

Each socket consists of two lights:

## Main Light
* Positioned at entry point of socket
* Color RGBA = (0,0,0,`<see below for alpha>`)
* Range: 0.41 for hole, 0.42 for ring
* Intensity: 1
* Render Mode: Not Important

## Normal Light
* Positioned (approximately) 1cm outside of socket.
  * Minor variation in distance (for instance, when scaling) is acceptable.
  * Try to remain < 5cm in all circumstances to avoid conflicts with other nearby sockets.
* Color RGBA = (0,0,0,`<see below for alpha>`)
* Range: 0.45
* Intensity: 1
* Render Mode: Not Important

# Enhanced Sockets

If the first two bits of the alpha channel == 3 (`0x01??????`) AND the range is `0.41 || 0.42 || 0.45 || ((0.451 < range && range < 0.485)`, then the socket is "enhanced" and the following options are available.
The following options should ONLY be parsed when the first two bits are 01. The alpha bits should always match between the main and normal lights.

## Socket type
`0x??**????`
These two bits represent the socket type. This trumps the type specified by the light range.
`0 (0b00)` = hole
`1 (0b01)` = ring
`2 (0b02)` = normal

## Other Bits
`0x????****`
The last 4 alpha bits are reserved and should be 0.

## Alternate Channels
There are 17 alternate channels available which affect the light range. Plugs should only target sockets that are on their exact same channel.

To convert from range to channel:
```
if (0.451 < range && range < 0.485) {
  channel = round((range - 0.452) / 0.002) + 1
} else {
  channel = 0
}
```

To convert from channel to range:
```
if (channel == 0) {
  range = // 0.41/0.42/0.45 depending on socket type (see above)
} else if (1 <= channel <= 17) {
  range = (channel - 1) * 0.002 + 0.452
} else {
  exception
}
```

# Other Quirks

## Optional Normal Light
* The normal light may optionally be left out. If missing, the main light shall be targeted directly.
* Supported by SPS, TPS. Unsupported by DPS.

## Optional Main Light
* The main light must never be left out, HOWEVER in the case that it is not found due to shader jank,
  the normal light may optionally be used in place of the main light. This should only be used in the shader
  if the socket is Enhanced, since then the socket type will be available.
* Supported by SPS. Unsupported by DPS, TPS.

## Alternate Ranges
* For legacy reasons related to the original DPS shader, the range of some extremely old socket lights may have any multiple of 0.1 subtracted.
* This means 0.31 could represent a hole.
* These legacy values should NEVER be used in newly generated lights. Changing the range does not help with conflicting lights!! Always use 0.4x!
* Ranges > 0.5 are INVALID and should never be considered, even if supporting these legacy multiples.
* Supported by DPS, SPS. Unsupported by TPS.

# Examples

Ring on default channel:
```
Main ~ Range=0.41 Alpha=0b10010000
Normal ~ Range=0.45 Alpha=0b10010000
```

Ring on modern alt channel 4:
```
Main ~ Range=0.458 Alpha=0b10010000
Normal ~ Range=0.458 Alpha=0b10010000
```

Weird legacy hole:
```
Main ~ Range=0.11 Alpha=0b11111111
Normal ~ Range=0.15 Alpha=0b11111111
```

Weird legacy hole:
```
Main ~ Range=0.41 Alpha=0b00000000
Normal ~ Range=0.15 Alpha=0b00000000
```
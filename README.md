# FiveM-mapclean

Removes Scaleform elements from the minimap overlay in FiveM.

## Removed Elements

- Health and armor bars
- GPS distance indicator
- Aircraft altimeter
- Aircraft artificial horizon

## Installation

### Standalone Resource

1. Download or clone this repository.
2. Place the `FiveM-mapclean` folder into your server's resources directory.
3. Add `ensure FiveM-mapclean` to your `server.cfg`.

### Existing HUD Resource (Recommended)

It is highly recommended to place `minimap.gfx` inside the `stream` folder of an existing HUD resource.

This avoids having to maintain a separate resource solely for streaming the modified gfx file.

## Compatibility

- Taken from **GTA V Build:** 3889 (Legacy)
- Tested on **FiveM Artifact:** 38435

## Important

**If you are unfamiliar with how streamed Scaleform files work, do not replace existing `minimap.gfx` files in other HUD resources.**

Replacing this gfx can break existing HUD minimaps. Make sure you understand which resource is currently responsible for streaming your minimap Scaleform before making any changes.

## Disclaimer

This repo contains a modified `minimap.gfx` from Grand Theft Auto V. The original asset is the property of Rockstar Games / Take-Two Interactive. No license is granted. Shared for free, non-commercial use with FiveM.

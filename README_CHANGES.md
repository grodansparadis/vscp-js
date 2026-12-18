# Changes in vscp-js

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

- Class and type definitions: CLASS1.ENERGY_STATUS (108: Type=1 Energy price, Type=2 Energy prices published) and CLASS2.LEVEL1.ENERGY_STATUS (620), from vscp-classes
- Fixed VSCP2_TYPE_PROTOCOL_WRITE_REGISTER_DIRECT (8cd0da4)
- Added level II classes (d17d25b)
- Added level II new level II classes (a3178f3)
- Updated classes/types to latest (e9778f7)
- removed patreon (55b29a0)
- Added class2.security (e199c48)
- Class/type data update (b7f62e7)
- Class defintions updated (269d3a1)
- authdomain and passwordHash is not used for ws1 protocol anymore (2314cff)
- Removed company reference (063222c)
- Updated copyright (9812a5e)
- Updated class defs (e5ff82c)
- configure changed to configuration     CLASS1.CONFIGURE ->  CLASS.CONFIGURATION (3f46fb3)
- Updated class/type definitions to latest (c40b414)
- Updated class/type definitions to latest (1f28c37)
- Docs integrated into repository (817b8c8)
- Updated class defs (328b088)

## v1.0.1 - 2020-04-26

- class/type definitions updated (c21c5fa)
- Added  types to class.information as suggested by torky (2cab4de)
- Updated copyright (64c8d5b)
- Added connect/disconnect/reconnect events (b5abc25)
- Incorporating fixes from Andi (aedaf1f)
- Added CLASS2.PROTOCOL, Type=42, High Level Object (ea18f58)
- Fixed duplicat label problem (58da537)
- Updated class/type definitions. See spec. history (c26c46a)
- Correction in spec by troky (1db8535)
- New security/control events added (d55e8c3)
- Added class1.control, type=44 (c8f3350)
- Added index/zone/subzone to 90/52 and 90/52 (8ed7603)
- CLASS1.WEATHER/CLASS1.WEATHER_FORECAST Type=52 UV Index added (730eee6)
- Should be hex value (0f397cd)

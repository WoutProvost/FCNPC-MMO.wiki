Everything in the include is prefixed with `MMO_`.<br/>
Questions can be asked in the [forum thread](http://forum.sa-mp.com/showthread.php?p=3733074).
* [Constants](./Constants)
* [Functions](./Functions)
* [Callbacks](./Callbacks)
* [Systems](./Systems)

## Requirements
* A [samp version](http://www.sa-mp.com/download.php) which is compatible with the latest FCNPC version.
* The latest working version of [FCNPC](https://github.com/ziggi/FCNPC).
* The latest working version of [FCNPC-AI](https://github.com/WoutProvost/FCNPC-AI).
* Optionally, [MapAndreas v1.2.1](https://github.com/Southclaws/samp-plugin-mapandreas).

## Download
The latest version can be found on the [releases page](../releases).

## Installation
* Put the `FCNPC-MMO.inc` file in the `pawno/include` folder.
* Put `#include <FCNPC-MMO>` in the filterscript/gamemode you want to use the include in.
* Any [redefinitions](./Constants) should be put before `#include <FCNPC-MMO>`.

## Special thanks
Many people have (indirectly) contributed to make this system possible:
- [OrMisicL](https://forum.sa-mp.com/member.php?u=197901) and [ZiGGi](https://forum.sa-mp.com/member.php?u=36935) (and any others who worked on this awesome plugin) for the [FCNPC](https://github.com/ziggi/FCNPC) plugin.
- [Incognito](https://forum.sa-mp.com/member.php?u=925) for the [streamer](https://github.com/samp-incognito/samp-streamer-plugin) plugin used in (some of) the example scripts.
- [Austin](https://forum.sa-mp.com/member.php?u=2790) and [[NoV]LaZ](https://forum.sa-mp.com/member.php?u=29025) for their [sound array](https://pastebin.com/A1PbQZPd) used in (some of) the example scripts.
- SA-MP team for [SA-MP](https://www.sa-mp.com) and the server package.
- Rockstar Games for [GTA San Andreas](https://www.rockstargames.com/sanandreas).
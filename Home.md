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
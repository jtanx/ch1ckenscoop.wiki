# Description

Controls how much health the medical satchel will heal before destroying itself. Base value comes from marine skills, and setting this to a positive or negative number will add or subtract from that value respectively.

Note: If the time limit set int [asw\_healgrenade\_duration](asw_healgrenade_duration) is reached before this value, the satchel will self-destruct anyway.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r252](https://code.google.com/p/ch1ckenscoop/source/detail?r=252) | `0.0`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Float](Float)                  |
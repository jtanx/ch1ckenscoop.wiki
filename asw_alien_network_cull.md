# Description

If this cvar's value is greater than 0, network culling will be active for the aliens.
This means that they will check for each player to see if that player can see them, and if they can't see this alien, it won't be sent to that player.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r309](https://code.google.com/p/ch1ckenscoop/source/detail?r=309) | `1100`      | [FCVAR\_NONE](FCVAR_NONE) | [Int](Int)                      |
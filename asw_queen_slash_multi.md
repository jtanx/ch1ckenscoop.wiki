# Description

This cvar was added to fix a bug in the queen's slash attack. The bug would cause the queen to apply the damage set in asw\_queen\_slash\_damage to whatever it was attack more than once per swipe (usually 5 times per swipe). Setting this to 0 only allows the queen to attack something once per swipe.


| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r7](https://code.google.com/p/ch1ckenscoop/source/detail?r=7) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Bool](Bool)                    |
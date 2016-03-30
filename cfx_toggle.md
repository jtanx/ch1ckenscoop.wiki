# Description

This command toggles client effects for a player. It is intended to be used only by the sourcemod plugin "asw\_cfx.smx", but if you need to use it for debugging or something, you can use it too.

`cfx_toggle <player index> <bool on/off>`

So for example:

`cfx_toggle 3 0`

would turn off client effects for the 3rd player. You can get player indexes by using the `status` command (hint: it's the second number from the left).

| **Revision Added** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:--------------------------|:-----------------------------------|
| [r385](https://code.google.com/p/ch1ckenscoop/source/detail?r=385) | [FCVAR\_NONE](FCVAR_NONE) | [Int](Int)/[Bool](Bool)      |
To avoid spamming the wiki with tons of asw\_hordemode cvars, I've decided to aggregate them all onto this page.


---

**Table of Contents**


---


# Core Hordemode Cvars

#### asw\_hordemode

Enables/disables hordemode.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Bool](Bool)                    |

#### asw\_hordemode\_debug

Shows debug messages for hordemode. Set to 2 for more verbose messages.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_update\_mode

If non-zero, update this often. If zero, update only after each horde has finished spawning.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_mode

Set to 0 to randomize alien healths only. Set to 1 to randomize spawned aliens and healths (binary setting + max horde size settings + health cvars). Set to 2 to randomize spawned aliens only (binary setting + max horde size settings), while not changing alien healths.

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_aliens

Binary flags of aliens to spawn. Note: will not spawn aliens set in this cvar if their max spawn is 0.

Flags are as follows:

  * Drone: 1
  * Buzzer: 2
  * Parasite: 4
  * Shieldbug: 8
  * Drone Jumper: 16
  * Harvester: 32
  * Defanged parasite: 64
  * Queen: 128
  * Boomer: 256
  * Ranger: 512
  * Mortar: 1024
  * Shaman: 2048
  * Uber Drone: 4096
  * Beta Drone: 8192
  * Beta Shieldbug: 16384
  * Beta Harvester: 32768

All aliens would be `65535`. So if you wanted to spawn all types of drones and rangers, the equation would be this:

`1 + 16 + 4096 + 512 = 4625`

| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `65535`     | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

# Alien Health Cvars

All cvars in this category do the same thing: Set the minimum or maximum health for an alien. The health for the alien is a random number between these two cvars.

## Drones

#### asw\_hordemode\_drone\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `50`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `25`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Uber Drones

#### asw\_hordemode\_drone\_uber\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `350`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_uber\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `275`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Drone Jumpers

#### asw\_hordemode\_drone\_jumper\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `45`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_jumper\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `30`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Drones

#### asw\_hordemode\_drone\_beta\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `50`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_beta\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `25`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Buzzers

#### asw\_hordemode\_buzzer\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `35`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_buzzer\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `10`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Parasites

#### asw\_hordemode\_parasite\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `35`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_parasite\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `20`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Defanged Parasites

#### asw\_hordemode\_parasite\_safe\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `20`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_parasite\_safe\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `10`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Shieldbugs

#### asw\_hordemode\_shieldbug\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1500`      | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shieldbug\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `750`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Shieldbugs

#### asw\_hordemode\_shieldbug\_beta\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1500`      | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shieldbug\_beta\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `750`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Harvesters

#### asw\_hordemode\_harvester\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `325`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_harvester\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `150`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Harvesters

#### asw\_hordemode\_harvester\_beta\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `325`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_harvester\_beta\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `150`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Queens

#### asw\_hordemode\_queen\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `2500`      | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_queen\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1000`      | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Boomers

#### asw\_hordemode\_boomer\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `900`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_boomer\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `750`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Rangers

#### asw\_hordemode\_ranger\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `125`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_ranger\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `75`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Mortars

#### asw\_hordemode\_mortar\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `425`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_mortar\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `300`       | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Shaman

#### asw\_hordemode\_shaman\_health\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `80`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shaman\_health\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `45`        | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

# Alien Maximums/Minimums

All cvars in this category do the same thing: Set the minimum or maximum number of an alien to spawn. The number to spawn is chosen as a random number between these two cvars.

## Drones

#### asw\_hordemode\_drone\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Uber Drones

#### asw\_hordemode\_drone\_uber\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_uber\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Drone Jumpers

#### asw\_hordemode\_drone\_jumper\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_jumper\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Drones

#### asw\_hordemode\_drone\_beta\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_drone\_beta\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Buzzers

#### asw\_hordemode\_buzzer\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_buzzer\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Parasites

#### asw\_hordemode\_parasite\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_parasite\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Defanged Parasites

#### asw\_hordemode\_parasite\_safe\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_parasite\_safe\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Shieldbugs

#### asw\_hordemode\_shieldbug\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shieldbug\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Shieldbugs

#### asw\_hordemode\_shieldbug\_beta\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shieldbug\_beta\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Harvesters

#### asw\_hordemode\_harvester\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_harvester\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Beta Harvesters

#### asw\_hordemode\_harvester\_beta\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_harvester\_beta\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Queens

#### asw\_hordemode\_queen\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_queen\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `0`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Boomers

#### asw\_hordemode\_boomer\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_boomer\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Rangers

#### asw\_hordemode\_ranger\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_ranger\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Mortars

#### asw\_hordemode\_mortar\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_mortar\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |


---


## Shaman

#### asw\_hordemode\_shaman\_max
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |

#### asw\_hordemode\_shaman\_min
| **Revision Added** | **Default** | **[Flags](CvarFlags)** | **[Parameter Type](ParamType)** |
|:-------------------|:------------|:--------------------------|:-----------------------------------|
| [r326](https://code.google.com/p/ch1ckenscoop/source/detail?r=326) | `1`         | [FCVAR\_CHEAT](FCVAR_CHEAT) | [Int](Int)                      |
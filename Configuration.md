# Configuration

Here you will find details on how to configure the mod. Each section details what you can enable/disable and change values.

In 1.16+, the configuration file is in the `.minecraft` folder at `config/frikinzis-fauna-common.toml`.

## Birds Configuration
This is what an example individual bird configuration looks like:

	`#Enable/disable raven spawns`

	`"Raven Spawns" = true`

	`#Spawn weight for raven`

	`"Raven Spawn Weight" = 25`

	`#Min group for raven`

	`"Raven Min Group" = 1`

	`#Max egg clutch size for ravens`

	`"Raven Clutch Size" = 7`

	`#Max group for raven`

	`"Raven Max Group" = 3`

	`#Hatch chance for each raven egg`

	`"Raven Hatch Chance" = 0.4`

`Bird Spawns` dictates whether a bird will spawn naturally or not in the world.

`Bird Spawn Weight` dictates how common a bird should spawn. The higher the number, the higher the spawn rate.

`Min Group` represents the smallest number of birds that can naturally spawn together in a group. 

`Max Group` represents the maximum naturally spawned group size.

`Hatch Chance` is the probability that an egg will successfully hatch into a baby. Set it to 1.0 if you want guaranteed hatching.

## Gameplay
### Animal behavior
```
    # Enable or disable eagles throwing prey up high upon contact
    B:"Gameplay: Eagle throwing prey up high"=true
```
Set to true if you want eagles to throw their prey into the air, and false if you don't. The default is true.

```
    # Set to true if you want eagles to naturally attack other animals when untamed
    B:"Gameplay: Eagles attack other animals"=true
```
You can disable eagles naturally attacking other mobs when untamed by putting false. The default is true.

```
    # Enable or disable ravens giving gifts
    B:"Gameplay: Raven giving gifts"=true
```
Tamed ravens usually drop their owners a random gift. Set to false if you don't want this.

```
    # Enable or disable tamed birds (parrots, ravens, doves) following
    B:"Gameplay: Tamed birds follow"=true

    # Enable or disable tamed raptors following
    B:"Gameplay: Tamed raptors follow"=true
```
Tamed birds usually follow their owners around. Set to false if you don't want this to be the case for either normal birds or raptors.

### Mutation Chances
You can increase or decrease the rarity of a breed-only mutation to occur in the configuration. As an example:

```
    # Chance of mutation occuring when breeding lovebirds (1/x, so the higher the number the lower the chance)
    I:"Gameplay: Mutation chance for lovebirds"=10
```
In the default configuration, the chance of getting a mutation color is 1/10. You can adjust this number to be higher or lower. A higher number means a rarer chance. Note, if you set it to 1, the offspring will always have a mutation, so this isn't recommended.

### Trading, fishing 
These configuration options allow you to disable fishing Frikinzi's Fauna fish items and villager trades. 

```
    # Set to true if you want this mod's fish to be in fishing loot
    B:"Gameplay: Fishing"=true

    # Enable or disable villager trades with Creatures items
    B:"Gameplay: Villager trades"=true
```

## Spawning
You can enable or disable spawning of certain animals or all of them.

### All spawns
```
    # Enables natural spawning of entities from Creatures.
    B:"Spawns: All spawns"=true
```
If this is set to false, no animals from this mod will spawn naturally. Note that just because it is set to true, doesn't mean all of the animals will spawn (depending on your configuration for the other animals).

### Individual animal spawn configuration
An example of how you can configure the spawning of an animal:

```
    # Spawn weight of Barn Owls. (default: 30)
    I:"Spawns: Barn owl spawn rate"=30

    # Enables natural spawning of Barn Owls.
    B:"Spawns: Barn owl spawns"=true
```

A higher number for the spawn rate means they will spawn more frequently, and a lower number means they are rarer. 

If you want to disable barn owls from spawning, for example, set "Spawns: Barn owl spawns" to false. 

### Fishing despawning
```
    # Set to true if you want fish to despawn naturally
    B:"Gameplay: Fish Despawn"=true
```
Note that if you don't let them despawn naturally, they may flood your world. 
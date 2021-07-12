The Hyperspace expansion is an expansion that allows space crafts to travel at faster than light speeds betweel two locations in a space world, or between two space worlds

# config.yml
```yaml
Hyperspace world: Hyperspace
Hyperspace travel speed: 300.0
Hyperspace warmup ship size multiplier: 0.0
Beacon range: 200
Hyperspace enter sound: 'entity.enderman.teleport'
Hyperspace exit sound: 'entity.enderman.teleport'
Hyperspace charge sound: 'entity.ender_dragon.ambient'
Max hyperdrives on craft:
  Starfighter: 1
  Starship: 2
Max gravity wells on craft:
  Starfighter: 1
  Starship: 2
Allowed craft types for hyperspace sign:
  - Starfighter
  - Starship
Allowed craft types for jump command:
  - Starfighter
  - Starship
Hypermatter:
  type: EMERALD
  name: ''
Extra mass shadow range:
  planets: 0
  stars: 0
```

# Means to travel through hyperspace
## Beacons
Currently, beacons are the only way to enter hyperspace. Beacons are large satelite-like structures that a space craft flies up to a beacon and makes contact with it. These structures are usually found next to planetary systems

## Hyperspace sign (Upcoming HyperspaceExpansion v1.3)

## /jump command (Upcoming HyperspaceExpansion v1.3)

# Requirements

## Hypermatter
In order to jump through hyperspace, you need hypermatter (default: emerald) in your hyperdrives

## Hyperdrives (Upcoming HyperspaceExpansion v1.3)
Hyperdrives are structures that are added to space crafts in order to be able to travel through hyperspace.

### Creating and saving a hyperdrive structre (admins only)
Hyperdrives must consist of a minimum of 1 inventory block (such as a hopper, chest, dropper, etc) and one sign. After making a struture for a hyperdrive, select the structure using the [[Selection API|selection wand]] (default: stone hoe). Then save the structure using /hyperdrive save 

### Hyperdrive examples:
![](https://i.imgur.com/JAulNui.png)
# Arenas

Overview of every arena, its rules, and the shared arena mechanics.

| Arena | Music | Zombie Spawn | Seed Packets |
| --- | --- | --- | --- |
| [Day](#day-arena) | Grasswalk | Rise From Ground | 6 |
| [Cloudy Day](#cloudy-day-arena) | Grasswalk | Rise From Ground | 6 |
| [Night](#night-arena) | Moongrains | Rise From Ground | 6 |
| [Pool](#pool-arena) | Watery Graves | Rise From Ground | 7 |
| [Pool Night](#pool-night-arena) | Rigor Mormist | Rise From Ground | 7 |
| [Roof](#roof-arena) | Graze the Roof | Bungee Drop | 7 |
| [Roof Night](#roof-night-arena) | Moongrains | Bungee Drop | 7 |
| [China](#china-arena) | Graze the Roof | Bungee Drop | 7 |

## Day Arena

![Day](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Day.png)

The classic daytime arena. A balanced starting arena with no special modifiers.

**Initial setup**

- Target zombies at column 8 (rows 0-4)
- Gravestones at column 8 (rows 1, 3)
- Sunflowers at column 0 (rows 1, 3)

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Peashooter, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Football Zombie, Flag |

## Cloudy Day Arena

![Cloudy Day](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Cloudy-Day.png)

Weather alternates between sunny and rainy. Rain significantly affects gameplay.

**Initial setup**

- Target zombies at column 8 (rows 0-4)
- Gravestones at column 8 (rows 1, 3)
- Sunflowers at column 0 (rows 1, 3)

**Weather cycle**

| Phase | Duration | Effects |
| --- | --- | --- |
| Sunny | 60s | Nocturnal plants fall asleep. Normal costs and refresh times. All seed packets re-enabled. |
| Rainy | 30s | Nocturnal plants wake up. 50% cost reduction on all seed packets (rounded to nearest 5). Reduced refresh times. Certain seed packets disabled. |

Weather changes are announced with a 3-second warning. During rain, refresh time becomes `min(100, (refreshTime^0.7) * 1.5)`.

**Disabled during rain**

| Side | Seeds |
| --- | --- |
| Plants | Cherry Bomb, Ice-shroom, Doom-shroom, Tangle Kelp, Jalapeno, Tall-nut, Melon-pult |
| Zombies | Bungee Zombie, Dancer Zombie, Dolphin Rider Zombie, Pogo Zombie, Flag Zombie |

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Peashooter, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Football Zombie, Flag |

## Night Arena

![Night](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Night.png)

Nocturnal plants are active by default but cost extra to balance.

**Initial setup**

- Target zombies at column 8 (rows 0-4)
- Gravestones at column 8 (rows 1, 3) and column 5 (rows 0-4)
- Sunflowers at column 0 (rows 1, 3)
- Gravestones permanently enabled

**Special mechanics**

- Nocturnal plants are active by default (no Coffee Bean required)
- Nocturnal plants cost +25 sun

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Peashooter, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Football Zombie, Flag |

## Pool Arena

![Pool](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Pool.png)

Water lanes require Lily Pads. Certain zombies cannot enter water.

**Initial setup**

- Target zombies at column 8 (rows 0-5)
- Gravestones at column 8 (rows 1, 4)
- Lily Pads at column 0 (rows 2, 3)
- Sunflowers at column 0 (rows 1, 4)

**Special mechanics**

- Rows 2-3 are water (rows 0-1 and 4-5 are land)
- A Lily Pad is required for plants in water lanes
- Push Back events every 2 minutes

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Lily Pad, Peashooter, Squash, Wall-nut, Jalapeno, Tangle Kelp |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Pole Vaulter, Dolphin Rider, Flag |

**Zombies that cannot be placed in water lanes**

Zomboni, Catapult Zombie, Digger Zombie, Pogo Zombie, Pole Vaulter, Balloon Zombie, Ladder Zombie, Imp

## Pool Night Arena

![Pool Night](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Pool-Night.png)

Nighttime pool with fog that pushes in from the right.

**Initial setup**

- Same as the [Pool Arena](#pool-arena)
- Fog starts at column 4

**Special mechanics**

- Fog pushes left 1 column every 90 seconds and stops at column 1
- Zombie players see the fog at 80% transparency
- Nocturnal plants are active by default
- Nocturnal plants cost +25 sun
- Push Back events every 2 minutes

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Lily Pad, Peashooter, Squash, Wall-nut, Jalapeno, Tangle Kelp |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Pole Vaulter, Dolphin Rider, Flag |

## Roof Arena

![Roof](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Roof.png)

Flower Pots are required for all plants. Certain seed types are not recommended.

**Initial setup**

- Target zombies at column 8 (rows 0-4)
- Gravestones at column 8 (rows 1, 3)
- Flower Pots pre-placed in columns 0-2 (all rows)
- Sunflowers at column 0 (rows 1, 3)

**Special mechanics**

- A Flower Pot is required for all plants
- Push Back events every 90 seconds
- Zombies drop from the sky

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Flower Pot, Cabbage-pult, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Traffic Cone, Football Zombie, Catapult Zombie, Gargantuar, Flag |

**Seed restrictions**

| Category | Seeds |
| --- | --- |
| Disallowed zombies | Digger Zombie |
| Disallowed plants | Spikeweed |
| Not recommended | Peashooter, Repeater, Snow Pea, Threepeater, Split Pea, Starfruit, Puff-shroom, Scaredy-shroom |

## Roof Night Arena

![Roof Night](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/Roof-Night.png)

Nighttime roof with boss area visuals. Combines roof and night mechanics.

**Special mechanics**

- A Flower Pot is required for all plants
- Nocturnal plants are active by default
- Nocturnal plants cost +25 sun
- Push Back events every 90 seconds
- Zombies drop from the sky

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Flower Pot, Cabbage-pult, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Traffic Cone, Football Zombie, Catapult Zombie, Gargantuar, Flag |

**Seed restrictions**

| Category | Seeds |
| --- | --- |
| Disallowed zombies | Digger Zombie |
| Disallowed plants | Spikeweed |
| Not recommended | Peashooter, Repeater, Snow Pea, Threepeater, Split Pea, Starfruit, Puff-shroom, Scaredy-shroom |

## China Arena

![China](https://raw.githubusercontent.com/D1GQ/ReplantedOnline/main/assets/wiki/arenas/China.png)

Unique China-themed arena with a distinct visual style.

**Initial setup**

- Target zombies at column 8 (rows 0-4)
- Gravestones at column 8 (rows 1, 3)
- Flower Pots pre-placed in columns 0-2 (all rows)
- Sunflowers at column 0 (rows 1, 3)

**Special mechanics**

- A Flower Pot is required for all plants
- Push Back events every 2 minutes
- Zombies drop from the sky

**Quick Play seeds**

| Side | Seeds |
| --- | --- |
| Plants | Sunflower, Flower Pot, Peashooter, Potato Mine, Wall-nut, Jalapeno, Squash |
| Zombies | Gravestone, Normal, Trash Can, Traffic Cone, Football Zombie, Bungee Zombie, Flag |

**Seed restrictions**

| Category | Seeds |
| --- | --- |
| Disallowed plants | Spikeweed |

## Arena Mechanics

### Zombie Spawn Types

| Spawn Type | Description | Arenas |
| --- | --- | --- |
| Rise From Ground | Zombies emerge from the ground | Day, Cloudy Day, Night, Pool, Pool Night |
| Bungee Drop | Zombies drop from the sky | Roof, Roof Night, China |

### Weather Effects

Cloudy Day only.

| Condition | Duration | Effects |
| --- | --- | --- |
| Sunny | 60s | Normal gameplay |
| Rainy | 30s | 50% cost reduction, reduced refresh times, nocturnal plants wake up, some seed types disabled |

### Fog Mechanics

Pool Night only.

- Starts at column 4
- Pushes left 1 column every 90 seconds
- Stops at column 1
- Zombie players see the fog at 80% transparency

### Push Back Events

Push Back events push eligible zombies backward across the board. Empty spaces may be filled with Flower Pots (Roof arenas) or Lily Pads (Pool arenas). A "Push Back!" message appears on screen when one is triggered.

| Arena | Initial Delay | Interval |
| --- | --- | --- |
| Day | - | - |
| Cloudy Day | - | - |
| Night | - | - |
| Pool | 1m 30s | 2m |
| Pool Night | 1m 30s | 2m |
| Roof | 1m 30s | 1m 30s |
| Roof Night | 1m 30s | 1m 30s |
| China | 1m 30s | 2m |

**Zombies immune to Push Back**

Gravestone, Target, Bungee, Gargantuar, Red-Eye Gargantuar, Zomboni, Bobsled, Catapult, Digger

**Zombies immune during certain phases**

- Rising from Grave
- Balloon Popping / Balloon Flying
- Pole Vaulter in Vault
- Dolphin into Pool / Dolphin Riding / Dolphin in Jump
- Snorkel Walking in Pool
# Gamemodes

| Mode | Seed selection | Loadout |
| --- | --- | --- |
| [Quickplay](#quickplay) | None | Preset, based on the arena |
| [Custom](#custom) | Both players, zombie player first | Chosen by each player |
| [Random](#random) | None | Randomly generated for both players |

## Quickplay

Quickplay is the fastest way to jump into a match. Players are given a preset selection of plants and zombies based on the current arena.

- Skips the seed selection phase entirely
- Players are placed into gameplay immediately
- Seed packets are assigned automatically from the arena's Quick Play seed types

## Custom

Custom mode gives players full control over their seed packets. Both players build their own loadouts before the match begins.

- Players enter a seed selection phase before gameplay
- The zombie player selects their seed packets first
- The plant player selects their seed packets second

> [!NOTE]
> The zombie player always picks first, which gives them a strategic advantage in counter-picking.

## Random

Random mode generates a completely random loadout for both players. Each match is unique, and players must adapt to whatever seed packets they receive.

- Both players receive randomly selected seed packets
- The opponent's seed packets are hidden until the match starts and the seed is used

### Seed selection

**Zombie seeds** are randomly selected from all available zombie types and must meet the arena's requirements and recommendations.

**Plant seeds** are generated based on the selected zombie seeds. A dependency system ensures the plant player always has counter-play options.

### Dependency system

If the zombie or plant loadout contains any of the following, the plant player may receive the listed seeds.

| If the loadout has | Plant may receive |
| --- | --- |
| Any nocturnal plant | Coffee Bean |
| Zomboni | Spikeweed, Squash, or Jalapeno |
| Gargantuar | Cherry Bomb, Jalapeno, Squash, or Tangle Kelp |
| Pail, Screen Door, or Football Zombie | Wall-nut |
| Bungee Zombie | Umbrella Leaf |
| Catapult Zombie | Spikeweed, Squash, or Umbrella Leaf |
| Balloon Zombie | Cactus or Blover |
| Digger Zombie | Split Pea or Starfruit |
| Snorkel or Dolphin Rider | Tangle Kelp |

### Hidden seed packets

The opponent's seed packets appear as hidden (question marks) and are revealed the first time they are used.
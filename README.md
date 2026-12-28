# Protect BESUT · Game design notes

**Game Director & Creative Lead · Android · Godot 4.7.2 · GDScript**

Our three-person team built Protect BESUT for **Category B of the 5th UMPSA × HUAWEI GameCenter Mobile App Competition 2026**. I developed the story and designed the mechanics, levels and progression. This repository documents my design work. Our team maintains the code in [Thunderoar/godottgame](https://github.com/Thunderoar/godottgame).

[Player guide](https://yizzan1.github.io/protect-besut/) · [Team source code](https://github.com/Thunderoar/godottgame) · [My portfolio](https://github.com/qxyyim100-hash)

![A coastal village inspired by Besut, with shops, residents and Android touch controls](images/village.png)

## A reason to return to the village

When a kraken destroys their boat, Adam is separated from his friends Arjun and Mei Ling. His search takes him away from a village inspired by Besut, Malaysia. I wanted the player to have a reason to care about what happens back home while Adam is away.

At night, fire monsters attack mature trees. Water keepers fight fires and planters replace fallen trees. **If the last mature tree falls just after a planter plants a sapling, should the player lose?**

## Giving a sapling time to grow

We let a living sapling keep the village alive immediately. It takes **30 seconds** to mature before an enemy can attack it. That gives the player time to respond and makes replanting worthwhile even at the last moment.

![A water keeper between the village trees and fire monsters at night](images/forest.png)

| Last remaining tree | Village survives | Enemy can target it |
| --- | --- | --- |
| Newly planted sapling | Yes | No |
| Mature tree with health remaining | Yes | Yes |
| Fallen tree with no replacement | No | No |

The team’s [tree logic](https://github.com/Thunderoar/godottgame/blob/main/scripts/world/forest_tree.gd) handles survival and targeting separately. The [village logic](https://github.com/Thunderoar/godottgame/blob/main/scripts/world/lobby.gd) counts living trees. The [saved game state](https://github.com/Thunderoar/godottgame/blob/main/scripts/autoload/game_state.gd) tracks each tree’s remaining growth time.

## A test for the save system

1. Leave a single living sapling in the forest.
2. Save midway through its growth period and reload the game.
3. Check that the village survives and the sapling remains protected for the time it had left.
4. Once the tree matures, check that enemies can target it.

Restarting the full timer on every reload would let players extend the protection indefinitely. Skipping the timer would leave the last tree vulnerable too early.

## Team credits

| Contributor | Responsibility |
| --- | --- |
| Muhammad Qayyim | Game direction, concept, story, mechanics, levels and progression |
| Muhammad Farhan | Technical development, graphics, audio, Android builds and testing |
| Ayiz | Team leadership, project coordination, documentation and editing |

Both screenshots are from our team’s game.

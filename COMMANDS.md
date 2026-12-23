# Cyclops Restored · F10 commands and combat values

[Back to the main page](./README.md) · [中文](./COMMANDS.zh-CN.md) · [Cyclops damage](#cyclops-damage) · [Shield costs](#shield-costs) · [Player damage](#player-damage)

For the [refreshed beta.7 release](https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/releases/tag/v0.9.0-beta.7) (internal build `beta.132`, game CL 142521). Load a save, press **F10**, enter one command and press Enter. Paste with **Ctrl+V** or **Shift+Insert**. If F10 does nothing, check that UE4SS has `ConsoleEnablerMod` enabled.

## Quick reference

| Action | Command | Co-op access |
| --- | --- | --- |
| Claim a Cyclops Test Rifle | `cyclops_testgun` | Each player claims their own |
| List Leviathan spawn commands | `cyclops_leviathan list` | Everyone can list. Spawning requires Creative. |
| Toggle day and night | `cyclops_time` | Host changes the time. Everyone can check it. |
| Check challenge combat | `cyclops_multitool status` | Everyone can check and change it |
| Check small fish HP | `cyclops_fish status` | Everyone can check and change it |
| Check stasis resistance | `cyclops_stasis_nerf status` | Host changes it. Everyone can check it. |

Use the same build on the host and all guests. Guest requests run on the host. Wait for the result after the request is sent. **Challenge combat, small fish HP and stasis resistance** are independent settings shared by the room. All three start off when the world loads. Entering `cyclops_multitool`, `cyclops_fish` or `cyclops_stasis_nerf` alone is equivalent to using `status`.

> `cyclops_time` on its own changes the time. `cyclops_leviathan` on its own attempts to spawn a classic Collector. To check without making changes, use `cyclops_time status` or `cyclops_leviathan list`.

## Combat settings

| Command | Effect |
| --- | --- |
| `cyclops_multitool on` | Enable challenge combat. Changes Leviathan HP, male Shiver attacks, Leviathan damage to the Cyclops and Survival Multi-Tool cutting damage. |
| `cyclops_multitool off` | Restore stock creature HP, attacks and melee rules. The small fish HP setting remains independent. |
| `cyclops_multitool status` | Check challenge combat. |
| `cyclops_fish on` | Set base max HP to 20 for each of the three Halfmoon variants and 30 for Geordie. |
| `cyclops_fish off` | Remove the small fish HP adjustment without changing challenge combat. |
| `cyclops_fish status` | Check the small fish HP setting. |
| `cyclops_stasis_nerf on` | Enable tiered hold times and post-thaw immunity. The standard rifle and blue test mode share resistance per creature. |
| `cyclops_stasis_nerf off` | Use the remaining field duration. A creature can be frozen again immediately after release. |
| `cyclops_stasis_nerf status` | Check stasis resistance. |

Living creatures keep their remaining health percentage when a recognized HP limit changes. Custom limits from other mods may stay in place. With small fish HP or challenge combat enabled, actual HP loss restarts a recovery timer. A tracked creature that survives 20 minutes of game time without taking more damage heals to its current maximum.

## Test rifle

Use **`cyclops_testgun`** in Survival or Creative. You must be alive, out of the controls and have room in a loaded backpack. A second rifle will not be added if you already have one in your backpack. The standard Stasis Rifle remains craftable.

**Left-click** to cycle blue, red, yellow and green. **Right-click** to use the selected mode. In yellow and green, scroll up for a farther destination or down for a nearer one. A broken red ring means the destination is blocked.

| Mode | Controls and effect |
| --- | --- |
| Blue · Stasis | Hold the right button to charge, then release. Freezes the target without dealing damage. |
| Red · Damage | Hold to charge. Fires on release or at full charge. Hit the same corpse 3 more times to remove it. The killing shot does not count. |
| Yellow · Summon | Middle-click to open the creature list, scroll to turn pages and left-click to choose. Close the list and right-click in open water. This list covers more species than the six console spawns below. |
| Green · Teleport | Defaults to yourself. Middle-click to switch between yourself and a creature. For a creature, right-click a living target, then right-click the destination. Changing modes cancels selection. |

### Stasis timing

With resistance off, a field lasts **6 to 30 seconds** depending on charge, or 18 seconds at half charge. A target entering later gets only the remaining time. With resistance on, each target has a hold cap and post-thaw immunity. Both scale linearly with charge.

| Target | Minimum charge | Half charge | Full charge |
| --- | --- | --- | --- |
| Small | 6 / 1 | 18 / 3 | 30 / 5 |
| Large | 6 / 2 | 13 / 5 | 20 / 8 |
| Leviathan | 6 / 5 | 9 / 10 | 12 / 15 |

Each cell gives **hold seconds / immunity seconds**. The field can expire before the hold cap. With resistance enabled, overlapping fields cannot extend the hold, and a field active during immunity cannot recapture that creature once immunity expires.

## Leviathan spawning

`cyclops_leviathan list` works in Survival and Creative. Both hosts and guests can use the following spawns in **Creative only**. The game looks for open water about 60 m ahead, trying alternate angles and deeper positions if needed.

| Command | Creature |
| --- | --- |
| `cyclops_leviathan` or `cyclops_leviathan collector` | Classic Collector Leviathan |
| `cyclops_leviathan sparse` | Plains Collector Leviathan |
| `cyclops_leviathan deepwing` | Deepwing Brooder |
| `cyclops_leviathan elusive` | Elusive Leviathan |
| `cyclops_leviathan voidchild` | Male Shiver |
| `cyclops_leviathan voidmother` | Shiver mother |

Creatures spawned by command or yellow test mode do not respawn after death. A native Leviathan spawn requires 3 in-game days to pass and all players to leave the 400 m area. Clearing the corpse does not shorten the wait.

## Day and night

| Command | Effect | Alternate arguments |
| --- | --- | --- |
| `cyclops_time` or `cyclops_time toggle` | Change daylight to midnight or night to noon | `切换` |
| `cyclops_time day` | Set noon (12:00) | `白天` |
| `cyclops_time night` | Set midnight (00:00) | `黑夜`, `夜晚` |
| `cyclops_time freeze` | Freeze the day/night clock at the current time | `lock`, `固定` |
| `cyclops_time unfreeze` | Resume the day/night cycle | `unlock`, `resume`, `解除` |
| `cyclops_time status` | Show the time and whether the clock is frozen | — |

To keep daylight, run `cyclops_time day` followed by `cyclops_time freeze`. Changing the time while frozen keeps the clock frozen. Gameplay and creatures continue moving.

## Cyclops damage

A standard Cyclops has **3,000 HP**. These calculations start at full health with no shield or repairs. Each hit deals the full damage of the same attack. Off and on refer to `cyclops_multitool`. A survived hit leaves the hull above zero HP. **Bold numbers** mark the fatal hit.

| Leviathan | Damage off | Hits survived / fatal hit | Damage on | Hits survived / fatal hit |
| --- | ---: | ---: | ---: | ---: |
| Male Shiver | 1,000 | 2 / **3** | 240 | 12 / **13** |
| Shiver mother | 250 | 11 / **12** | 500 | 5 / **6** |
| Collector, default | 90 | 33 / **34** | 180 | 16 / **17** |
| Collector, classic | 90 | 33 / **34** | 180 | 16 / **17** |
| Collector, plains | 90 | 33 / **34** | 180 | 16 / **17** |
| Collector, nest (area) | 25 | 119 / **120** | 50 | 59 / **60** |
| Elusive Leviathan | — | — | — | — |
| Deepwing Brooder | — | — | — | — |

**Fatal hit** = current hull HP divided by damage per hit, rounded up. Subtract 1 for the number of hits survived. With challenge combat on, the mother deals 500 damage per hit. Five hits leave the hull at 500 HP and the sixth destroys it.

- **Male Shiver is the exception.** A full hit deals 1,000 with challenge combat off. Enabling it caps the base hit at 120 before the hull multiplier doubles it to 240. Other Leviathans generally deal twice their normal damage to the hull.
- The default, classic and plains Collector rows use a normal strike. The nest row uses one area hit. Grabs, crushing, distance falloff and ship collisions can change the result. Attacks specific to a player or Tadpole have separate values.
- A dash indicates no fixed normal attack value was found. The hit count is unknown. A collision can still cause damage.

## Shield costs

In both settings, **1 energy absorbs 4 damage**. Activation prepays 25 energy, with another 25 every 5 seconds. The table shows the extra energy needed to fully block one hit.

| Source | Challenge off | Challenge on |
| --- | ---: | ---: |
| Male Shiver | 250 | 60 |
| Shiver mother | 62.5 | 125 |
| Collector strike | 22.5 | 45 |
| Collector, nest (area) | 6.25 | 12.5 |

A 500-damage hit needs 125 energy to block in full. With 80 energy left after upkeep, the shield absorbs 320 damage and shuts down. The hull takes the remaining **180 damage**.

## Player damage

With `cyclops_multitool on`, a confirmed Survival Multi-Tool cut deals **25 damage** to a Leviathan, or **50** if the target is in stasis. Against other creatures the base amounts are 20 and 40, with species modifiers.

| Leviathan | Stock HP | Challenge HP | Cuts to kill, normal / frozen | Red damage, half / full |
| --- | ---: | ---: | ---: | ---: |
| Male Shiver | 1,000 | 3,000 | 120 / 60 | 900 / 1,500 |
| Elusive Leviathan | 1,000 | 4,000 | 160 / 80 | 1,200 / 2,000 |
| Collector (all four) | 1,000 | 5,000 | 200 / 100 | 1,500 / 2,500 |
| Deepwing Brooder | 100 or 1,000 | 6,000 | 240 / 120 | 1,800 / 3,000 |
| Shiver mother | 1,000 | 8,000 | 320 / 160 | 2,400 / 4,000 |

Stock HP lists the native presets recognized by the mod. The last two columns use challenge HP, full starting health and no additional resistance or healing. Frozen counts assume each cut lands during stasis. All four Collector variants share one HP tier.

**Red test shots** use actual maximum HP in both settings. The damage fraction is 10% + 40% × charge fraction. A tap deals about 10%, 1.5 seconds gives 30% and a full 3-second charge gives 50%. Stasis adds no bonus. Two full hits kill a target if nothing blocks or heals the damage. An unshielded standard Cyclops takes approximately 300, 900 or 1,500 damage respectively.

---

Values come from this build's scripts, game attack presets and offline replays. Hit detection, shields, other mods and network conditions can affect play. [Download beta.7](https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/releases/tag/v0.9.0-beta.7) · [Report an issue](https://github.com/raevenkelby6674-byte/SN2-CyclopsRestored/issues)

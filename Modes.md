`mode` selects which sources can change the inventory size. `baseRows` is the starting point in every mode.

| Mode | `baseRows` | Datapack rules | Expansion item, commands, API |
| --- | :---: | :---: | :---: |
| `fixed` | yes | no | no |
| `dynamic` | yes | yes | no |
| `growth` | yes | no | yes |
| `combined` | yes | yes | yes |

## Fixed

Every player gets exactly `baseRows`. Rules, the expansion item and the commands are ignored. Use it when the modpack should impose one size for everyone.

## Dynamic

Rows unlock from datapack rules: advancements, XP levels, scoreboard scores, playtime, visited dimensions, obtained items or custom flags. The expansion item is disabled.

## Growth

Rows only grow through the expansion item, `/invsize` commands or the API. Useful when an economy mod or a quest system should control progression.

## Combined

All sources are active. `baseRows` is the floor, datapack rules and the growth item add rows, and everything is capped at `maxRows`.

> **Rules are additive**
>
> A player keeps the rows granted by every matching rule. Plan the total against `maxRows` and use the warning thresholds to catch oversized packs.

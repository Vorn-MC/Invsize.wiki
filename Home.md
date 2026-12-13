**Invsize** makes the player inventory bigger — or smaller — without replacing the vanilla inventory screen. The inventory is always allocated at `maxRows`; rows the player has not unlocked are locked, so growing or shrinking never rebuilds the menu.

> **Client and server must match**
>
> Set the same `maxRows` on both sides. The server rejects clients with a different value.

## Three ways to grow

- **Fixed size** — the modpack sets one size for everyone.
- **Dynamic size** — rows unlock from advancements, XP levels, scoreboard scores, playtime, visited dimensions or obtained items.
- **Growth item** — players consume an expansion item found in loot, bought from a wandering trader, or granted by a command or API.

## At a glance

| Property | Value |
| --- | --- |
| Minecraft | 1.20.1 |
| Loaders | Fabric, Forge 47.x |
| Java | 17 |
| Config file | `config/inventorysize.json` |
| Sync | Client and server both required |

## Next steps

- [Install Invsize](/invsize/installation/)
- [Configure the inventory](/invsize/configuration/)
- [Check supported versions](/invsize/supported-versions/)

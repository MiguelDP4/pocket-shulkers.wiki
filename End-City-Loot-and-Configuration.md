# End City Loot & Configuration

Pocket Shulkers is configurable both **in-game via Mod Menu** (with native Minecraft 26.4 widgets and zero extra dependencies) and via its JSON file on singleplayer or dedicated servers:

```text
config/pocket-shulkers.json
```

---

## End City Chest Drop Rates

By default, every **End City Treasure** chest (`minecraft:chests/end_city_treasure`) has a **`22%` chance** to contain one Pocket Shulkers Smithing Template, selected randomly using the configured weights (default `1 : 1 : 1`, meaning an equal `~7.3%` per template per chest):

- **Vacuum Smithing Template** — default weight `1` (`33.3%` of template rolls)
- **Filtered Vacuum Smithing Template** — default weight `1` (`33.3%` of template rolls)
- **Dispenser Smithing Template** — default weight `1` (`33.3%` of template rolls)

Because templates are duplicatable at a Crafting Table (`1 Template + 1 Base Material + 7 Diamonds`), finding a single copy of each template in End Cities is enough to outfit all of your Shulker Boxes.

---

## Configuration Options (`config/pocket-shulkers.json`)

```json
{
  "allowRightClickOpen": true,
  "enableVacuumUpgrade": true,
  "enableFilteredVacuumUpgrade": true,
  "enableDispenserUpgrade": true,
  "endCityTemplateChance": 0.22,
  "vacuumWeight": 1,
  "filteredVacuumWeight": 1,
  "dispenserWeight": 1
}
```

| Option | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `allowRightClickOpen` | `boolean` | `true` | Allows opening Shulker Boxes by right-clicking them in your inventory or in mid-air from your hotbar/offhand. |
| `enableVacuumUpgrade` | `boolean` | `true` | Enables Vacuum Shulker Box item absorption behavior. |
| `enableFilteredVacuumUpgrade` | `boolean` | `true` | Enables Filtered Vacuum Shulker Box auto-filtering behavior. |
| `enableDispenserUpgrade` | `boolean` | `true` | Enables Dispenser Shulker Box hand auto-refill while building. |
| `endCityTemplateChance` | `float` (`0.0` – `1.0`) | `0.22` | Probability (`0%` to `100%`) that an End City Treasure chest rolls a Pocket Shulkers Smithing Template. Set to `0.0` to disable End City loot injection. |
| `vacuumWeight` | `int` (`>= 0`) | `1` | Relative loot weight for the **Vacuum** template. Set to `0` to exclude it from End City chests. |
| `filteredVacuumWeight` | `int` (`>= 0`) | `1` | Relative loot weight for the **Filtered Vacuum** template. Set to `0` to exclude it from End City chests. |
| `dispenserWeight` | `int` (`>= 0`) | `1` | Relative loot weight for the **Dispenser** template. Set to `0` to exclude it from End City chests. |

---

## Dedicated Servers & Applying Changes Live

- On a **dedicated server**, edit `config/pocket-shulkers.json` on the server and run **`/reload`** (or restart the server).
- Feature toggles (`allowRightClickOpen`, `enableVacuumUpgrade`, etc.) apply immediately.
- Loot table changes (`endCityTemplateChance` and weights) apply to all newly generated End City chests as soon as `/reload` finishes (or after restarting the world/server).
- All players on a multiplayer server must have **Pocket Shulkers** installed on their client as well.

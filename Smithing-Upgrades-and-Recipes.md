# Smithing Upgrades & Recipes

Pocket Shulkers adds **3 Smithing Templates** found exclusively in **End City Treasure** chests. Each template works on **all 17 Shulker Box colors** (undyed + 16 dyes), preserves all items currently inside the Shulker Box, and can be duplicated at a Crafting Table just like vanilla Armor Trims.

---

## Quick Comparison

| Upgrade | Trim Texture | Base Material | Core Behavior | Audio Cue |
| :--- | :--- | :--- | :--- | :--- |
| **Vacuum** | Obsidian | `Obsidian` | Absorbs picked-up items in **strict inventory slot order** | Pickup sound `+25%` higher pitch |
| **Filtered Vacuum** | Glowing Crying Obsidian | `Crying Obsidian` | Pulls picked-up items whose type is **already inside** the Shulker Box | Pickup sound `+25%` higher than Vacuum |
| **Dispenser** | Dispenser Stone | `Dispenser` | **Auto-refills** your hand when you place your last block | Standard block placement |

---

## 1. Vacuum Shulker Box

### Recipes
- **Duplicate Template (Crafting Table):**
  - Top row: `Diamond` | `Vacuum Smithing Template` | `Diamond`
  - Middle row: `Diamond` | `Obsidian` | `Diamond`
  - Bottom row: `Diamond` | `Diamond` | `Diamond`
  - **Output:** `2x Vacuum Smithing Template`
- **Upgrade Shulker Box (Smithing Table):**
  - `Vacuum Smithing Template` + `Any Shulker Box` + `Obsidian`

### How It Works
A **Vacuum Shulker Box** acts as a seamless extension of your inventory in **strict slot order**:
1. Picked-up items first merge into existing partial stacks in your inventory as normal.
2. When an item needs a new empty slot, Pocket Shulkers checks slots in order (`hotbar 0 → 8`, then `inventory 9 → 35`).
3. If an empty inventory slot comes **before** the Vacuum Shulker Box, the item goes into that empty slot.
4. Once all slots before the Vacuum Shulker Box are occupied and the Vacuum Shulker Box's slot is reached, picked-up items automatically flow into the first available slot **inside** the Shulker Box until it is full.
5. **Pro Tip:** Place a Vacuum Shulker Box in slot 1 (or right after your tools) to automatically funnel loot into it without cluttering the rest of your inventory!

---

## 2. Filtered Vacuum Shulker Box

### Recipes
- **Duplicate Template (Crafting Table):**
  - Top row: `Diamond` | `Filtered Vacuum Smithing Template` | `Diamond`
  - Middle row: `Diamond` | `Crying Obsidian` | `Diamond`
  - Bottom row: `Diamond` | `Diamond` | `Diamond`
  - **Output:** `2x Filtered Vacuum Smithing Template`
- **Upgrade Shulker Box (Smithing Table):**
  - `Filtered Vacuum Smithing Template` + `Any Shulker Box` + `Crying Obsidian`

### How It Works
A **Filtered Vacuum Shulker Box** acts as an automatic magnet for specific item types:
1. Open the Shulker Box and place at least one of each item type you want it to collect (e.g., Cobblestone, Deepslate, Redstone, Ores).
2. Whenever you pick up an item whose type **matches an item already stored inside** the Filtered Vacuum Shulker Box, it goes **straight into the Shulker Box** until full — even if you have empty slots earlier in your inventory.
3. Items that do **not** match anything inside the Filtered Vacuum Shulker Box ignore it and go to your normal inventory (or a regular Vacuum Shulker Box).
4. **Visual Distinction:** Its Crying Obsidian edge trim is rendered with a bright, luminous purple glow so you can tell Vacuum and Filtered Vacuum Shulker Boxes apart at a glance in your inventory.

---

## 3. Dispenser Shulker Box

### Recipes
- **Duplicate Template (Crafting Table):**
  - Top row: `Diamond` | `Dispenser Smithing Template` | `Diamond`
  - Middle row: `Diamond` | `Dispenser` | `Diamond`
  - Bottom row: `Diamond` | `Diamond` | `Diamond`
  - **Output:** `2x Dispenser Smithing Template`
- **Upgrade Shulker Box (Smithing Table):**
  - `Dispenser Smithing Template` + `Any Shulker Box` + `Dispenser`

### How It Works
Built for large building projects:
1. Fill a **Dispenser Shulker Box** with stacks of your building blocks and keep it anywhere in your inventory.
2. Place blocks from your hand as normal.
3. The moment you place the **last block** in your hand, Pocket Shulkers searches your Dispenser Shulker Box(es) for that exact block and **instantly refills your hand** with up to one full stack (or whatever quantity remains) — with full client inventory synchronization so there are no ghost blocks.
4. Works with both vanilla `64`-item stacks and custom stack sizes from **Stack Control**.

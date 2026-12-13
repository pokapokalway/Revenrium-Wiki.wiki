> 🌐 **Language:** [Русский](Installation-and-Dependencies-RU) | **English** · [← Home](Home)

# Installation, Dependencies & Controls

All **Revenrium** mods target **Minecraft `1.21.1`** on **NeoForge `21.1.256+`** (Java 21).

---

## Dependency Matrix

| Mod | Mod ID | Version | Required Dependencies | Optional Integrations |
| :--- | :--- | :---: | :--- | :--- |
| **Revenrium Core** | `revenrium_core` | `2.0.2` | Minecraft `1.21.1`, NeoForge `21.1.256+` | — |
| **Revenrium: The Regular Guys** | `revenrium_regulars` | `1.1.0` | `revenrium_core >= 2.0.2`, **Curios API** `>= 9.5.1+1.21.1`, **Pehkui** `>= 3.8.0` | **HBM's NTM** (`hbm`, tech recipes & HE power), **NuclearCraft** (`nuclearcraft`), **JEI**, **Jade** |
| **Revenrium: Scandinavia** | `revenrium_scandinavia` | `1.0.0` | `revenrium_core >= 2.0.2` *(requires `2.0.2+` for flight wind sound API)* | **JEI**, **Jade** |

---

## Third-Party Mods Needed

### Required
1. **NeoForge `21.1.256+`** for Minecraft `1.21.1`
2. **Curios API `9.5.1+1.21.1`** — powers slots for Arc Reactors (`body`), Web-Shooters (`hands`), and Panther Necklace.
3. **Pehkui `3.8.0+`** — required for Ant-Man, Wasp, Pym Discs, and Hulk scale changes.

### Recommended Optional Mods
- **HBM's Nuclear Tech Mod (NTM: Decentralized Edition)** — enables industrial recipes for Iron Man and Black Panther tech, plus direct HE power input (`5 HE = 1 FE`).
- **JEI** & **Jade** — adds machine recipe viewing and HUD tooltips.

---

## Default Keybinds

| Default Key | Mod | Action |
| :---: | :--- | :--- |
| **`G`** | `revenrium_core` | Open/close Superpowers & Skill Tree *(LMB an ability to bind a key, `Backspace` to clear)* |
| **`H`** | `revenrium_core` | Open HUD Appearance Settings (layout, scale, opacity, bar positions) |
| *Unbound* | `revenrium_core` | Lock Abilities (Silent) |
| **`K`** | `revenrium_regulars` | Web-Shooter Cartridges |
| **`V`** | `revenrium_regulars` | Spider-Man: toggle **Organic ↔ Gadgets** *(after Second Bite ritual)* |
| **`Left Alt` (hold 2s)** | `revenrium_regulars` | Web Wheel (Web-Shooters) |
| **`G` / `B`** | `revenrium_regulars` | Hawkeye: Arrow Wheel / Next Arrow |

---

## Command Reference Summary

- **Core (`revenrium_core`)**: `/revenrium addpower`, `/revenrium removepower`, `/revenrium ability unlock|lock`, `/cd reset`, `/revenrium time global|stop|resume|zone|entity|immune|info`
- **The Regular Guys (`revenrium_regulars`)**: `/revenrium spiderman unique|web|organic <grant|revoke|toggle|ritual>`, `/ironman hydrogen|reactor`, `/blackpanther kinetic`
- **Scandinavia (`revenrium_scandinavia`)**: `/mjolnir [axe]`, `/thorquest`, `/lokiquest`, `/nidavellir`

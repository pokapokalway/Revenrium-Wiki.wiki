> 🌐 **Language:** [Русский](Revenrium-Core-RU) | **English** · [← Home](Home)

# Revenrium Core (`revenrium_core` `2.0.2`)

The core engine for the entire **Revenrium** suite. Provides the data-driven superpower & skill tree system, customizable HUD, beam/lightning/flight/magic runtime, Time Control engine, Serum brewing system, Vibranium, Steel, the Super Soldier (Captain America), and Training Dummies.

---

## Core Systems

1. **Superpowers & Skill Trees (`G`)**: Per-ability keybinds (LMB to bind, `Backspace` to clear), XP-level and/or item upgrade costs (free in Creative), persistent unlock/bind progress when powers are temporarily revoked (e.g., Infinity Stones).
2. **Customizable HUD (`H`)**: Drag-and-drop resource bars (`hulk_rage`, `spider_hud`, `panther_kinetic`, `ironman_reactor`, `thor_charge`, `strange_cast`, etc.), per-element scale `0.1x–2.0x`, opacity `0–100%`, and silent ability lock.
3. **Time Control (`/revenrium time`)**: Scale tick rate (`0.0–10.0x`) globally per dimension, inside `TimeZone`s, or per entity. Damage dealt to frozen targets is buffered and released sequentially when time resumes.
4. **Serums & Potions**:
   - **Potion of Loss (`revenrium_core:loss`, 3:00)**: Brewed from *Awkward Potion* + *Enchanted Book (Curse of Vanishing)* (1 bottle at a time). **Cancels all healing.**
   - **Laser Resistance Potion (`revenrium_core:laser_resistance`, 3:00)**: *Fire Resistance Potion* + *Magma Cream*. Negates all Revenrium laser beam damage.
   - **Lightning Resistance Potion (`revenrium_core:lightning_resistance`, 3:00)**: *Laser Resistance Potion* + *Nether Star*. Negates all lightning & lightning-beam damage.

---

## Blocks & Items (`revenrium_core`)

### Ores, Metals & Machines

| Icon | Name / ID | Recipe / Acquisition | Function & Stats |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/vibranium_ore.png" width="28" height="28"> | **Vibranium Ore**<br>`revenrium_core:vibranium_ore` | Worldgen **Savanna biomes only** (`Y -32..32`, 1 vein/chunk, size 6). Diamond+ pickaxe. | Drops `raw_vibranium` (Fortune applies). |
| <img src="images/icons/revenrium_core/deepslate_vibranium_ore.png" width="28" height="28"> | **Deepslate Vibranium Ore**<br>`revenrium_core:deepslate_vibranium_ore` | Savanna deepslate (`Y -32..32`). Diamond+ pickaxe. | Drops `raw_vibranium` (Fortune applies). |
| <img src="images/icons/revenrium_core/raw_vibranium.png" width="28" height="28"> | **Raw Vibranium**<br>`revenrium_core:raw_vibranium` | Mined from Vibranium Ore. | Smelts into `vibranium_ingot`. |
| <img src="images/icons/revenrium_core/vibranium_ingot.png" width="28" height="28"> | **Vibranium Ingot**<br>`revenrium_core:vibranium_ingot` | Smelting (`200t`, `1.0 XP`) or Blasting (`100t`) of `raw_vibranium` / ore. | Core metal for Vibranium Shield, Captain America, Black Panther, Serum Synthesizer, etc. |
| <img src="images/icons/revenrium_core/steel_ingot.png" width="28" height="28"> | **Steel Ingot**<br>`revenrium_core:steel_ingot` | Shapeless: `1× Iron Ingot` + `1× Coal/Charcoal` → `1` (or uncraft `steel_block` → `9`). | Used for Steel Armor, machines, and Iron Man tech line. |
| <img src="images/icons/revenrium_core/steel_block.png" width="28" height="28"> | **Block of Steel**<br>`revenrium_core:steel_block` | `3×3` of `9× steel_ingot` → `1`. | Storage block & recipes. |
| <img src="images/icons/revenrium_core/serum_synthesizer.png" width="28" height="28"> | **Serum Synthesizer**<br>`revenrium_core:serum_synthesizer` | `SVS / VBV / SVS` (`S`=steel, `V`=vibranium, `B`=barrel). | Place **directly atop a lit Furnace/Blast Furnace/Smoker**. RMB to insert **2× Enchanted Golden Apple** + **1× Potion of Loss** → synthesizes over **30 s (600t)** → collect with empty Glass Bottle for `super_soldier_serum`. |

### Serums, Syringes & Fabrics

| Icon | Name / ID | Recipe / Acquisition | Function |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/needle.png" width="28" height="28"> | **Needle**<br>`revenrium_core:needle` | `N / N` (`2× Iron Nugget`) → `2`. | Syringe component. |
| <img src="images/icons/revenrium_core/syringe.png" width="28" height="28"> | **Syringe**<br>`revenrium_core:syringe` | Empty: `N / G / I` (`needle`, `Glass`, `Iron Ingot`).<br>Filled: shapeless empty `syringe` + `super_soldier_serum` (or Spider Venom from `Regulars`). | RMB injects serum, granting the power and returning an empty syringe. |
| <img src="images/icons/revenrium_core/super_soldier_serum.png" width="28" height="28"> | **Super Soldier Serum**<br>`revenrium_core:super_soldier_serum` | Synthesized in `serum_synthesizer` (`2× Enchanted Golden Apple` + `1× Potion of Loss`, 30 s). | Combine with empty `syringe` to gain **Super Soldier**. |
| <img src="images/icons/revenrium_core/red_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/blue_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/white_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/black_fabric.png" width="28" height="28"> | **Colored Fabrics (16 colors)**<br>`revenrium_core:<color>_fabric` | `SW / WS` (`2× String` + `2× Colored Wool`) → **8**; or dye `white_fabric` (`1→1` / `8→8`), bleach with white dye. | All 16 DyeColors. Crafting material for hero costumes across Revenrium mods. |

### Weapons & Armor

| Icon | Name / ID | Recipe | Stats & Special Mechanics |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/vibranium_shield.png" width="28" height="28"> | **Vibranium Shield**<br>`revenrium_core:vibranium_shield` | `IVI / VSV / IVI` (`I`=iron, `V`=vibranium, `S`=steel). | `1024` durability (repaired with Vibranium). Works as both a **Shield** and a **Diamond Sword** (`7` dmg, `1.6` atk speed, sweep attack). Blocking reflects projectiles (`-1.2x`), **reflects laser beams** along look direction, and triggers a `15`-block shockwave when struck by Mjolnir/Stormbreaker. |
| <img src="images/icons/revenrium_core/steel_helmet.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_boots.png" width="28" height="28"> | **Steel Armor**<br>`steel_{helmet,chestplate,leggings,boots}` | Standard vanilla armor shapes from `steel_ingot`. | Defense `3 / 7 / 5 / 3` (`18` total), toughness `1.0`, durability `264 / 384 / 360 / 312`. Base armor for Iron Man Mark 1 frames. |
| <img src="images/icons/revenrium_core/captain_america_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_core/captain_america_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_core/captain_america_boots.png" width="28" height="28"> | **Captain America's Costume (3 pcs, no helmet)**<br>`captain_america_{chestplate,leggings,boots}` | Chest: `BVB / RWR / BSB`<br>Legs: `BSB / B B / V V`<br>Boots: `RVR / S S`<br>(`B/R/W`=fabrics, `V`=vibranium, `S`=steel) | Defense `8 / 6 / 3`, toughness `3.0`, KB resist `0.05`, durability `592 / 555 / 481`, Vibranium repair, custom 3D armor model. |

### Training Dummies (Creative / `/give`)

| Icon | Items | Description |
| :---: | :--- | :--- |
| <img src="images/icons/revenrium_core/dummy_remover.png" width="28" height="28"> | **Dummy Remover** (`dummy_remover`) | RMB removes any Training Dummy instantly. |
| <img src="images/icons/revenrium_core/dummy_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_shield_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_attacker_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_blocker_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_laser_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_bow_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_chain_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_lightning_spawn_egg.png" width="28" height="28"> | **8 Training Dummy Spawn Eggs** (`dummy_*_spawn_egg`) | Plain, Shield, Attacker (`4` dmg), Blocker (reflects projectiles/lasers), Laser (`6` dmg, 32m), Archer (`3` dmg), Chain Lightning (`6` dmg, 5 jumps), Lightning (`6` dmg). `200 HP`, instant heal, floating damage readout, empty-hand RMB rotates 90°. |

---

## Powers & Heroes (`revenrium_core`)

### 1. Super Soldier (`revenrium_core:super_soldier`)
- **Acquisition:** Inject a `syringe` loaded with `super_soldier_serum`.
- **Innate Passives:** Resistance II, Strength I, Speed I, Jump Boost I, **complete fall damage immunity**.

| Branch | Ability (`ID`) | Type | Cost (XP Lvls) | CD | Exact Mechanics & Stats |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Defense | **Unbreakable Resolve** (`resistance_3`) | Passive | `15` | — | Upgrades Resistance to **III**. |
| Defense | **Dash** (`dash`) | Active | `17` | `15 s` | Forward dash (`2.4`), resets fall. **Superhero Landing:** landing while crouching (`Shift`) with `vibranium_shield` raised hops up to 40 blocks into the air and deals **6.0 dmg** + knockback in a `4`-block area. |
| Defense | **Rapid Hands** (`haste_1`) | Passive | `19` | — | Grants Haste **I**. |
| Defense | **Shield Ricochet** (`shield_barrage`) | Active | `21` | `15 s` | Requires `vibranium_shield`. Throws shield (`30m`), chains up to **5 targets** (**8.0 dmg** + KB each), also hits enemies on return. `Shift+RMB` recalls early. |
| Offense | **Shield Recall** (`shield_return`) | Active | `15` | `10 s` | Requires `vibranium_shield`. Single-target throw with **up to 5 wall bounces** (`30m`, **8.0 dmg**). |
| Offense | **Strength II** (`strength_3`) | Passive | `17` | — | Upgrades Strength to **II**. |
| Offense | **Recovery I / II** (`regeneration_1` / `_2`) | Passive | `19` / `21` | — | Grants Regeneration **I** → **II**. |
| Agility | **Fleet Footed** (`speed_2`) | Passive | `15` | — | Upgrades Speed to **II**. |
| Agility | **Boundless Leap** (`jump_boost_2`) | Passive | `17` | — | Upgrades Jump Boost to **II**. |
| Agility | **Greater Vitality I / II** (`extra_hearts_1` / `_2`) | Passive | `19` / `21` | — | `+6 HP` (+3 hearts) each (`+6` hearts total). |
| Capstone | **Worthy.** (`worthy`) | Passive | `35` *(req. all 3 branch ends)* | — | Grants permission to wield **Mjolnir** and unlocks 3 hammer abilities in [Scandinavia](Revenrium-Scandinavia-EN). |

### 2. Speed Force (`revenrium_core:speed_force`)
- **Acquisition:** Command-only (`/revenrium addpower revenrium_core:speed_force`).
- **`speed_force` (Toggle, 20 levels):** Scroll wheel adjusts active speed from Lvl 1 (`+50%`) to Lvl 20 (`+1000%` / `11×`). Step height scales up to `5.0`; Haste I/II/III at Lvl `2 / 5 / 10`; **Lvl 5+** grants liquid running (water & lava), fall immunity, and auto-extinguish.

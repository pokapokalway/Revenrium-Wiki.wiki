> 🌐 **Language:** [Русский](Revenrium-Scandinavia-RU) | **English** · [← Home](Home)

# Revenrium: Scandinavia (`revenrium_scandinavia` `1.0.0`)

Adds **Thor** (Mjolnir, Stormbreaker, Bifrost), **Loki** & the **God of Stories** chapter, the **Space Stone** & **Tesseract**, the **Nidavellir** dimension, **Eitri** the dwarf forge master, **Groot** (Baby → Teen → Adult), and the **Wreck of the Milano**.

---

## Blocks & Items (`revenrium_scandinavia`)

| Icon | Name / ID | Recipe / Acquisition | Stats & Function |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_scandinavia/uru_ore.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/deepslate_uru_ore.png" width="28" height="28"> | **Uru Ore / Deepslate Uru Ore**<br>`uru_ore`, `deepslate_uru_ore` | Does NOT naturally worldgen! **16 blocks** are seeded inside the single Overworld chunk where Mjolnir's meteor impacts (`Y -30..bedrock`). Diamond+ pickaxe. | Drops `raw_uru` (Fortune applies). |
| <img src="images/icons/revenrium_scandinavia/raw_uru.png" width="28" height="28"> | **Raw Uru**<br>`raw_uru` | Mined beneath Mjolnir's crater. | Smelts into `uru_ingot`. |
| <img src="images/icons/revenrium_scandinavia/uru_ingot.png" width="28" height="28"> | **Uru Ingot**<br>`uru_ingot` | Smelting (`200t`, `2.0 XP`) or Blasting (`100t`) of `raw_uru`/ore. | Fire-resistant. Used for Guardians' Navigator (`2`), Stormbreaker (`9`), and Infinity Gauntlet (`16`). |
| <img src="images/icons/revenrium_scandinavia/mjolnir.png" width="28" height="28"> | **Mjolnir**<br>`mjolnir` | Falls as a meteor **once per world** after Thor's quest (or `/mjolnir`). | **`9.0` dmg**, `1.0` atk spd, indestructible, fire-resistant. Wieldable only by Thor (pre-Stormbreaker) or a `Worthy` Super Soldier. |
| <img src="images/icons/revenrium_scandinavia/storm_axe.png" width="28" height="28"> | **Stormbreaker**<br>`storm_axe` | Forged by **Eitri in Nidavellir** (1/world): Thor + lit Star + **`9× uru_ingot`** + your **Groot** within `16m`. | **`11.4` dmg**, `1.0` atk spd, scales all hammer powers **`1.3×`**. Requires `storm_axe` skill; permanently makes Mjolnir renounce Thor. Decapitates Farmer Thanos. |
| <img src="images/icons/revenrium_scandinavia/uru_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/uru_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/uru_boots.png" width="28" height="28"> | **Armor of Thor (3 pcs, no helmet)**<br>`uru_{chestplate,leggings,boots}` | Survival recipes disabled (`neoforge:false`) — Creative / `/give` only. | Defense `9 / 7 / 4`, toughness `4.0`, KB res `0.1`, durability `672 / 630 / 546`, fire-resistant, 3D armor + red cape. |
| <img src="images/icons/revenrium_scandinavia/loki_helmet.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/loki_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/loki_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_scandinavia/loki_boots.png" width="28" height="28"> | **Loki's Costume (4 pcs)**<br>`loki_{helmet,chestplate,leggings,boots}` | Gifted upon finishing Loki's quest **AND** craftable:<br>Helmet: `GEG / G G`<br>Chest: `L L / GEG / LGL`<br>Legs: `LGL / L L / L L`<br>Boots: `G G / L L`<br>(`G`=Gold, `E`=Emerald, `L`=Leather) | Defense `3 / 7 / 6 / 3` (`19`), toughness `2.0`. **4-piece set bonus on Loki:** unlocks the **"God of Stories"** chapter (`Triple Trick` & `Time Slip`) for free. |
| <img src="images/icons/revenrium_scandinavia/loki_dagger.png" width="28" height="28"> | **Dagger of Loki**<br>`loki_dagger` | `I / E` (`1× Iron Ingot` + `1× Emerald`). | `5.0` dmg, fast **`2.2` atk spd**, scales with `Backstab`. |
| <img src="images/icons/revenrium_scandinavia/tesseract.png" width="28" height="28"> | **Tesseract**<br>`tesseract` | Hidden inside **Church of Tønsberg** (behind the World Tree carving). | Grants **Space Stone** power while held. **Sneak + Hold RMB 3s** crushes it into bare `space_stone`. |
| <img src="images/icons/revenrium_scandinavia/space_stone.png" width="28" height="28"> | **Space Stone**<br>`space_stone` | Crushed from `tesseract`. | Fire-resistant, indestructible. Active in hand or Infinity Gauntlet (refuses Hulk). Frees Eitri's hands. |
| <img src="images/icons/revenrium_scandinavia/groot_twig.png" width="28" height="28"> | **Groot Twig**<br>`groot_twig` | Break `groot_pot` inside `milano_wreck` or dropped when Groot dies. | RMB an empty Flower Pot to plant Baby Groot (`groot_pot`). |
| <img src="images/icons/revenrium_scandinavia/groot_console.png" width="28" height="28"> | **Game Console**<br>`groot_console` | ` P  / BRB / III` (`P`=Glass Pane, `B`=Buttons, `R`=Redstone, `I`=Iron). | RMB to give Teen Groot so he follows & fights for you (returned when he becomes Adult Groot). |
| <img src="images/icons/revenrium_scandinavia/guardians_navigator_broken.png" width="28" height="28"> | **Broken Guardians' Navigator**<br>`guardians_navigator_broken` | Guaranteed in Rocket's chest inside **Wreck of the Milano** (Jungle biomes). | Repaired into working Navigator. |
| <img src="images/icons/revenrium_scandinavia/guardians_navigator.png" width="28" height="28"> | **Guardians' Navigator**<br>`guardians_navigator` | Shapeless: `guardians_navigator_broken` + `2× uru_ingot` + `1× Eye of Ender` + `1× Redstone`. | RMB teleports you (and Groot) to **Nidavellir** (saving return coordinates); RMB inside Nidavellir returns home. **30s CD**. |

---

## Heroes & Powers (`revenrium_scandinavia`)

### 1. Thor (`revenrium_scandinavia:thor`)
- **Acquisition (`ThorOrigin`):**
  1. During a **thunderstorm**, drop (`Q`) a **Totem of Undying** onto a **Lightning Rod** — bolts destroy the totem and permanently bar you from holding Totems.
  2. Slay **325 hostile mobs** AND visit **all 3 vanilla dimensions** (Overworld, Nether, End).
  3. Within 1 in-game day in the Overworld, Mjolnir crashes as a meteor `100–150` blocks away (leaving a crater + **16 Uru Ore** blocks in that chunk).
  4. Right-click Mjolnir to ascend as **Thor**.
- **Innate Passives:** Lightning immunity, `+6` Armor, `+6` Toughness, Fall & Fly-Into-Wall immunity, Nidavellir vacuum immunity, **`0.5×` Star Beam damage**.
- **Shield Clash:** Critical hammer strike on a raised Vibranium Shield (or mid-air clash) creates a `15 × power`-block shockwave (`7.0 × power` dmg).

| Branch | Ability (`ID`) | Type | XP Cost | CD | Effect *(Stormbreaker scales `power = 1.3×`)* |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Hammer | **Call the hammer** (`recall`) | Active | `5` | `3s` | Recalls hammer through walls (`3.4`), ramming enemies (`8.0 × power`). |
| Hammer | **Spin and throw** (`throw`) | Passive | `10` | — | Hold RMB `>= 0.7s` & release: throws `50m` (`10.0 × power`), returns (`8.0 × power`). Charged stages 1/2/3 explode (non-destructive): `5 / 9 / 14 × power` in `2 / 3.5 / 5 × power` radius + chain lightning. |
| Hammer | **Charge the hammer** (`charge`) | Hold | `20` | — | Calls sky lightning: Stage 1 (`2s`), Stage 2 (`4s`), Stage 3 (`6s`). Persists on item. |
| Hammer | **Release the charge** (`discharge`) | Active | `25` | `6s` | Expanding lightning shockwave: radius `3 / 5 / 7 × power`, dmg `7 / 10 / 15 × power`. |
| Flight | **Throw to ride** (`spin_ride`) | Active | `15` | `8s` | While spinning (RMB), arc-launch riding hammer (`2.6`, `5.0` ram dmg). |
| Flight | **Spin and fly** (`spin_flight`) | Hold | `25` | — | While spinning (RMB), sustained crosshair flight (`1.6`, up to `60s`, `6.0` ram dmg). Steep dive triggers hero landing. |
| Flight | **Access to the Storm Axe** (`storm_axe`) | Passive | `30` | — | Allows wielding `storm_axe` (`1.3×` hammer power; Mjolnir renounces you). |
| Flight | **Bifrost** (`bifrost`) | Active | `35` | `10s` | GUI with **8 Marks** + **Realms** tab (all visited dimensions + **Nidavellir always unlocked**). Carries nearby living entities within `1.6m`. |
| Lightning | **Throw lightning** (`lightning`) | Active | `10` | `4s` | Hand lightning beam (`50m`, `8.0` dmg + fire). |
| Lightning | **Chain lightning** (`chain_lightning`) | Active | `20` | `8s` | Chain lightning (`50m`, `8.0` dmg, `6` jumps in `12m`, `0.85×` decay). |
| Lightning | **Lightning from the hammer** (`hammer_beam`) | Active | `30` | `15s` | 5s continuous beam (`40m`, `4.0 × power`/0.5s + `6.0` chain jump every 1s). |
| Lightning | **Gift of Zeus** (`zeus`) | Active | `40` | `20s` | Expanding rings of lightning bolts radius `1..7` (`8.0` dmg per ring). |
| Ult | **God mode** (`god_mode`) | Active | `60` | `0` | *WIP placeholder in current build.* |

> **Super Soldier Extension (`worthy`):** unlocks `Call the Hammer` (`37 XP`, `3s`), `Spin and Throw` (`39 XP`), and `Lightning from the Hammer` (`41 XP`, `15s`).

---

### 2. Loki (`revenrium_scandinavia:loki`) + God of Stories (`loki_costume`)
- **Path of the Trickster (`LokiQuest`):**
  1. **False Death:** At night in a snowy biome, pop a **Totem of Undying** from **freezing damage** (Powder Snow).
  2. **Sow Discord:** Have **20 hostile mobs kill each other** within `24m`.
  3. **Trial of Reflections:** At night under open sky on flat ground, crouch motionless for **3s**. Track the true reflection (green fire hand) across 3 swap rounds (`3 / 5 / 7` swaps) and strike it within 10s. Grants **Loki** + full 4-piece Loki armor!
- **Innate Passives:** `+6 HP`, `+2` dmg, immune to normal freezing.
- **Abilities:**
  - **Root:** `Double` (`doppelganger`, 0 XP, **12s CD**): vanish `3s` (`4s` with set) + running decoy.
  - **Daggers:** `Thrown Dagger` (3 lvls, 6 XP/lvl, **1s CD**, `5.0 / 6.5 / 8.0` dmg) → `Backstab` (2 lvls, 8 XP/lvl, `1.5× / 2.0×` from behind/distracted, `+0.5×` from stealth) → `Fan of Daggers` (10 XP, **8s CD**, 7 daggers at `0.85×`) → `Blade Dance` (12 XP, **20s CD**, invulnerable blinks behind up to 6 foes in `10m`, `8.0` dmg each).
  - **Deception:** `Swap` (6 XP, **8s CD**, `24m`) → `Guise` (8 XP, **15s CD**, disguise as mob/player `60s`) → `It Wasn't Me` (2 lvls, 10 XP/lvl, `18% / 30%` illusion shatter dodge, `5s` CD) → `Legion of Illusions` (12 XP, **45s CD**, 5 fighters `12s`) → **Ultimate `Kneel!`** (`kneel`, 30 XP, **150s CD**): 8 ring clones stun all non-bosses in `16m` for **`6s`**, fire 3 dagger volleys (`5.0`) + 8 frost explosions (`6.0`).
  - **Seidr & Frost:** `Seidr Bolt` (6 XP, **2s CD**, homing `7.0`) → `Touch of a Jotun` (2 lvls, 8 XP/lvl, freeze + Lvl 2 `20%` `2s` freeze-stun) → `Casket of Winters` (10 XP, **15s CD**, `9m` frost cone `6.0` + Slowness III + freezes water) → `Jotun Form` (12 XP, **90s CD**, `25s`: `+25%` size, `+5` dmg, `+6` armor, chill aura, `30%` freeze-stun).
  - **God of Stories (full 4pc Loki set, free):** `Triple Trick` (3 exploding decoys `5.0`, `+1s` stealth) & `Time Slip` (**30s CD**, mark spot for `10s`, re-press returns & restores higher HP/food).

---

### 3. Space Stone (`revenrium_scandinavia:space_stone`)
Active while held (`space_stone` / `tesseract`) or socketed in an Infinity Gauntlet (refuses Hulk).
- **Root:** `Space Shield` (`10 XP`, Toggle) — full damage immunity + deflects projectiles (`-1.1×`), locks movement.
- **Mobility:** `Step Through Space` (`15 XP`, `+1.0` step) → `Shrinking Distance` (`20 XP`, `+30%` speed) → `Soft Fold` (`25 XP`, no fall dmg) → `Blink` (`30 XP`, **3s CD**, `32m` line-of-sight teleport).
- **Control:** `Telekinesis` (`15 XP`, **2s CD**, `24m`, launch `2.0`) → `Swap` (`20 XP`, **8s CD**, `32m`) → `Space Cage` (`25 XP`, **15s CD**, traps foe `8s`) → `Banishment` (`30 XP`, **20s CD**, warps foe `60–120m` away) → **Ultimate `Gate of Worlds`** (`45 XP`, **60s CD**, GUI teleport to **any dimension & coordinates** + cross-dim Anchor).
- **Utility:** `Pocket of Space` (`15 XP`, **1s CD**, Ender Chest anywhere) → `Anchor` (`20 XP`, **5s CD**, `Shift+key` set, `key` return) → `Tesseract Energy` (`25 XP`, **1s CD**, `8.0` bolt) → `Coordinate Teleport` (`30 XP`, **30s CD**, X/Y/Z GUI in current dim).

---

## Nidavellir, Eitri, Groot & Wreck of the Milano

- **Wreck of the Milano (`milano_wreck`):** Rare Jungle structure containing **Baby Groot in a Pot** (`groot_pot`) and Rocket's chest (guaranteed **Broken Guardians' Navigator** + music disc).
- **Raising Groot:**
  1. *Baby Groot (`groot_pot`):* Play **5 different** non-scary music discs in a Jukebox within `8m` for `30s` each and water him after each song → grows into **Teen Groot** (`30 HP`).
  2. *Teen Groot:* Give `groot_console` (RMB) so he follows across dimensions and fights (heal with Bone Meal `+8 HP`).
  3. *Adult Groot (`80 HP`, `9.0` dmg):* Evolves after **2 in-game days** following + **25 hostile mob kills** (drops console back). Inflicts Slowness III, saves owner below `30% HP` (Resistance III + Absorption II, `3m` CD), and **halves Nidavellir Star Beam damage** within `6m`.
- **Nidavellir (`revenrium_scandinavia:nidavellir`):** Reached via Guardians' Navigator, Thor's Bifrost, or Space Stone `Gate of Worlds`. Exterior is **space vacuum** (`2.0` dmg/s at 0 air; Thor, Water Breathing, and Conduit Power are immune).
  - **Igniting the Star:** Hold RMB on **Iris Wheel** `(0, 113, 11)` for `3s` unjam + `15s` enduring the Star Beam (`1.0..5.5` dmg/s bypassing armor; Thor `0.5×`, Groot within `6m` `0.5×` → `0.25×` stacked). Lights the Neutron Star for **5 minutes**.
  - **Eitri's Forge:**
    - *Free His Hands:* RMB with any Infinity Stone (not consumed).
    - *Forge Stormbreaker (1/world):* Thor + lit Star + Groot within `16m` + RMB `9× uru_ingot`.
    - *Forge Infinity Gauntlet (1/world, requires `Infinity War`):* Eitri's hands free + lit Star + RMB **`1× Nether Star`** with **`16× uru_ingot`** and **`4× Gold Block`** in inventory!

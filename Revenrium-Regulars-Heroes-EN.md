> 🌐 **Language:** [Русский](Revenrium-Regulars-Heroes-RU) | **English** · [All Items & Recipes →](Revenrium-Regulars-Items-EN) · [← Home](Home)

# Revenrium: The Regular Guys — Heroes & Abilities (`revenrium_regulars` `1.1.0`)

The largest Revenrium addon with **9 playable hero power trees**: Hulk, Iron Man (Marks 1–7), Spider-Man + Web-Shooters + Organic Webbing (`1.1.0`), Ant-Man, Wasp, Black Panther, Black Widow, and Hawkeye. For all 154 items and exact recipes (standard + HBM), see **[Items & Recipes](Revenrium-Regulars-Items-EN)**.

---

## 1. Hulk (`revenrium_regulars:hulk`)
- **Acquisition:** Stand within `8m` of a `gamma_tnt` explosion while affected by **Potion of Loss** (`revenrium_core:loss`, no other effects besides Gamma Radiation), with **empty hands and no armor**.
- **Always-Active Passives:** `+20 HP` (+10 hearts), passive regen `1 HP / 0.5s`, **`60%` damage reduction**, Gamma Radiation immunity. **Rage (`0–100%`):** `+5%` hit taken, `+3%` hit dealt, `+50%` pet death; Honey Bottle reduces `5–10%`.
- **Hulk Form (`hulk_smash`, 0 XP):** `2.3×` scale, `+20 HP`, `+11` dmg, `+20` Armor, `0.7` KB res, `+1.4` step, `+2.0` reach, fall immunity.
- **Abilities (14):**
  - *Strength:* `Earth Clod` (`5 XP`, **8s CD**, up to `64m`, `8 + 1.2×atk` in `3.6m`), `Rage Fists` (`6 XP`, damage scales with Rage), `Lift & Throw` (`8 XP`, **6s CD**, grabs mob, `6 + 0.25×atk` + `3m` AoE), `Gamma Blood` (`8 XP`, boosted regen).
  - *Power & Ult:* `Super Leap` (`5 XP`, **8s CD**, `9m` slam `5 + 0.4×atk`), `Thick Skin` (`8 XP`), `Super Clap` (`10 XP`, **12s CD**, `35m` sonic wave `7 + 0.5×atk`), `Titan Might` (`12 XP`), **Ultimate `Earthquake`** (`20 XP`, **90s CD**, 11 ground slams across `30m`, each `6 + 0.35×atk` bypassing i-frames).
  - *Mobility:* `Run Through` (`5 XP`, sprint ramp to `~19 m/s`), `Gamma Speed` (2 lvls, `6 XP`), `Stunning Roar` (`10 XP`, **40s CD**, `6s` stun in `20m`), `Giant Jump` (2 lvls, `8 XP`).

---

## 2. Iron Man (`revenrium_regulars:iron_man`)
- **Acquisition:** Brew & drink **Potion of Egoism** (Awkward + Gold Ingot, 30 min), trigger an Overworld Village **Raid**, and **lose it** → teleports you into a desert **Iron Man Bunker** with Laptop & 4 Mark 1 Assembly Frames.
- **Suit Progression:**
  - **Mark 1:** Built in the 4 bunker frames. Uses Hydrogen (`0–100%`, refill `Shift+RMB` Lava Bucket + Water Bucket). Falling `>= 30` blocks shatters it into `ruined_mark_1_*` and binds `mini_arc_reactor`.
  - **Mark 2 Prototype** (chest+boots): `15.6 m/s` flight, `2%` repulsor cost, `1%/s` drain.
  - **Mark 2:** `26 m/s`, icing shutdown at `Y=150` (`3s`), **3 upgrade slots (T1)**.
  - **Mark 3:** `41.6 m/s`, unlocks Decoy Flares & Homing Rockets, **4 slots (T2)**.
  - **Mark 4:** `83.2 m/s`, unlocks Laser, **5 slots (T3)**.
  - **Mark 5 (Suitcase):** `41.6 m/s` (capped `<= 5` blocks high), has Repulsors/Flares/Laser, **0 upgrade slots**, no Rockets/Guard/Call.
  - **Mark 6:** `104 m/s`, **6 slots (T3)**.
  - **Mark 7:** `124.8 m/s`, **7 slots (T3)**.
- **Abilities (14):** *Mark 1:* `Flamethrower` (`2% H2/s`), `Visor` (`1s`), `Jet Boost` (`5% H2/s`); *Mark 2+:* `Open Mask` (closed activates J.A.R.V.I.S. HUD), `Repulsors` (`10` dmg + upgrade, `250m`, `1%` charge, `1s CD`), `Suit Flight` + Super Landing, `Suit Power`; `Decoy Flares` (`15 XP`, `10s CD`, Mk3+, 8 flares + `5s` flash), `Homing Rockets` (`30 XP`, Mk3/4/6/7, 3 locks `200m`, `8` dmg + `2s` stun), `Laser` (`25 XP`, `10s CD`, Mk4/5/6/7, `75m`, `6s`); `Guard Mode` (`3s CD`, spawns autonomous `GuardSuit`), `Two Guards` (`30 XP`), `Guard Legion` (`40 XP`, unlimited), `Suit Call` (`5s CD`, summons from `suit_flask`), `Mark 5 Suitcase` (`3s CD`).

---

## 3. Spider-Man (`revenrium_regulars:spider_man`) + Web-Shooters (`web_shooters`)
- **Acquisition:** RMB a Cave Spider with `gamma_crystal` → kill Radioactive Spider → craft syringe with `radioactive_spider_venom` → inject *(default: 1 Spider-Man per server; `/revenrium spiderman unique`)*.
- **Passives:** `+3` dmg, Jump Boost II, `+0.5` step, `+64` safe fall, 3-segment Focus bar; mask grants Night Vision, full 4pc suit grants Speed I + Jump Boost I.
- **Spider-Man Abilities (14):** `Wall Crawl` (`0 XP`); `Spider Combo` (2 lvls, `6 XP`), `Launcher` (`8 XP`, `4s`), `Ground Pound` (`10 XP`, `7s`), `Finisher` (`12 XP`, `2s`, spends Focus); `Spider-Sense` (2 lvls, `6 XP`), `Perfect Dodge` (`8 XP`, `1s`), `Premonition` (`10 XP`, `2m` CD), `Focus Heal` (`12 XP`, `3s`), **Ultimate `Awakening`** (`25 XP`, **150s CD**, `30s` empowered state); `Agility` (2 lvls, `6 XP`), `Wall Run` (2 lvls, `8 XP`), `Charged Leap` (`10 XP`, `2s`), `Air Tricks` (`12 XP`).
- **Web-Shooters (Curios `hands`, `K` cartridges, hold `Left Alt` 2s for 8-mode Web Wheel):**
  - *8 Web Modes (`web_shot` lv 1–4):* Normal (3 hits wrap), Ricochet (4 targets), Electric (stun + chain, `2×` wet), Spray (5 fan), Heavy (1-hit wall pin), Concussive Blast, Web Bomb, Suspension Matrix.
  - *Other Abilities (13 total):* `Web Swing` (`50m`), `Web Strike` (`3s`), `Web Throw` (`8s`), `Web Grabber` (`14s`), `Point Zip` (`1s`), `Swing Mastery` (2 lvls), `Point Launch` (`3s`), `Web Wings`, `Impact Web` (`5s`), `Trip Mine` (`6s`), `Web Hang`, `Stealth Takedown` (`8s`), **Ultimate `Web Blossom`** (`25 XP`, **120s CD**, 360° web storm).
- **Second Evolution — Organic Webbing (New in `1.1.0`, "Second Bite" Ritual):**
  - **Prerequisites:** **every ability** in both the `spider_man` (14) and `web_shooters` (14) trees must be upgraded to max level, and `web_shooters` must be **unequipped** from Curios `hands`.
  - **Preparation:** craft **`Second Bite Mutagen`** (`spider_mutagen`: 2× `cobweb`, 2× `gamma_crystal`, `fermented_spider_eye`, `radioactive_spider_venom`, `honey_bottle`, 2× `phantom_membrane`) → combine with an empty `revenrium_core:syringe` → inject.
  - **3-Phase Ritual (~42s + Brood Combat):**
    1. *Phase I — Mutagen Shock (`0–12s`):* Nausea, Hunger II, spawns Wave 1 (2 Cave Spiders + 1 Radioactive Spider).
    2. *Phase II — Brood Trial (`12–30s` + clear):* Spawns Wave 2 (+1 Cave + 1 Radioactive = 5 total), Weakness I & Spider-Sense pulses. Equipping Web-Shooters or dying aborts the ritual; all 5 spiders must be defeated.
    3. *Phase III — Cocoon Shatter:* Living silk surges in your wrists — **leap into the air** to burst out in a `12m` shockwave (knockback + webbing foes), full heal, and permanent **Organic Webbing** unlock.
  - **Switching `Organic ↔ Gadgets`:** press **`V`** or click the **center core** of the `Left Alt` wheel *(removing Web-Shooters seamlessly switches to Organic without revoking the web chapter)*.
  - **Organic Mode Abilities (no Web-Shooters/cartridges needed, spends `Bio-Web` `0–100%`, regens `10/s`, or `20/s` when food `>= 14`):** `Web Swing`, standard `Web Shot` (`0.4s` CD), `Point Zip`, `Point Launch`, `Web Strike`, `Web Throw`, `Web Hang`, `Stealth Takedown`, and **Organic `Web Wings` Flight** (hold **`Space`** midair for silk-wing lift & forward propulsion at `1` Bio-Web / `4 ticks`).
  - **Gadget Mode Only (requires worn `web_shooters` + `WebFluid`):** all 7 specialized wheel modes (`Ricochet`, `Electric`, `Spray`, `Heavy`, `Concussive`, `Bomb`, `Suspension`), `Impact Web`, `Trip Mine`, `Web Grabber`, and Ultimate `Web Blossom`. *(Admin command: `/revenrium spiderman organic grant|revoke|toggle|ritual`.)*

---

## 4. Ant-Man (`revenrium_regulars:ant_man`)
- **Acquisition:** Wear the full 4-piece **Ant-Man Suit**.
- **Size Mechanics:** Shrunk (`0.1×`) keeps full jump/reach, stealth (`>4m`), fall immunity, and `+2.0` punch dmg. **Giant-Man:** Lv1 = `4×` (`+30 HP`, `+6` dmg, `+8` armor, `20s`); Lv2 = `7×` (`+50 HP`, `+10` dmg, `+10` armor, `25s`).
- **Abilities (14):** `Shrink` (`0 XP`); `Size Strike` (`6 XP`, `5s`, `16m` dash `10 + 0.5×str`), `Reflex Shrink` (2 lvls, `8 XP`, `15%/30%` dodge), `Pym Disc` (2 lvls, `10 XP`, `4s`, `Shift` grow), `Toy Truck` (`12 XP`, `18s`, `12 + 0.5×str`); `Giant-Man` (2 lvls, `6 XP`, **45s CD**), `Giant Stomp` (`8 XP`, `6s`), `Giant Grab` (`10 XP`, `4s`), `Colossus` (2 lvls, `12 XP`, up to `2×` Giant duration & removes fatigue at Lv2), **Ultimate `Subatomic`** (`25 XP`, **120s CD**, `0.02×` invuln dive dealing `5×3` + **`40.0` magic dmg** eruption, bosses `20 + 5% maxHP`); `Ant Call` (2 lvls, 4/7 Fire Ants), `Crazy Ants` (`8 XP`, `14s`, EMP + 6 ants), `Ant-thony` (`10 XP`, `20s`, flying mount), `Giant Ant` (`12 XP`, `45s`, `40 HP` mount).

---

## 5. Wasp (`revenrium_regulars:wasp`)
- **Acquisition:** Wear the full 4-piece **Wasp Suit**. Deals **`+25%` damage** to paralyzed targets.
- **Abilities (14):** `Shrink` (`0 XP`); `Stinger` (2 lvls, `6 XP`, `0.5s`, `5.0 / 7.0` dmg), `Sting Barrage` (`8 XP`, `8s`, 8×`4.0`), `Paralyzing Sting` (2 lvls, `10 XP`, `1s / 2s` paralysis), `Overcharge` (`12 XP`, `10s`, charged piercing beam `8..24` magic dmg); `Wasp Wings` (`6 XP`, flight), `Elusive` (2 lvls, `8 XP`, `25%/45%` air dodge), `Dive Strike` (`10 XP`, `5s`, `9 + 0.5×str`), `Wasp Zip` (`12 XP`, `12s`, invuln `16m` streak, `8.0` dmg), **Ultimate `Pym Surge`** (`25 XP`, **120s CD**, `12m`, `14.0` magic dmg + shrinks foes to `0.125×` for `12s` + `3s` paralysis); `Pym Disc` (`6 XP`), `Size Flurry` (2 lvls, `+2/lvl` shrunk melee), `Salt Shaker` (`10 XP`, `10s`, `10 + 0.3×str`), `Disc Volley` (`12 XP`, `12s`, 5 Shrink Discs).

---

## 6. Black Panther (`revenrium_regulars:black_panther`)
- **Acquisition:** Gather `heart_shaped_herb` in savannas → craft `heart_shaped_herb_brew` → drink & **sleep in a bed** → `16s` vision in the **Ancestral Plane** → grants Black Panther.
- **Herb Passives:** `+2` dmg, `+7` Armor, `+1` block jump, `+20%` speed. **Kinetic Energy (`0–100%`):** charged on Panther armor (`0.8%` per 1 unblocked HP taken; 2 pcs = `75%`, 3 pcs = `100%`).
- **Abilities (14):** `Panther Claws` (`0 XP`, `+2.5..+5.0` dmg, wall climb, fall immunity); *Predator:* `Silent Step` (`12 XP`), `Predator Sense` (`18 XP`), `Panther Pounce` (`25 XP`, `12s`), `Savanna Shadow` (`34 XP`, `35s`, `10s` stealth); *Vibranium:* `Vibranium Absorption` (`12 XP`, `20s`, passive `-20%` dmg / `-35%` projectiles), `Vibration Echo` (`18 XP`, `18s`, `20%` kin.), `Kinetic Slam` (`25 XP`, `10s`, `35%` kin., `8.5m`, `13.5×suit`), `Suit Overload` (`34 XP`, `22s`, `>=75%` kin., `10m`, up to **`55.5` dmg** at `100%`), **Ultimate `Bast's Wrath`** (`50 XP`, **140s CD**: normal `22s` `+6` dmg/`+40%` spd/`50%` kinetic floor; **`Shift`** — Ancestral Hunt chaining 12 targets + `8s` Wrath); *Combat:* `Lacerate` (`12 XP`, `15s`, 4 slashes + Armor Shred to `-28%`), `Energy Daggers` (`18 XP`, `20s`, 3×`7` dmg), `Parry` (`25 XP`, `25s`, `1s` stance + `18%` passive), `Bast's Blessing` (`34 XP`, `2m` CD, `<30% HP` save).

---

## 7. Black Widow (`revenrium_regulars:black_widow`)
- **Acquisition:** Craft `red_room_dossier`, finish 4 trials while holding it (`8` night/stealth kills, `100` melee dmg, `300m` sprint, `3` point-blank `<4m` kills), then RMB.
- **Abilities (14, `1–4 XP`):** `Red Room Agility`, `Silent Step`, `Shadow Cloak` (`32s`, `6s` invis), `Interrogation Mark` (`+20%` dmg taken), `Master Assassin` (`40s`, `14+4` dmg), `Smoke Decoy` (`25s`); `Evasion Reflex` (`20%/45%`), `Hurricanrana` (`16s`, `8.5` dmg), `Grappling Line` (`12s`, `26m`); `Widow's Batons` (`+4` dmg), `Widow's Bite` (`14s`, 2×`6` + tased), `Taser Discs` (`22s`, 3×`7` + tased), `EMP Overload` (`32s`, `7m`, `9+8` + chain lightning), **Ultimate `Budapest Protocol`** (`75s`, `8.5m` `12` dmg + buffs allied Hawkeye within `24m`).

---

## 8. Hawkeye (`revenrium_regulars:hawkeye`)
- **Acquisition:** Craft `marksman_dossier`, finish 4 trials while holding it (`5` bow hits `>=22m`, `3` Target hits `>=15m`, `10` bow kills, `3` airborne bow hits), then RMB. Arrow controls: `G` wheel, `B` cycle.
- **Abilities (14, `1–4 XP`):** `Eagle Eye` (`+25%` arrow speed, `+2` dmg), `Zoom Focus` (zoom + `+25%` dmg at `>=20m`), `Homing Arrow` (`22s`, `44m`); `Quick Draw` (`2×`), `Acrobatic Shot` (`13s`), `Zip Grapple` (`14s`), `Ronin Blade` (`35s`, `15s` melee `+4.5` dmg), `Blade Deflect` (`30%` projectile deflect, `-35%` melee taken in Ronin), `Multi-Shot` (`20s`, 5-arrow fan), `Arrow Storm` (`45s`, `2×7 = 14` arrows), **Ultimate `Budapest Protocol`** (`75s`, 3 homing trick arrows EMP+Explosive+Acid + buffs allied Black Widow within `24m`); `Trick Quiver` (`25%` arrow save), `Ricochet Shot` (2 bounces), `Explosive Mastery` (`+35%` blast, `-60%` self-blast).

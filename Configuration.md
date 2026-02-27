# Configuration Guide

The entire mod is controlled via a single, comprehensive JSON file located at `$profile:BS_PatrolEvent/BS_HeliConfig.json`. Note that using `0` (false) and `1` (true) is perfectly fine and natively supported by the JSON structure.

## 1. Event Settings (`EventSettings`)
Controls the global flow of the event.
* `EnableEvent`: Toggles the entire mod on or off.
* `MinPlayersToStart`: The helicopter will only spawn if this many players are online.
* `CrateBurningTime`: Time (in seconds) that the crashed loot crates will remain on fire and locked.
* `WreckDespawnTime`: Time (in minutes) before the crash site cleans itself up.
* `SpawnTime` / `RespawnTime`: Time (in minutes) for the initial spawn and subsequent respawns.

## 2. Helicopter Settings (`HelicopterSettings`)
* `HelicopterClassName`: The classname of the vehicle (default: `BS_AH64D_Apache`).
* `HelicopterHealth`: Custom HP override. Set to `0` to use default DayZ vehicle health.
* `AggroWhilePatrolling`: If true, the helicopter scans for targets below during normal flight and engages them.
* `PatrolRoutes`: A list of routes. Each route requires a `RouteName`, a `SpawnPosition`, and a list of `Waypoints` (X Y Z coordinates). The heli will cycle through these.

## 3. Crash Defenders (`CrashDefenders`)
Controls the AI guards that spawn around the wreck.
* `EnableDefenders`: Master toggle.
* `DespawnRadius` / `DespawnCheckInterval`: Defenders will despawn if no players are within this radius after the interval.
* **Defenders Array:** You can add multiple entries.
  * `ClassName`: The zombie or bot classname.
  * `Count`: Base amount to spawn.
  * `AdditionalNight`: Extra units to spawn if the crash happens at night.
  * `IsExpansionBot`: Set to true if using Expansion AI. You can specify `ExpansionFaction` and `ExpansionLoadout`.

## 4. Loot Configuration (`LootCategories` & `LootCrates`)
The mod features a highly customizable loot table system.
* **LootCategories:** Define pools of items (e.g., "Weapons", "Medical"). You can set `Min` and `Max` items to pull from this category, and assign a `SpawnChance` to each item.
* **LootCrates:** Defines the physical crates dropped at the crash site (e.g., `BS_Military_Flat`). You map `Presets` (categories) to specific crates.
* **LBMaster Integration:** If you use LB_Master, you can simply input an `LBPresetName` in the crate config to let LBMaster handle the loot generation entirely.

## 5. Difficulty (`Difficulty`)
Fine-tune the AI's lethality.
* `TurretAccuracy`: Chance for the simulated bullets to hit (0.0 to 1.0).
* `TurretMaxRange` / `MissileMaxRange`: Maximum engagement distances.
* `MissileDoubleShotChance`: Chance for the heli to fire two rockets when desperate (low HP or multiple attackers).
* `CombatOrbitSpeed` / `CombatAttackRunSpeed`: Flight speeds during different combat maneuvers.
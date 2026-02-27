<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Welcome to the BS Patrol Helicopter Wiki! 🚁</h1>
<p><strong>BS Patrol Helicopter</strong> is an advanced, highly customizable, and dynamic server-side event mod for DayZ. It introduces a fully autonomous AH-64D Apache helicopter that patrols your map, intelligently engages threats, and generates high-value, dynamic crash sites when shot down.</p>
<hr>
<h2>🌟 Core Features</h2>
<ul>
<li><strong>Dynamic Waypoint Patrols:</strong> The helicopter smoothly navigates through custom routes defined by server admins.</li>
<li><strong>Advanced AI Flight Controller:</strong> Features terrain clearance detection to avoid mountains and a dynamic combat state machine (Orbit, Pull Back, U-Turn, Attack Run).</li>
<li><strong>Lethal Weapon Systems:</strong> Equipped with machine guns and unguided missiles. Includes a "Suppression Mode" that unleashes an area-of-effect missile barrage if the heli takes damage but loses line of sight to the attackers.</li>
<li><strong>Realistic Crash Physics:</strong> Upon reaching 0 HP, the heli experiences critical failures (tail rotor loss, engine fires) and falls using actual physics (gravity, drag, momentum, bouncing) before exploding.</li>
<li><strong>Locked Burning Loot:</strong> Drops burning crates that cannot be opened until the fire naturally dies out, forcing players to defend the crash site.</li>
<li><strong>Crash Defenders:</strong> Spawns Vanilla Zombies or Expansion AI Bots to guard the crash site.</li>
<li><strong>Native Integrations:</strong> Out-of-the-box support for Expansion (Markers, Notifications, AI) and LBMaster (Groups/Markers, Preset Loot).</li>
</ul>
<hr>
<h2>📂 Getting Started</h2>
<p>Run your server once with the mod installed to generate the configuration directory.
The main configuration file will be located at:</p>
<pre><code>$profile:BS_PatrolEvent/BS_HeliConfig.json
</code></pre>
<blockquote>
<p><strong>Note:</strong> In DayZ JSON configs, booleans are represented as <code>1</code> for <code>true</code> and <code>0</code> for <code>false</code>.</p>
</blockquote>
<blockquote>
<p><strong>Tip:</strong> The mod has <code>AutoUpdateConfig</code> enabled by default. When a new version adds config sections, they will be added to your existing JSON automatically on next server boot. Set <code>"AutoUpdateConfig": 0</code> if you prefer to manage updates manually.</p>
</blockquote>
<hr>
<h2>📖 Wiki Pages</h2>

Page | Description
-- | --
Event Settings | Master event toggle, timers, player requirements, wreck despawn
Helicopter Settings | Helicopter class, health, patrol routes, aggression behavior
Difficulty & Combat | Turret, missiles, flares, combat states, suppression mode, crash damage
Wreck & Loot System | Wreck settings, crate types, loot categories, LBMaster integration
Crash Defenders | Vanilla zombies, Expansion AI bots, night scaling, despawn logic
Notifications & Markers | Server-wide alerts, Expansion map markers, LBMaster markers, searchlight
FAQ & Troubleshooting | Common issues, log locations, coordinate format, compatibility


<hr>
<h2>📁 Config File Structure Overview</h2>
<p>Your <code>BS_HeliConfig.json</code> is divided into the following top-level blocks:</p>
<pre><code class="language-json">{
    "ConfigVersion": 3,
    "AutoUpdateConfig": 1,
    "EventSettings": { ... },
    "HelicopterSettings": { ... },
    "Notifications": { ... },
    "WreckSettings": { ... },
    "SearchLightSettings": { ... },
    "MarkerSettings": { ... },
    "Difficulty": { ... },
    "CrashDefenders": { ... },
    "LootCategories": { ... },
    "LootCrates": [ ... ]
}
</code></pre>
<p>Each block is documented in detail on its respective wiki page.</p></body></html><!--EndFragment-->
</body>
</html># Welcome to the BS Patrol Helicopter Wiki! 🚁

**BS Patrol Helicopter** is an advanced, highly customizable, and dynamic server-side event mod for DayZ. It introduces a fully autonomous AH-64D Apache helicopter that patrols your map, intelligently engages threats, and generates high-value, dynamic crash sites when shot down.

---

## 🌟 Core Features

- **Dynamic Waypoint Patrols:** The helicopter smoothly navigates through custom routes defined by server admins.
- **Advanced AI Flight Controller:** Features terrain clearance detection to avoid mountains and a dynamic combat state machine (Orbit, Pull Back, U-Turn, Attack Run).
- **Lethal Weapon Systems:** Equipped with machine guns and unguided missiles. Includes a "Suppression Mode" that unleashes an area-of-effect missile barrage if the heli takes damage but loses line of sight to the attackers.
- **Realistic Crash Physics:** Upon reaching 0 HP, the heli experiences critical failures (tail rotor loss, engine fires) and falls using actual physics (gravity, drag, momentum, bouncing) before exploding.
- **Locked Burning Loot:** Drops burning crates that cannot be opened until the fire naturally dies out, forcing players to defend the crash site.
- **Crash Defenders:** Spawns Vanilla Zombies or Expansion AI Bots to guard the crash site.
- **Native Integrations:** Out-of-the-box support for Expansion (Markers, Notifications, AI) and LBMaster (Groups/Markers, Preset Loot).

---

## 📂 Getting Started

Run your server once with the mod installed to generate the configuration directory.
The main configuration file will be located at:

```
$profile:BS_PatrolEvent/BS_HeliConfig.json
```

> **Note:** In DayZ JSON configs, booleans are represented as `1` for `true` and `0` for `false`.

> **Tip:** The mod has `AutoUpdateConfig` enabled by default. When a new version adds config sections, they will be added to your existing JSON automatically on next server boot. Set `"AutoUpdateConfig": 0` if you prefer to manage updates manually.

---

## 📖 Wiki Pages

| Page | Description |
|------|-------------|
| **[[Event Settings](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Event-Settings)](Event-Settings)** | Master event toggle, timers, player requirements, wreck despawn |
| **[[Helicopter Settings](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Helicopter-settings)](Helicopter-Settings)** | Helicopter class, health, patrol routes, aggression behavior |
| **[[Difficulty & Combat](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Difficulty-&-combat)](Difficulty-&-Combat)** | Turret, missiles, flares, combat states, suppression mode, crash damage |
| **[[Wreck & Loot System](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Wreck-&-loot-system)](Wreck-&-Loot-System)** | Wreck settings, crate types, loot categories, LBMaster integration |
| **[[Crash Defenders](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Crash-defenders)](Crash-Defenders)** | Vanilla zombies, Expansion AI bots, night scaling, despawn logic |
| **[[Notifications & Markers](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/Notifications-&-markers)](Notifications-&-Markers)** | Server-wide alerts, Expansion map markers, LBMaster markers, searchlight |
| **[[FAQ & Troubleshooting](https://github.com/cjcarw/BS-Patrol-Helicopter/wiki/FAQ)](FAQ-&-Troubleshooting)** | Common issues, log locations, coordinate format, compatibility |

---

## 🔗 Mod Integrations

BS Patrol Helicopter detects and integrates with the following mods **automatically** at compile time. No extra configuration is needed — if the mod is loaded, the features activate:

| Mod | Features Unlocked |
|-----|-------------------|
| **Expansion AI** (`EXPANSIONMODAI`) | Armed AI bots as crash defenders with factions, loadouts, and loot |
| **Expansion Navigation** (`EXPANSIONMODNAVIGATION`) | 3D world markers for the helicopter in-flight and the crash site |
| **LBMaster Groups** (`LBmaster_Groups`) | 2D/3D map markers via LBMaster's static marker system |
| **LBMaster Rework** (`LBmaster_Rework`) | Use LBMaster loot presets inside crash crates instead of built-in loot |

---

## 📁 Config File Structure Overview

Your `BS_HeliConfig.json` is divided into the following top-level blocks:

```json
{
    "ConfigVersion": 3,
    "AutoUpdateConfig": 1,
    "EventSettings": { ... },
    "HelicopterSettings": { ... },
    "Notifications": { ... },
    "WreckSettings": { ... },
    "SearchLightSettings": { ... },
    "MarkerSettings": { ... },
    "Difficulty": { ... },
    "CrashDefenders": { ... },
    "LootCategories": { ... },
    "LootCrates": [ ... ]
}
```

Each block is documented in detail on its respective wiki page.
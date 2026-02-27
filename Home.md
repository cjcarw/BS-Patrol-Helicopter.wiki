# Welcome to the BS Patrol Helicopter Wiki! 🚁

**BS Patrol Helicopter** is an advanced, highly customizable, and dynamic server-side event mod for DayZ. It introduces a fully autonomous AH-64D Apache helicopter that patrols your map, intelligently engages threats, and generates high-value, dynamic crash sites when shot down.

## 🌟 Core Features
* **Dynamic Waypoint Patrols:** The helicopter smoothly navigates through custom routes defined by server admins.
* **Advanced AI Flight Controller:** Features terrain clearance detection to avoid mountains and a dynamic combat state machine (Orbit, Pull Back, U-Turn, Attack Run).
* **Lethal Weapon Systems:** Equipped with machine guns and unguided missiles. Includes a "Suppression Mode" that unleashes an area-of-effect missile barrage if the heli takes damage but loses line of sight to the attackers.
* **Realistic Crash Physics:** Upon reaching 0 HP, the heli experiences critical failures (tail rotor loss, engine fires) and falls using actual physics (gravity, drag, momentum, bouncing) before exploding.
* **Locked Burning Loot:** Drops burning crates that cannot be opened until the fire naturally dies out, forcing players to defend the crash site.
* **Crash Defenders:** Spawns Vanilla Zombies or Expansion AI Bots to guard the crash site.
* **Native Integrations:** Out-of-the-box support for Expansion (Markers, Notifications, AI) and LBMaster (Groups/Markers, Preset Loot).

## 📂 Getting Started
Run your server once with the mod installed to generate the configuration directory.
The main configuration file will be located at:
`$profile:BS_PatrolEvent/BS_HeliConfig.json`

*(Note: In DayZ JSON configs, booleans are perfectly represented as `1` for true and `0` for false).*
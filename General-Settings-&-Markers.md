# General & Event Settings

This page covers the core settings, notifications, and map markers inside `BS_HeliConfig.json`.

## 1. Core Config & Event Settings
These settings dictate the global flow of the event.

```json
"ConfigVersion": 3,
"AutoUpdateConfig": 1,
"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 5,
    "CrateBurningTime": 300,
    "WreckDespawnTime": 45,
    "SpawnTime": 15,
    "RespawnTime": 60
}
```

- ConfigVersion: Internal versioning. Do not change.

- AutoUpdateConfig: If 1, the mod will automatically append new settings to your JSON after a mod update.

- EnableEvent: 1 enables the event, 0 completely disables it.

- MinPlayersToStart: The heli will only spawn if this many players are online.

- CrateBurningTime: Time in seconds the crates remain on fire and locked.

- WreckDespawnTime: Time in minutes before the crash site cleans itself up.

- SpawnTime: Minutes to wait after a server restart before the first spawn.

- RespawnTime: Minutes to wait after the heli is destroyed before spawning a new one.
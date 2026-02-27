# Frequently Asked Questions (FAQ)

### Q: Where do I find the logs if something goes wrong?
**A:** The mod features a custom logging system. Check the `$profile:BS_PatrolEvent/logs/` folder. The logs are stamped with the year, month, day, and exact time of the session.

### Q: Why isn't the helicopter spawning?
**A:** Check the following:
1. Is your player count equal to or higher than `MinPlayersToStart`?
2. Have you waited the duration of `SpawnTime` (in minutes) after server restart?
3. Does your selected route have a valid `SpawnPosition` (Not `0 0 0`)?

### Q: Players are clicking "Open" on the crates, but nothing happens!
**A:** This is an intended mechanic. If the crate is on fire, it is "Too Hot To Handle". Players must wait for the fire to extinguish (based on your `CrateBurningTime` setting) before the action will work.

### Q: How do I make the helicopter harder to destroy?
**A:** You can increase the `HelicopterHealth` value in the config. You can also modify the `Difficulty` parameters to make the AI more aggressive, so players have less time to shoot at it without taking cover.

### Q: Can I use Expansion AI instead of Zombies for the crash site?
**A:** Yes! In the `CrashDefenders` array, set `IsExpansionBot` to `1` (true). You must also define the `ExpansionFaction` (e.g., "Militia") and the `ExpansionLoadout`.

### Q: The map markers aren't showing up.
**A:** Ensure that `MarkerSettings` are enabled in your config. The mod supports both Expansion Mod Navigation markers and LB_Master markers natively. Verify that those mods are loaded correctly on your server.
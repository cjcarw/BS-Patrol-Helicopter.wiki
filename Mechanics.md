# Event Mechanics

Understanding how the event plays out in-game will help you configure it better for your community.

### 1. The Patrol Phase
The module spawns the helicopter at the `SpawnPosition` of a randomly selected route. It smoothly flies from waypoint to waypoint. It respects terrain height and avoids crashing into mountains using a built-in terrain clearance algorithm.

### 2. Combat & Engagement
If a player shoots the helicopter, or if `AggroWhilePatrolling` is true and a player enters its line of sight, it enters Combat Mode. 
The flight controller features a dynamic threat assessment:
* **Orbit:** Circles the target to assess the situation.
* **Pull Back & U-Turn:** Gains distance and altitude to prepare for a strike.
* **Attack Run:** Dives aggressively toward the target, firing weapons.
* **Suppression Mode:** If the helicopter takes heavy damage but loses line of sight (e.g., players hide in a building), it will unleash a barrage of rockets on the last known position.

### 3. The Crash Sequence
When HP reaches 0, the helicopter does not simply vanish. It experiences critical failures (tail rotor loss, engine fires). Gravity and drag take over as it spins out of control. Depending on the speed and angle of impact, it may skid or bounce before exploding into a static wreck.

### 4. Securing the Loot
The crash creates a massive explosion that damages nearby players and destroys trees.
1. **Defenders:** Zombies or AI bots spawn immediately around the wreck.
2. **Burning Crates:** Crates are scattered around the wreckage. They are engulfed in flames.
3. **Cooldown:** Players **cannot** open the crates while they are burning. They must hold the area and fight off defenders/other players until the `CrateBurningTime` expires and the fires go out.
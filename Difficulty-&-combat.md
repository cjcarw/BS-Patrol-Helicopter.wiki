<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Difficulty &amp; Combat</h1>
<p>The <code>Difficulty</code> block controls everything about the helicopter's combat behavior: turret accuracy, missile parameters, flare countermeasures, combat maneuver states, suppression mode, patrol speed, and crash damage. This is the most detailed section of the configuration and allows you to fine-tune the experience from "easy target" to "absolute death machine."</p>
<hr>
<h2>Understanding the Combat Flow</h2>
<p>When a player shoots the helicopter, the following sequence occurs:</p>
<ol>
<li><strong>Detection:</strong> The helicopter registers the hit and identifies the attacker.</li>
<li><strong>Enter Combat:</strong> The flight controller switches from Patrol mode to Combat mode.</li>
<li><strong>Orbit (State 0):</strong> The helicopter circles the player, evaluating the threat.</li>
<li><strong>Pull Back (State 1):</strong> It flies away from the player to gain distance.</li>
<li><strong>U-Turn (State 2):</strong> It turns around in a curved arc to face the player.</li>
<li><strong>Attack Run (State 3):</strong> It charges straight at the player, firing weapons.</li>
<li><strong>Loop:</strong> After the attack run, it returns to Orbit and repeats.</li>
</ol>
<pre><code>Player shoots heli
       ↓
   [ORBIT] ←——————————————————┐
   Circles target              |
       ↓ (timer expires)       |
   [PULL BACK]                 |
   Flies away to gain distance |
       ↓                       |
   [U-TURN]                    |
   Curved turn to face player  |
       ↓ (facing target)       |
   [ATTACK RUN]                |
   Charges at player, weapons  |
   firing turret + missiles    |
       ↓ (too close or timeout)|
       └———————————————————————┘
</code></pre>
<p>If the helicopter takes heavy damage but <strong>loses line of sight</strong> to the attacker (e.g., they hide in a building), <strong>Suppression Mode</strong> activates — the helicopter carpet-bombs the area with missiles.</p>
<p>If it completely loses sight for <code>LostSightTimeout</code> seconds, it disengages and returns to patrol.</p>
<hr>
<h2>Threat Level System</h2>
<p>The helicopter dynamically adjusts its behavior based on a <strong>threat level</strong> that ranges from <strong>1.0 to 2.5</strong>:</p>
<ul>
<li><strong>More attackers</strong> = Higher threat (+0.25 per additional attacker beyond the first)</li>
<li><strong>Lower health</strong> = Higher threat (scales linearly from +0.0 at 50% HP to +0.5 at 0% HP)</li>
</ul>
<p>Higher threat makes the helicopter:</p>
<ul>
<li>Orbit faster and at a tighter radius</li>
<li>Spend less time in Orbit before attacking</li>
<li>Fly lower and faster during Attack Runs</li>
<li>Pull back for shorter durations</li>
<li>Make tighter, more aggressive U-Turns</li>
<li>Fire more frequently during suppression</li>
</ul>
<p><strong>Example threat levels:</strong></p>

Scenario | Threat Level
-- | --
1 player, heli at full HP | 1.0
2 players, heli at full HP | 1.25
1 player, heli at 25% HP | 1.25
3 players, heli at 30% HP | 1.7
4 players, heli at 10% HP | 2.15


<blockquote>
<p><strong>Damage falloff:</strong> Players at the edge of <code>CrashDamageRadius</code> receive minimal damage. Players at the center receive <code>CrashDamageMax</code>. The falloff is linear with distance.</p>
</blockquote>
<p><strong>Example — Massive explosion (danger zone):</strong></p>
<pre><code class="language-json">"CrashDamageRadius": 30.0,
"CrashDamageMax": 200.0
</code></pre>
<p><strong>Example — Small crash zone (minimal danger):</strong></p>
<pre><code class="language-json">"CrashDamageRadius": 8.0,
"CrashDamageMax": 50.0
</code></pre>
<p><strong>Example — No crash damage:</strong></p>
<pre><code class="language-json">"CrashDamageRadius": 0.0,
"CrashDamageMax": 0.0
</code></pre>
<hr>
<h2>Difficulty Presets</h2>
<p>Here are complete ready-to-use presets you can copy-paste into your config:</p>
<h3>🟢 Easy (Recommended for PvE / New Servers)</h3>
<p>Low accuracy, slow fire, weak missiles, no suppression. Forgiving for solo players.</p>
<pre><code class="language-json">"Difficulty": {
    "TurretFireCooldown": 0.15,
    "TurretMaxRange": 300.0,
    "TurretAccuracy": 0.3,
    "TurretMissAngle": 3.0,
    "TurretBurstShots": 12,
    "TurretBurstCooldown": 6.0,
    "TurretAttackCooldown": 20.0,
    "TurretAmmoType": "Bullet_556x45",

    "MissileCooldown": 8.0,
    "MissileMinRange": 60.0,
    "MissileMaxRange": 250.0,
    "MissileSpeed": 50.0,
    "MissileMaxSpeed": 80.0,
    "MissileAcceleration": 30.0,
    "MissileDoubleShotChance": 0.05,
    "MissileAngleThreshold": 0.90,

    "FlareCooldown": 8.0,
    "FlareDeployChance": 0.5,

    "CombatOrbitSpeed": 25.0,
    "CombatOrbitAltitude": 90.0,
    "CombatOrbitRadius": 180.0,
    "CombatOrbitDuration": 6.0,

    "CombatPullBackSpeed": 45.0,
    "CombatPullBackAltitude": 100.0,
    "CombatPullBackDuration": 4.0,

    "CombatUTurnSpeed": 40.0,
    "CombatUTurnAltitude": 80.0,

    "CombatAttackRunSpeed": 50.0,
    "CombatAttackRunAltitude": 65.0,
    "CombatAttackRunAgility": 1.5,
    "CombatAttackRunDuration": 3.5,
    "CombatAttackRunMinDist": 80.0,

    "LostSightTimeout": 60.0,

    "CrashDamageRadius": 12.0,
    "CrashDamageMax": 80.0,

    "PatrolSpeed": 15.0,
    "PatrolAltitude": 80.0,

    "SuppressionDamageThreshold": 999999.0,
    "SuppressionDuration": 5.0,
    "SuppressionMissileRate": 3.0,
    "SuppressionSpread": 20.0,
    "SuppressionNoLOSTime": 10.0,
    "SuppressionMultiAttackerBonus": 1.0
}
</code></pre>
<h3>🟡 Medium (Default)</h3>
<p>Use the default values listed in the <a href="https://claude.ai/chat/fc28765a-90b1-488c-b279-e684118c44a8#full-reference">Full Reference</a> section above.</p>
<h3>🔴 Hard (For Experienced PvP Groups)</h3>
<p>High accuracy, fast fire, frequent double-rockets, aggressive suppression, persistent pursuit.</p>
<pre><code class="language-json">"Difficulty": {
    "TurretFireCooldown": 0.07,
    "TurretMaxRange": 500.0,
    "TurretAccuracy": 0.8,
    "TurretMissAngle": 1.0,
    "TurretBurstShots": 30,
    "TurretBurstCooldown": 2.5,
    "TurretAttackCooldown": 8.0,
    "TurretAmmoType": "Bullet_762x54",

    "MissileCooldown": 2.5,
    "MissileMinRange": 30.0,
    "MissileMaxRange": 400.0,
    "MissileSpeed": 90.0,
    "MissileMaxSpeed": 160.0,
    "MissileAcceleration": 60.0,
    "MissileDoubleShotChance": 0.55,
    "MissileAngleThreshold": 0.75,

    "FlareCooldown": 6.0,
    "FlareDeployChance": 0.6,

    "CombatOrbitSpeed": 45.0,
    "CombatOrbitAltitude": 60.0,
    "CombatOrbitRadius": 100.0,
    "CombatOrbitDuration": 2.5,

    "CombatPullBackSpeed": 55.0,
    "CombatPullBackAltitude": 80.0,
    "CombatPullBackDuration": 1.5,

    "CombatUTurnSpeed": 50.0,
    "CombatUTurnAltitude": 60.0,

    "CombatAttackRunSpeed": 90.0,
    "CombatAttackRunAltitude": 30.0,
    "CombatAttackRunAgility": 4.5,
    "CombatAttackRunDuration": 7.0,
    "CombatAttackRunMinDist": 40.0,

    "LostSightTimeout": 240.0,

    "CrashDamageRadius": 20.0,
    "CrashDamageMax": 150.0,

    "PatrolSpeed": 25.0,
    "PatrolAltitude": 60.0,

    "SuppressionDamageThreshold": 80.0,
    "SuppressionDuration": 12.0,
    "SuppressionMissileRate": 1.0,
    "SuppressionSpread": 12.0,
    "SuppressionNoLOSTime": 3.0,
    "SuppressionMultiAttackerBonus": 2.0
}
</code></pre>
<h3>⚫ Nightmare (Squad-only, endgame challenge)</h3>
<p>Maximum aggression. Not recommended unless players have military gear and coordinated teams.</p>
<pre><code class="language-json">"Difficulty": {
    "TurretFireCooldown": 0.05,
    "TurretMaxRange": 550.0,
    "TurretAccuracy": 0.9,
    "TurretMissAngle": 0.5,
    "TurretBurstShots": 40,
    "TurretBurstCooldown": 1.5,
    "TurretAttackCooldown": 6.0,
    "TurretAmmoType": "Bullet_762x54",

    "MissileCooldown": 2.0,
    "MissileMinRange": 20.0,
    "MissileMaxRange": 500.0,
    "MissileSpeed": 100.0,
    "MissileMaxSpeed": 180.0,
    "MissileAcceleration": 70.0,
    "MissileDoubleShotChance": 0.75,
    "MissileAngleThreshold": 0.60,

    "FlareCooldown": 4.0,
    "FlareDeployChance": 0.8,

    "CombatOrbitSpeed": 50.0,
    "CombatOrbitAltitude": 50.0,
    "CombatOrbitRadius": 80.0,
    "CombatOrbitDuration": 1.5,

    "CombatPullBackSpeed": 60.0,
    "CombatPullBackAltitude": 70.0,
    "CombatPullBackDuration": 1.0,

    "CombatUTurnSpeed": 55.0,
    "CombatUTurnAltitude": 50.0,

    "CombatAttackRunSpeed": 100.0,
    "CombatAttackRunAltitude": 25.0,
    "CombatAttackRunAgility": 5.0,
    "CombatAttackRunDuration": 10.0,
    "CombatAttackRunMinDist": 30.0,

    "LostSightTimeout": 360.0,

    "CrashDamageRadius": 25.0,
    "CrashDamageMax": 200.0,

    "PatrolSpeed": 30.0,
    "PatrolAltitude": 55.0,

    "SuppressionDamageThreshold": 50.0,
    "SuppressionDuration": 15.0,
    "SuppressionMissileRate": 0.8,
    "SuppressionSpread": 10.0,
    "SuppressionNoLOSTime": 2.0,
    "SuppressionMultiAttackerBonus": 2.5
}
</code></pre></body></html><!--EndFragment-->
</body>
</html># Difficulty & Combat

The `Difficulty` block controls everything about the helicopter's combat behavior: turret accuracy, missile parameters, flare countermeasures, combat maneuver states, suppression mode, patrol speed, and crash damage. This is the most detailed section of the configuration and allows you to fine-tune the experience from "easy target" to "absolute death machine."

---

## Understanding the Combat Flow

When a player shoots the helicopter, the following sequence occurs:

1. **Detection:** The helicopter registers the hit and identifies the attacker.
2. **Enter Combat:** The flight controller switches from Patrol mode to Combat mode.
3. **Orbit (State 0):** The helicopter circles the player, evaluating the threat.
4. **Pull Back (State 1):** It flies away from the player to gain distance.
5. **U-Turn (State 2):** It turns around in a curved arc to face the player.
6. **Attack Run (State 3):** It charges straight at the player, firing weapons.
7. **Loop:** After the attack run, it returns to Orbit and repeats.

```
Player shoots heli
       ↓
   [ORBIT] ←——————————————————┐
   Circles target              |
       ↓ (timer expires)       |
   [PULL BACK]                 |
   Flies away to gain distance |
       ↓                       |
   [U-TURN]                    |
   Curved turn to face player  |
       ↓ (facing target)       |
   [ATTACK RUN]                |
   Charges at player, weapons  |
   firing turret + missiles    |
       ↓ (too close or timeout)|
       └———————————————————————┘
```

If the helicopter takes heavy damage but **loses line of sight** to the attacker (e.g., they hide in a building), **Suppression Mode** activates — the helicopter carpet-bombs the area with missiles.

If it completely loses sight for `LostSightTimeout` seconds, it disengages and returns to patrol.

---

## Threat Level System

The helicopter dynamically adjusts its behavior based on a **threat level** that ranges from **1.0 to 2.5**:

- **More attackers** = Higher threat (+0.25 per additional attacker beyond the first)
- **Lower health** = Higher threat (scales linearly from +0.0 at 50% HP to +0.5 at 0% HP)

Higher threat makes the helicopter:

- Orbit faster and at a tighter radius
- Spend less time in Orbit before attacking
- Fly lower and faster during Attack Runs
- Pull back for shorter durations
- Make tighter, more aggressive U-Turns
- Fire more frequently during suppression

**Example threat levels:**

| Scenario | Threat Level |
|----------|-------------|
| 1 player, heli at full HP | 1.0 |
| 2 players, heli at full HP | 1.25 |
| 1 player, heli at 25% HP | 1.25 |
| 3 players, heli at 30% HP | 1.7 |
| 4 players, heli at 10% HP | 2.15 |

---

## Full Reference

```json
"Difficulty": {
    "TurretFireCooldown": 0.1,
    "TurretMaxRange": 400.0,
    "TurretAccuracy": 0.6,
    "TurretMissAngle": 1.5,
    "TurretBurstShots": 20,
    "TurretBurstCooldown": 4.0,
    "TurretAttackCooldown": 15.0,
    "TurretAmmoType": "Bullet_308Win",

    "MissileCooldown": 4.0,
    "MissileMinRange": 50.0,
    "MissileMaxRange": 300.0,
    "MissileSpeed": 70.0,
    "MissileMaxSpeed": 120.0,
    "MissileAcceleration": 40.0,
    "MissileDoubleShotChance": 0.30,
    "MissileAngleThreshold": 0.85,

    "FlareCooldown": 10.0,
    "FlareDeployChance": 0.3,

    "CombatOrbitSpeed": 35.0,
    "CombatOrbitAltitude": 75.0,
    "CombatOrbitRadius": 140.0,
    "CombatOrbitDuration": 4.0,

    "CombatPullBackSpeed": 50.0,
    "CombatPullBackAltitude": 90.0,
    "CombatPullBackDuration": 2.5,

    "CombatUTurnSpeed": 45.0,
    "CombatUTurnAltitude": 70.0,

    "CombatAttackRunSpeed": 70.0,
    "CombatAttackRunAltitude": 45.0,
    "CombatAttackRunAgility": 3.0,
    "CombatAttackRunDuration": 5.0,
    "CombatAttackRunMinDist": 60.0,

    "LostSightTimeout": 140.0,

    "CrashDamageRadius": 15.0,
    "CrashDamageMax": 100.0,

    "PatrolSpeed": 20.0,
    "PatrolAltitude": 70.0,

    "SuppressionDamageThreshold": 150.0,
    "SuppressionDuration": 8.0,
    "SuppressionMissileRate": 1.5,
    "SuppressionSpread": 8.0,
    "SuppressionNoLOSTime": 5.0,
    "SuppressionMultiAttackerBonus": 1.5
}
```

---

## Turret (Machine Gun)

The turret is the helicopter's primary weapon — a predictive-aiming machine gun that fires in bursts.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `TurretFireCooldown` | Float (seconds) | `0.1` | Time between individual bullets in a burst. Lower = faster fire rate. `0.1` = 10 rounds/second, `0.05` = 20 rounds/second. |
| `TurretMaxRange` | Float (meters) | `400.0` | Maximum distance at which the turret will engage targets. Beyond this, it holds fire. |
| `TurretAccuracy` | Float (0.0–1.0) | `0.6` | Base accuracy. `1.0` = perfect aim, `0.0` = completely random. At `0.6`, most shots land near the target with some spread. |
| `TurretMissAngle` | Float (degrees) | `1.5` | Maximum deviation angle when shots miss. Higher values make misses scatter wider. At `1.5°` the misses land close; at `5.0°` they spray everywhere. |
| `TurretBurstShots` | Integer | `20` | Number of bullets per burst. After this many shots, the turret pauses for `TurretBurstCooldown`. |
| `TurretBurstCooldown` | Float (seconds) | `4.0` | Pause between bursts. The helicopter cannot fire during this time. This is the "breathing room" for players between bursts. |
| `TurretAttackCooldown` | Float (seconds) | `15.0` | Minimum time between complete attack sequences (full burst cycles). Prevents the turret from constantly firing. |
| `TurretAmmoType` | String | `"Bullet_308Win"` | The DayZ ammo class used for damage calculation. This determines how much damage each bullet deals. See the ammo reference table below. |

### TurretAmmoType Reference

You can change the turret's ammo type to any valid DayZ bullet class. This directly affects damage per hit:

| Ammo Class | Caliber | Damage | Best For |
|------------|---------|--------|----------|
| `"Bullet_308Win"` | .308 Winchester | High | **Default.** Balanced — lethal but not instant kill. Good all-rounder. |
| `"Bullet_556x45"` | 5.56x45mm | Medium | Lighter damage. Makes the turret feel like a lighter machine gun. Good for Easy difficulty. |
| `"Bullet_545x39"` | 5.45x39mm | Medium | Similar to 5.56. Slightly different ballistics. |
| `"Bullet_762x39"` | 7.62x39mm | Medium-High | AKM/SKS round. Solid damage, slightly less than .308. |
| `"Bullet_762x54"` | 7.62x54mmR | High | Mosin/SVD round. Very similar to .308. Hits hard. |
| `"Bullet_9x39"` | 9x39mm | Medium-High | VSS round. Subsonic — decent damage. |
| `"Bullet_45ACP"` | .45 ACP | Low-Medium | Pistol caliber. Low damage per hit — makes the turret feel like a light suppressive weapon. Good for very easy configs. |

> **Tip:** For a "machine gun feel" at moderate difficulty, use `"Bullet_556x45"` with high `TurretBurstShots` (30–40) and low `TurretFireCooldown` (0.05–0.07). It fires fast but each hit does moderate damage.

> **Tip:** For a "heavy cannon feel" at hard difficulty, use `"Bullet_762x54"` with low `TurretBurstShots` (8–12) and high accuracy (0.8+). Few shots but each one devastating.

**Example — Fast light machine gun (Easy):**
```json
"TurretFireCooldown": 0.05,
"TurretMaxRange": 300.0,
"TurretAccuracy": 0.3,
"TurretMissAngle": 3.0,
"TurretBurstShots": 35,
"TurretBurstCooldown": 6.0,
"TurretAttackCooldown": 20.0,
"TurretAmmoType": "Bullet_556x45"
```

**Example — Deadly sniper turret (Hard):**
```json
"TurretFireCooldown": 0.15,
"TurretMaxRange": 500.0,
"TurretAccuracy": 0.85,
"TurretMissAngle": 0.8,
"TurretBurstShots": 10,
"TurretBurstCooldown": 3.0,
"TurretAttackCooldown": 10.0,
"TurretAmmoType": "Bullet_762x54"
```

**Example — Suppressive pistol-caliber turret (Very Easy):**
```json
"TurretFireCooldown": 0.08,
"TurretMaxRange": 250.0,
"TurretAccuracy": 0.25,
"TurretMissAngle": 4.0,
"TurretBurstShots": 40,
"TurretBurstCooldown": 5.0,
"TurretAttackCooldown": 18.0,
"TurretAmmoType": "Bullet_45ACP"
```

---

## Missiles

Unguided rockets fired from pods on the helicopter's wings. The helicopter alternates between left and right pods.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `MissileCooldown` | Float (seconds) | `4.0` | Time between missile shots. Lower = more frequent rockets. |
| `MissileMinRange` | Float (meters) | `50.0` | Minimum range. The helicopter won't fire missiles at targets closer than this (too dangerous at close range). |
| `MissileMaxRange` | Float (meters) | `300.0` | Maximum range for missile engagement. Beyond this distance, no rockets are fired. |
| `MissileSpeed` | Float (m/s) | `70.0` | Initial speed of the missile when it leaves the pod. |
| `MissileMaxSpeed` | Float (m/s) | `120.0` | Maximum speed the missile can reach after accelerating. |
| `MissileAcceleration` | Float (m/s²) | `40.0` | How quickly the missile accelerates from `MissileSpeed` to `MissileMaxSpeed`. Higher = reaches max speed faster. |
| `MissileDoubleShotChance` | Float (0.0–1.0) | `0.30` | Probability of firing **two missiles at once** instead of one. At `0.30`, there's a 30% chance per shot. This chance **increases further when the helicopter is heavily damaged** (low health = more desperate). |
| `MissileAngleThreshold` | Float (0.0–1.0) | `0.85` | Dot product threshold — the helicopter must be roughly facing the target to fire. `0.85` ≈ within ~32° of center. Lower values allow wider angle shots. `0.5` would allow shots up to ~60° off-center. |

> **How missiles work:** When the cooldown expires, the helicopter checks if (1) the target is within min/max range, and (2) the helicopter is facing the target within the angle threshold. If both conditions are met, it fires from the current pod (left or right, alternating). The missile travels in a straight line from the pod toward the target's predicted position.

**Example — Rare but deadly rockets:**
```json
"MissileCooldown": 8.0,
"MissileMinRange": 80.0,
"MissileMaxRange": 400.0,
"MissileSpeed": 90.0,
"MissileMaxSpeed": 160.0,
"MissileAcceleration": 60.0,
"MissileDoubleShotChance": 0.15,
"MissileAngleThreshold": 0.90
```

**Example — Missile spam (aggressive):**
```json
"MissileCooldown": 2.5,
"MissileMinRange": 30.0,
"MissileMaxRange": 350.0,
"MissileSpeed": 80.0,
"MissileMaxSpeed": 140.0,
"MissileAcceleration": 50.0,
"MissileDoubleShotChance": 0.60,
"MissileAngleThreshold": 0.70
```

**Example — Slow, cinematic rockets (PvE/RP):**
```json
"MissileCooldown": 10.0,
"MissileMinRange": 60.0,
"MissileMaxRange": 250.0,
"MissileSpeed": 40.0,
"MissileMaxSpeed": 70.0,
"MissileAcceleration": 20.0,
"MissileDoubleShotChance": 0.05,
"MissileAngleThreshold": 0.90
```

---

## Flares (Countermeasures)

Defensive countermeasure flares deployed during combat. These are visual/cinematic effects that add immersion.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `FlareCooldown` | Float (seconds) | `10.0` | Minimum time between flare deployments. |
| `FlareDeployChance` | Float (0.0–1.0) | `0.3` | Chance of deploying flares each cycle. At `0.3`, there's a 30% chance every `FlareCooldown` seconds. |

**Example — Frequent flares (very cinematic):**
```json
"FlareCooldown": 5.0,
"FlareDeployChance": 0.7
```

**Example — Rare flares (subtle):**
```json
"FlareCooldown": 20.0,
"FlareDeployChance": 0.15
```

**Example — No flares at all:**
```json
"FlareCooldown": 9999.0,
"FlareDeployChance": 0.0
```

---

## Combat States

These settings control the helicopter's maneuver parameters during each phase of combat. All speeds, altitudes, and durations are dynamically modified by the [[Threat Level](https://claude.ai/chat/fc28765a-90b1-488c-b279-e684118c44a8#threat-level-system)](#threat-level-system).

### State 0: Orbit

The helicopter circles around the player at a distance, evaluating the situation. The orbit has organic "breathing" — the radius and speed fluctuate sinusoidally for natural movement.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `CombatOrbitSpeed` | Float (m/s) | `35.0` | Base flight speed while orbiting. Increases slightly at higher threat. |
| `CombatOrbitAltitude` | Float (meters AGL) | `75.0` | Target altitude above ground during orbit. Increases at higher threat (harder to hit from below). |
| `CombatOrbitRadius` | Float (meters) | `140.0` | Base radius of the orbit circle around the player. **Decreases at higher threat** (tighter circle = closer to player). Minimum is clamped at 80m. The radius "breathes" ±20m with sinusoidal variation. |
| `CombatOrbitDuration` | Float (seconds) | `4.0` | Base time spent orbiting before transitioning to Pull Back. **Decreases at higher threat** (attacks sooner). |

**Example — Wide, cautious orbit:**
```json
"CombatOrbitSpeed": 25.0,
"CombatOrbitAltitude": 100.0,
"CombatOrbitRadius": 200.0,
"CombatOrbitDuration": 6.0
```

**Example — Tight, aggressive orbit:**
```json
"CombatOrbitSpeed": 45.0,
"CombatOrbitAltitude": 55.0,
"CombatOrbitRadius": 90.0,
"CombatOrbitDuration": 2.5
```

---

### State 1: Pull Back

After orbiting, the helicopter flies **away** from the player in the opposite direction to gain distance before turning around for an attack run.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `CombatPullBackSpeed` | Float (m/s) | `50.0` | Flight speed while pulling back. Faster than orbit for a quick retreat. |
| `CombatPullBackAltitude` | Float (meters AGL) | `90.0` | Target altitude during pullback. Goes higher to gain tactical advantage. **Increases further at higher threat.** |
| `CombatPullBackDuration` | Float (seconds) | `2.5` | Base time spent pulling back. **Decreases at higher threat** (shorter retreat = attacks more frequently). Also ends early if distance exceeds 200m. |

**Example — Long retreat (gives players breathing room):**
```json
"CombatPullBackSpeed": 60.0,
"CombatPullBackAltitude": 120.0,
"CombatPullBackDuration": 5.0
```

**Example — Quick pull back (aggressive):**
```json
"CombatPullBackSpeed": 40.0,
"CombatPullBackAltitude": 70.0,
"CombatPullBackDuration": 1.5
```

---

### State 2: U-Turn

The helicopter performs a curved banked turn to face the player. It picks a random direction (left or right) for the turn.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `CombatUTurnSpeed` | Float (m/s) | `45.0` | Flight speed during the turn. |
| `CombatUTurnAltitude` | Float (meters AGL) | `70.0` | Target altitude during the U-turn. |

> **When does the U-Turn end?** It completes when either: (1) the helicopter is roughly facing the player (dot product > 0.4, approximately within 66° of the target), or (2) the turn has lasted longer than 3 seconds. After this, it transitions to Attack Run.

> **Threat effect:** At higher threat, the forward distance and lateral distance of the curve are reduced, making the turn tighter and faster.

**Example — Wide cinematic turn:**
```json
"CombatUTurnSpeed": 55.0,
"CombatUTurnAltitude": 85.0
```

**Example — Sharp aggressive turn:**
```json
"CombatUTurnSpeed": 35.0,
"CombatUTurnAltitude": 55.0
```

---

### State 3: Attack Run

The helicopter charges directly at the player. This is the most dangerous phase — the turret and missiles are actively firing, and the helicopter is flying low and fast.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `CombatAttackRunSpeed` | Float (m/s) | `70.0` | Flight speed during the attack pass. The fastest combat state. **Increases at higher threat.** |
| `CombatAttackRunAltitude` | Float (meters AGL) | `45.0` | Target altitude — flies low for a menacing strafing run. **Decreases at higher threat** (minimum clamped at 25m to prevent crashing). |
| `CombatAttackRunAgility` | Float | `3.0` | Turning agility during the run. Higher = better tracking of the player's movements. `1.0` = sluggish, `5.0` = very precise tracking. **Increases at higher threat.** |
| `CombatAttackRunDuration` | Float (seconds) | `5.0` | Maximum duration of the attack pass. After this, the helicopter returns to Orbit regardless of distance. |
| `CombatAttackRunMinDist` | Float (meters) | `60.0` | When the helicopter gets closer than this distance to the player, it breaks off the attack run and returns to Orbit. Prevents it from crashing into the player. |

**Example — Long, fast strafing run (terrifying):**
```json
"CombatAttackRunSpeed": 85.0,
"CombatAttackRunAltitude": 30.0,
"CombatAttackRunAgility": 4.5,
"CombatAttackRunDuration": 7.0,
"CombatAttackRunMinDist": 40.0
```

**Example — Short, cautious pass (Easy):**
```json
"CombatAttackRunSpeed": 50.0,
"CombatAttackRunAltitude": 65.0,
"CombatAttackRunAgility": 1.5,
"CombatAttackRunDuration": 3.0,
"CombatAttackRunMinDist": 80.0
```

**Example — Ultra-aggressive low pass (Hard):**
```json
"CombatAttackRunSpeed": 90.0,
"CombatAttackRunAltitude": 25.0,
"CombatAttackRunAgility": 5.0,
"CombatAttackRunDuration": 8.0,
"CombatAttackRunMinDist": 35.0
```

---

## Disengagement

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `LostSightTimeout` | Float (seconds) | `140.0` | If the helicopter loses line of sight to **all** targets for this many consecutive seconds, it disengages from combat and returns to patrol. Players must shoot it again to restart the fight. |

> **How it works:** The timer counts up while the helicopter has no line of sight to any player. If any player becomes visible again, the timer resets to 0. This means hiding briefly during an attack run doesn't cause disengagement — the player needs to stay hidden for the full duration.

**Example — Quick disengage (helicopter gives up fast):**
```json
"LostSightTimeout": 45.0
```

**Example — Very persistent hunter (almost never gives up):**
```json
"LostSightTimeout": 300.0
```

**Example — Default balanced:**
```json
"LostSightTimeout": 140.0
```

---

## Suppression Mode

When the helicopter takes significant damage but **cannot see the attackers** (they're behind cover, inside buildings, etc.), it enters Suppression Mode and carpet-bombs the last known area with missiles.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `SuppressionDamageThreshold` | Float | `150.0` | Total accumulated damage required to trigger suppression. Only counts damage received **while the helicopter has no line of sight**. Resets when suppression activates. |
| `SuppressionDuration` | Float (seconds) | `8.0` | How long the suppression barrage lasts once triggered. |
| `SuppressionMissileRate` | Float (seconds) | `1.5` | Time between missile launches during suppression. Lower = more missiles per barrage. |
| `SuppressionSpread` | Float (meters) | `8.0` | Random offset radius for each missile's impact point around the target area. Creates an area-of-effect bombardment pattern. |
| `SuppressionNoLOSTime` | Float (seconds) | `5.0` | How long the helicopter must be **continuously without line of sight** while taking damage before suppression can trigger. Prevents suppression from activating during brief cover breaks (e.g., running between trees). |
| `SuppressionMultiAttackerBonus` | Float | `1.5` | Multiplier applied when multiple attackers are detected. Effectively makes the damage threshold lower and spread wider when fighting groups. `1.0` = no bonus, `2.0` = double effectiveness. |

### How Suppression Works Step by Step

1. Player shoots the helicopter and hides in a building.
2. The helicopter takes damage but cannot see any player → `NoLOSTimer` starts counting.
3. `NoLOSTimer` exceeds `SuppressionNoLOSTime` (5 seconds) → damage starts accumulating toward threshold.
4. Accumulated damage exceeds `SuppressionDamageThreshold` (150) → **Suppression activates!**
5. The helicopter fires missiles at the last known player position every `SuppressionMissileRate` seconds.
6. Each missile has a random offset of ±`SuppressionSpread` meters from the center.
7. The barrage lasts `SuppressionDuration` seconds, then suppression ends.

**Example — Aggressive suppression (punishes hiding hard):**
```json
"SuppressionDamageThreshold": 80.0,
"SuppressionDuration": 12.0,
"SuppressionMissileRate": 1.0,
"SuppressionSpread": 15.0,
"SuppressionNoLOSTime": 3.0,
"SuppressionMultiAttackerBonus": 2.0
```

**Example — Gentle suppression (warning shots):**
```json
"SuppressionDamageThreshold": 300.0,
"SuppressionDuration": 5.0,
"SuppressionMissileRate": 3.0,
"SuppressionSpread": 20.0,
"SuppressionNoLOSTime": 8.0,
"SuppressionMultiAttackerBonus": 1.0
```

**Example — Disable suppression completely:**
```json
"SuppressionDamageThreshold": 999999.0
```

> **Tip:** Setting `SuppressionDamageThreshold` to an extremely high value effectively disables suppression, since the helicopter will never accumulate enough damage to trigger it.

---

## Patrol Behavior

These control how the helicopter flies during its normal (non-combat) patrol routes.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `PatrolSpeed` | Float (m/s) | `20.0` | Flight speed while following patrol waypoints. For reference, 20 m/s ≈ 72 km/h. |
| `PatrolAltitude` | Float (meters AGL) | `70.0` | Target altitude above ground during patrol. The helicopter smoothly adjusts to terrain height using lookahead terrain detection. |

> **How patrol altitude works:** The helicopter checks the terrain height at its current position and at a point ahead (based on speed × lookahead factor). It uses the higher of the two to avoid flying into hills. This means even with `PatrolAltitude: 50`, it won't clip into mountains.

**Example — Low and slow patrol (immersive):**
```json
"PatrolSpeed": 12.0,
"PatrolAltitude": 50.0
```

**Example — High and fast patrol (visible from far away):**
```json
"PatrolSpeed": 35.0,
"PatrolAltitude": 120.0
```

**Example — Medium patrol (default):**
```json
"PatrolSpeed": 20.0,
"PatrolAltitude": 70.0
```

---

## Crash Damage

When the helicopter crashes into the ground, it deals damage to nearby players and entities.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `CrashDamageRadius` | Float (meters) | `15.0` | Radius of the explosion damage zone at the final crash impact point. |
| `CrashDamageMax` | Float | `100.0` | Maximum damage dealt at the very center of the crash. Damage falls off with distance from center. `100.0` is typically lethal to an unprotected player standing at ground zero. |

> **Damage falloff:** Players at the edge of `CrashDamageRadius` receive minimal damage. Players at the center receive `CrashDamageMax`. The falloff is linear with distance.

**Example — Massive explosion (danger zone):**
```json
"CrashDamageRadius": 30.0,
"CrashDamageMax": 200.0
```

**Example — Small crash zone (minimal danger):**
```json
"CrashDamageRadius": 8.0,
"CrashDamageMax": 50.0
```

**Example — No crash damage:**
```json
"CrashDamageRadius": 0.0,
"CrashDamageMax": 0.0
```

---

## Difficulty Presets

Here are complete ready-to-use presets you can copy-paste into your config:

### 🟢 Easy (Recommended for PvE / New Servers)

Low accuracy, slow fire, weak missiles, no suppression. Forgiving for solo players.

```json
"Difficulty": {
    "TurretFireCooldown": 0.15,
    "TurretMaxRange": 300.0,
    "TurretAccuracy": 0.3,
    "TurretMissAngle": 3.0,
    "TurretBurstShots": 12,
    "TurretBurstCooldown": 6.0,
    "TurretAttackCooldown": 20.0,
    "TurretAmmoType": "Bullet_556x45",

    "MissileCooldown": 8.0,
    "MissileMinRange": 60.0,
    "MissileMaxRange": 250.0,
    "MissileSpeed": 50.0,
    "MissileMaxSpeed": 80.0,
    "MissileAcceleration": 30.0,
    "MissileDoubleShotChance": 0.05,
    "MissileAngleThreshold": 0.90,

    "FlareCooldown": 8.0,
    "FlareDeployChance": 0.5,

    "CombatOrbitSpeed": 25.0,
    "CombatOrbitAltitude": 90.0,
    "CombatOrbitRadius": 180.0,
    "CombatOrbitDuration": 6.0,

    "CombatPullBackSpeed": 45.0,
    "CombatPullBackAltitude": 100.0,
    "CombatPullBackDuration": 4.0,

    "CombatUTurnSpeed": 40.0,
    "CombatUTurnAltitude": 80.0,

    "CombatAttackRunSpeed": 50.0,
    "CombatAttackRunAltitude": 65.0,
    "CombatAttackRunAgility": 1.5,
    "CombatAttackRunDuration": 3.5,
    "CombatAttackRunMinDist": 80.0,

    "LostSightTimeout": 60.0,

    "CrashDamageRadius": 12.0,
    "CrashDamageMax": 80.0,

    "PatrolSpeed": 15.0,
    "PatrolAltitude": 80.0,

    "SuppressionDamageThreshold": 999999.0,
    "SuppressionDuration": 5.0,
    "SuppressionMissileRate": 3.0,
    "SuppressionSpread": 20.0,
    "SuppressionNoLOSTime": 10.0,
    "SuppressionMultiAttackerBonus": 1.0
}
```

### 🟡 Medium (Default)

Use the default values listed in the [[Full Reference](https://claude.ai/chat/fc28765a-90b1-488c-b279-e684118c44a8#full-reference)](#full-reference) section above.

### 🔴 Hard (For Experienced PvP Groups)

High accuracy, fast fire, frequent double-rockets, aggressive suppression, persistent pursuit.

```json
"Difficulty": {
    "TurretFireCooldown": 0.07,
    "TurretMaxRange": 500.0,
    "TurretAccuracy": 0.8,
    "TurretMissAngle": 1.0,
    "TurretBurstShots": 30,
    "TurretBurstCooldown": 2.5,
    "TurretAttackCooldown": 8.0,
    "TurretAmmoType": "Bullet_762x54",

    "MissileCooldown": 2.5,
    "MissileMinRange": 30.0,
    "MissileMaxRange": 400.0,
    "MissileSpeed": 90.0,
    "MissileMaxSpeed": 160.0,
    "MissileAcceleration": 60.0,
    "MissileDoubleShotChance": 0.55,
    "MissileAngleThreshold": 0.75,

    "FlareCooldown": 6.0,
    "FlareDeployChance": 0.6,

    "CombatOrbitSpeed": 45.0,
    "CombatOrbitAltitude": 60.0,
    "CombatOrbitRadius": 100.0,
    "CombatOrbitDuration": 2.5,

    "CombatPullBackSpeed": 55.0,
    "CombatPullBackAltitude": 80.0,
    "CombatPullBackDuration": 1.5,

    "CombatUTurnSpeed": 50.0,
    "CombatUTurnAltitude": 60.0,

    "CombatAttackRunSpeed": 90.0,
    "CombatAttackRunAltitude": 30.0,
    "CombatAttackRunAgility": 4.5,
    "CombatAttackRunDuration": 7.0,
    "CombatAttackRunMinDist": 40.0,

    "LostSightTimeout": 240.0,

    "CrashDamageRadius": 20.0,
    "CrashDamageMax": 150.0,

    "PatrolSpeed": 25.0,
    "PatrolAltitude": 60.0,

    "SuppressionDamageThreshold": 80.0,
    "SuppressionDuration": 12.0,
    "SuppressionMissileRate": 1.0,
    "SuppressionSpread": 12.0,
    "SuppressionNoLOSTime": 3.0,
    "SuppressionMultiAttackerBonus": 2.0
}
```

### ⚫ Nightmare (Squad-only, endgame challenge)

Maximum aggression. Not recommended unless players have military gear and coordinated teams.

```json
"Difficulty": {
    "TurretFireCooldown": 0.05,
    "TurretMaxRange": 550.0,
    "TurretAccuracy": 0.9,
    "TurretMissAngle": 0.5,
    "TurretBurstShots": 40,
    "TurretBurstCooldown": 1.5,
    "TurretAttackCooldown": 6.0,
    "TurretAmmoType": "Bullet_762x54",

    "MissileCooldown": 2.0,
    "MissileMinRange": 20.0,
    "MissileMaxRange": 500.0,
    "MissileSpeed": 100.0,
    "MissileMaxSpeed": 180.0,
    "MissileAcceleration": 70.0,
    "MissileDoubleShotChance": 0.75,
    "MissileAngleThreshold": 0.60,

    "FlareCooldown": 4.0,
    "FlareDeployChance": 0.8,

    "CombatOrbitSpeed": 50.0,
    "CombatOrbitAltitude": 50.0,
    "CombatOrbitRadius": 80.0,
    "CombatOrbitDuration": 1.5,

    "CombatPullBackSpeed": 60.0,
    "CombatPullBackAltitude": 70.0,
    "CombatPullBackDuration": 1.0,

    "CombatUTurnSpeed": 55.0,
    "CombatUTurnAltitude": 50.0,

    "CombatAttackRunSpeed": 100.0,
    "CombatAttackRunAltitude": 25.0,
    "CombatAttackRunAgility": 5.0,
    "CombatAttackRunDuration": 10.0,
    "CombatAttackRunMinDist": 30.0,

    "LostSightTimeout": 360.0,

    "CrashDamageRadius": 25.0,
    "CrashDamageMax": 200.0,

    "PatrolSpeed": 30.0,
    "PatrolAltitude": 55.0,

    "SuppressionDamageThreshold": 50.0,
    "SuppressionDuration": 15.0,
    "SuppressionMissileRate": 0.8,
    "SuppressionSpread": 10.0,
    "SuppressionNoLOSTime": 2.0,
    "SuppressionMultiAttackerBonus": 2.5
}
```
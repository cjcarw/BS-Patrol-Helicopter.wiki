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
<p>If the helicopter takes heavy damage but <strong>loses line of sight</strong> to the attacker (e.g., they hide in a building), <strong>Suppression Mode</strong> activates — the helicopter carpet-bombs the area with missiles.</p>
<p>If it completely loses sight for <code>LostSightTimeout</code> seconds, it disengages and returns to patrol.</p>
<hr>
<h2>Threat Level System</h2>
<p>The helicopter dynamically adjusts its behavior based on a <strong>threat level</strong> (1.0 to 2.5):</p>
<ul>
<li><strong>More attackers</strong> = Higher threat (+0.25 per additional attacker)</li>
<li><strong>Lower health</strong> = Higher threat (up to +0.5 at 0% HP)</li>
</ul>
<p>Higher threat makes the helicopter:</p>
<ul>
<li>Orbit faster and closer</li>
<li>Spend less time in Orbit (attacks sooner)</li>
<li>Fly lower and faster during Attack Runs</li>
<li>Pull back shorter distances</li>
<li>Make tighter U-Turns</li>
</ul>
<hr>
<h2>Full Reference</h2>
<pre><code class="language-json">"Difficulty": {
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
</code></pre>
<hr>
<h2>Turret (Machine Gun)</h2>
<p>The turret is the helicopter's primary weapon — a predictive-aiming machine gun that fires in bursts.</p>

Option | Type | Default | Description
-- | -- | -- | --
TurretFireCooldown | Float (seconds) | 0.1 | Time between individual bullets in a burst. Lower = faster fire rate. 0.1 = 10 rounds/second.
TurretMaxRange | Float (meters) | 400.0 | Maximum distance at which the turret will engage targets. Beyond this, it holds fire.
TurretAccuracy | Float (0.0–1.0) | 0.6 | Base accuracy. 1.0 = perfect aim, 0.0 = completely random. At 0.6, most shots land near the target with some spread.
TurretMissAngle | Float (degrees) | 1.5 | Maximum deviation angle when shots miss. Higher values make misses scatter wider.
TurretBurstShots | Integer | 20 | Number of bullets per burst. After this many shots, the turret pauses.
TurretBurstCooldown | Float (seconds) | 4.0 | Pause between bursts. The helicopter cannot fire during this time.
TurretAttackCooldown | Float (seconds) | 15.0 | Minimum time between attack volleys (burst sequences). Prevents constant fire.
TurretAmmoType | String | "Bullet_308Win" | The DayZ ammo class used for damage calculation. Determines damage per hit.


<p><strong>Example — Massive explosion radius:</strong></p>
<pre><code class="language-json">"CrashDamageRadius": 30.0,
"CrashDamageMax": 150.0
</code></pre>
<hr>
<h2>Difficulty Presets</h2>
<p>Here are some ready-to-use presets you can paste into your config:</p>
<h3>🟢 Easy (Recommended for PvE / New Servers)</h3>
<pre><code class="language-json">"Difficulty": {
    "TurretAccuracy": 0.3,
    "TurretBurstShots": 10,
    "TurretBurstCooldown": 6.0,
    "TurretAttackCooldown": 20.0,
    "MissileCooldown": 6.0,
    "MissileDoubleShotChance": 0.10,
    "CombatAttackRunSpeed": 55.0,
    "CombatAttackRunAltitude": 60.0,
    "LostSightTimeout": 60.0,
    "SuppressionDamageThreshold": 999999.0,
    "PatrolSpeed": 15.0,
    "PatrolAltitude": 80.0
}
</code></pre>
<h3>🟡 Medium (Default)</h3>
<p>Use the default values listed above.</p>
<h3>🔴 Hard (For Experienced PvP Groups)</h3>
<pre><code class="language-json">"Difficulty": {
    "TurretAccuracy": 0.8,
    "TurretFireCooldown": 0.07,
    "TurretBurstShots": 30,
    "TurretBurstCooldown": 2.5,
    "TurretAttackCooldown": 10.0,
    "MissileCooldown": 3.0,
    "MissileDoubleShotChance": 0.50,
    "MissileMaxSpeed": 150.0,
    "CombatOrbitDuration": 2.5,
    "CombatAttackRunSpeed": 85.0,
    "CombatAttackRunAltitude": 30.0,
    "CombatAttackRunAgility": 4.5,
    "LostSightTimeout": 240.0,
    "SuppressionDamageThreshold": 80.0,
    "SuppressionDuration": 12.0,
    "SuppressionMissileRate": 1.0,
    "SuppressionSpread": 15.0
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>
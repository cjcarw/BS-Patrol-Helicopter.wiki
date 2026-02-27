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
<p>Additionally, <strong>Suppression Mode</strong> and <strong>Disengagement</strong> can occur during combat — both are configured separately and documented in their own sections below.</p>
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
<p>Use the default values listed in the <strong>Full Reference</strong> section at the top of this page.</p>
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
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>FAQ &amp; Troubleshooting</h1>
<p>Common questions, known issues, and solutions for BS Patrol Helicopter.</p>
<hr>
<h2>General Questions</h2>
<h3>Where is the config file?</h3>
<pre><code>$profile:BS_PatrolEvent/BS_HeliConfig.json
</code></pre>
<p>On most servers this translates to something like:</p>
<pre><code>/path/to/your/server/profile/BS_PatrolEvent/BS_HeliConfig.json
</code></pre>
<p>The file is generated automatically on first server boot with the mod loaded.</p>
<h3>How do I reset the config to default?</h3>
<p>Delete <code>BS_HeliConfig.json</code> and restart the server. A fresh config with default values will be generated.</p>
<h3>What does <code>ConfigVersion</code> do?</h3>
<p>The mod uses <code>ConfigVersion</code> to track config migrations. When a new mod version adds new config sections (like <code>WreckSettings</code> or <code>MarkerSettings</code>), it checks the version number and automatically adds missing sections if <code>AutoUpdateConfig</code> is <code>1</code>. <strong>Do not manually change this value.</strong></p>
<h3>What does <code>AutoUpdateConfig</code> do?</h3>
<p>When set to <code>1</code> (default), the mod will automatically add new config sections to your JSON when you update the mod. The existing values you've customized are <strong>never overwritten</strong> — only new, previously-missing sections are added with their defaults.</p>
<p>Set to <code>0</code> if you want full manual control over the JSON file. New sections will still be loaded with defaults in memory, but the JSON file won't be modified.</p>
<hr>
<h2>Common Issues</h2>
<h3>"Spawn position is 0 0 0. Check BS_HeliConfig.json."</h3>
<p><strong>Cause:</strong> The <code>PatrolRoutes</code> array is empty, or the spawn position coordinates are invalid.</p>
<p><strong>Solution:</strong> Make sure you have at least one route with a valid <code>SpawnPosition</code>:</p>
<pre><code class="language-json">"PatrolRoutes": [
    {
        "RouteName": "My Route",
        "SpawnPosition": "5213.19 390.0 9080.21",
        "Waypoints": [
            "4205.63 390.2 10859.44"
        ]
    }
]
</code></pre>
<blockquote>
<p>⚠️ <strong>Common mistake:</strong> Using commas in coordinates. The format must be <code>"X Y Z"</code> with spaces, <strong>not</strong> <code>"X, Y, Z"</code>.</p>
</blockquote>
<h3>The helicopter doesn't spawn</h3>
<p>Check these in order:</p>
<ol>
<li><strong>Is the event enabled?</strong> <code>"EnableEvent": 1</code></li>
<li><strong>Are there enough players?</strong> Check <code>MinPlayersToStart</code>. The mod logs <code>"Insufficient players (X/Y)"</code> if the count is too low.</li>
<li><strong>Is a previous helicopter still active?</strong> The mod won't spawn a new one if the previous helicopter hasn't crashed yet. Check logs for <code>"Previous helicopter is still active"</code>.</li>
<li><strong>Check your spawn position.</strong> If it's <code>"0 0 0"</code> or invalid, the helicopter can't be created.</li>
<li><strong>Check the server log</strong> for errors from <code>[BSPatrolModule]</code>.</li>
</ol>
<h3>The helicopter spawns but doesn't move</h3>
<ul>
<li>Make sure <code>PatrolRoutes</code> has at least one route with valid <code>Waypoints</code>.</li>
<li>Check that the waypoint coordinates are valid positions on your map.</li>
<li>If using a custom map, make sure the coordinates are within the map boundaries.</li>
</ul>
<h3>The helicopter flies underground or into mountains</h3>
<p>The flight controller uses terrain detection and altitude smoothing to avoid this. However, if your waypoints are in extremely mountainous areas with steep elevation changes:</p>
<ul>
<li>Increase <code>PatrolAltitude</code> in the <code>Difficulty</code> section (try <code>100</code>–<code>150</code> for mountainous terrain).</li>
<li>Space your waypoints further apart so the helicopter has time to adjust altitude.</li>
</ul>
<h3>Crates spawn but have no loot</h3>
<ul>
<li>Make sure <code>LootCrates</code> has <strong>at least as many entries</strong> as <code>CrateCount</code>.</li>
<li>Check that <code>Presets</code> in each crate entry match the names of categories defined in <code>LootCategories</code> (case-sensitive).</li>
<li>If using LBMaster, verify the <code>LBPresetName</code> matches an existing preset. Check logs for <code>"LB Preset 'X' NOT found"</code>.</li>
</ul>
<h3>Expansion AI bots don't spawn</h3>
<ul>
<li>Verify that Expansion AI (<code>EXPANSIONMODAI</code>) is installed and loaded on the server.</li>
<li>Check that <code>IsExpansionBot</code> is set to <code>1</code> for bot entries.</li>
<li>Check logs for <code>"EXPANSIONMODAI not active. Ignoring bot"</code>.</li>
<li>Make sure the <code>ClassName</code> is a valid survivor class (e.g., <code>"SurvivorM_Hassan"</code>).</li>
</ul>
<h3>Defenders spawn inside buildings</h3>
<p>The mod uses raycasting to avoid this, but it can occasionally happen in dense areas. You can:</p>
<ul>
<li>Reduce <code>SpawnRadius</code> to keep defenders closer to the wreck (usually in open ground).</li>
<li>Accept that ~5% of spawns near buildings might clip slightly — they'll pathfind out.</li>
</ul>
<h3>Map markers don't appear</h3>
<ul>
<li>Markers require <strong>Expansion Navigation</strong> or <strong>LBMaster Groups</strong> to be installed.</li>
<li>Check <code>MarkerSettings</code> — make sure the relevant toggles are <code>1</code>.</li>
<li>Verify the integration mod is loaded (check for their entries in server logs).</li>
</ul>
<h3>The wreck persists after server restart</h3>
<p>It shouldn't — the wreck's <code>OnStoreLoad</code> method auto-deletes it on load. If you're seeing a persistent wreck:</p>
<ul>
<li>It may be a different object or mod creating it.</li>
<li>Check if something else is re-saving the wreck to the storage file.</li>
</ul>
<hr>
<h2>Log Locations</h2>
<p>The mod logs to the standard DayZ server log (<code>*.RPT</code> file). Look for entries prefixed with:</p>

Prefix | Source
-- | --
[BSPatrolModule] | Module lifecycle (spawn, retry, config loading)
[BS_FlightController] | Combat state changes, patrol transitions
[BS_Wreck] | Crate spawning, loot population
Defenders spawned: | Defender spawn summary
CrashedEvent: | LBMaster loot preset results


<h3>Can I use this alongside other helicopter mods?</h3>
<p>Yes — BS Patrol Helicopter is a self-contained event. It doesn't modify any vanilla helicopter classes. It can coexist with vehicle mods, other helicopter events, or AI mods.</p>
<h3>Does this work on custom maps?</h3>
<p>Yes, but you <strong>must</strong> configure your own <code>PatrolRoutes</code> with coordinates that are valid for your map. The default routes are for Chernarus.</p>
<h3>Does this require a client-side mod?</h3>
<p>Yes — the mod must be loaded on both server <strong>and</strong> client (it includes particle effects, sounds, models, and animations that are needed client-side).</p>
<hr>
<h2>Performance Tips</h2>
<ol>
<li><strong>Use <code>DespawnRadius</code></strong> in <code>CrashDefenders</code> to clean up zombies/bots when players leave the area.</li>
<li><strong>Set <code>WreckDespawnTime</code></strong> to auto-remove old crash sites. Without this, wreck effects (fire, smoke, lights) run until server restart.</li>
<li><strong>Don't go overboard with defenders.</strong> 15–20 total is reasonable. 50+ zombies can cause server lag.</li>
<li><strong>Increase <code>DespawnCheckInterval</code></strong> if you have many active crash sites. The check is lightweight but runs on a timer.</li>
<li><strong>Use <code>RespawnTime</code></strong> to control event frequency. Overlapping events (helicopter alive while wreck exists) are handled gracefully, but more events = more server load.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>
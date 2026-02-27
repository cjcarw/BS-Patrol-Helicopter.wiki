<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Event Settings</h1>
<p>The <code>EventSettings</code> block controls the master event lifecycle: whether the event runs, when helicopters spawn, minimum player requirements, and wreck cleanup timing.</p>
<hr>
<h2>Full Reference</h2>
<pre><code class="language-json">"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 1,
    "SpawnTime": 5,
    "RespawnTime": 10,
    "CrateBurningTime": 30,
    "WreckDespawnTime": 0
}
</code></pre>
<hr>
<h2>Option Details</h2>
<h3><code>EnableEvent</code></h3>

  |  
-- | --
Type | Boolean (1 / 0)
Default | 1
Description | Master switch for the entire mod. When set to 0, no helicopter will ever spawn. Useful for temporarily disabling the event without removing the mod.


<blockquote>
<p><strong>Note:</strong> The wreck is <strong>not persistent</strong> across server restarts. If the server restarts, any existing wreck is automatically deleted on load.</p>
</blockquote>
<p><strong>Example — Wreck disappears after 45 minutes:</strong></p>
<pre><code class="language-json">"WreckDespawnTime": 45
</code></pre>
<hr>
<h2>Complete Example: Hardcore PvP Server</h2>
<pre><code class="language-json">"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 10,
    "SpawnTime": 20,
    "RespawnTime": 60,
    "CrateBurningTime": 180,
    "WreckDespawnTime": 30
}
</code></pre>
<p>This configuration:</p>
<ul>
<li>Requires 10 players online</li>
<li>First helicopter spawns 20 minutes after restart</li>
<li>A new helicopter every hour</li>
<li>Crates burn for 3 full minutes</li>
<li>Wreck auto-despawns after 30 minutes</li>
</ul>
<h2>Complete Example: Casual / Low-Pop Server</h2>
<pre><code class="language-json">"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 1,
    "SpawnTime": 5,
    "RespawnTime": 15,
    "CrateBurningTime": 15,
    "WreckDespawnTime": 0
}
</code></pre>
<p>This configuration:</p>
<ul>
<li>Starts with just 1 player</li>
<li>Helicopter spawns quickly (5 min)</li>
<li>Frequent respawns (every 15 min)</li>
<li>Short burn time (15 seconds)</li>
<li>Wreck stays until restart</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
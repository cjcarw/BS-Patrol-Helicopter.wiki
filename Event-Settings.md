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
<hr>
<h3><code>EnableEvent</code></h3>

  |  
-- | --
Type | Boolean (1 / 0)
Default | 1
Description | Master switch for the entire mod. When set to 0, no helicopter will ever spawn. Useful for temporarily disabling the event without removing the mod from your load order.


<blockquote>
<p><strong>Note:</strong> The wreck is <strong>not persistent</strong> across server restarts. If the server restarts, any existing wreck is automatically deleted on load regardless of this setting.</p>
</blockquote>
<blockquote>
<p><strong>Performance tip:</strong> On servers with frequent events, setting a reasonable despawn time (30–60 minutes) prevents accumulation of crash site effects (fire particles, smoke, lights, sounds) that can impact client performance over long sessions.</p>
</blockquote>
<p><strong>Example — Wreck disappears after 45 minutes:</strong></p>
<pre><code class="language-json">"WreckDespawnTime": 45
</code></pre>
<p><strong>Example — Quick cleanup (20 minutes):</strong></p>
<pre><code class="language-json">"WreckDespawnTime": 20
</code></pre>
<p><strong>Example — Wreck stays until restart (default):</strong></p>
<pre><code class="language-json">"WreckDespawnTime": 0
</code></pre>
<hr>
<h2>Complete Examples</h2>
<h3>Hardcore PvP Server</h3>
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
<li>Requires 10 players online before the event starts</li>
<li>First helicopter spawns 20 minutes after server restart</li>
<li>A new helicopter spawns every hour</li>
<li>Crates burn for 3 full minutes — plenty of time for PvP fights to develop</li>
<li>Wreck auto-despawns after 30 minutes to keep the map clean</li>
</ul>
<hr>
<h3>Casual / Low-Pop Server</h3>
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
<li>Starts with just 1 player — always active</li>
<li>Helicopter spawns quickly after restart (5 min)</li>
<li>Frequent respawns every 15 minutes</li>
<li>Short burn time (15 seconds) — players can loot fast</li>
<li>Wreck stays until server restart</li>
</ul>
<hr>
<h3>RP / Immersive Server</h3>
<pre><code class="language-json">"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 3,
    "SpawnTime": 30,
    "RespawnTime": 120,
    "CrateBurningTime": 60,
    "WreckDespawnTime": 90
}
</code></pre>
<p>This configuration:</p>
<ul>
<li>Needs at least 3 players for the event to feel meaningful</li>
<li>Long delay before first spawn (30 min) — gives RP time to develop</li>
<li>Helicopter every 2 hours — feels like a rare, significant event</li>
<li>Crates burn for 1 minute — moderate tension</li>
<li>Wreck despawns after 90 minutes — crash site is a temporary landmark</li>
</ul>
<hr>
<h3>Testing / Admin Server</h3>
<pre><code class="language-json">"EventSettings": {
    "EnableEvent": 1,
    "MinPlayersToStart": 1,
    "SpawnTime": 1,
    "RespawnTime": 5,
    "CrateBurningTime": 5,
    "WreckDespawnTime": 10
}
</code></pre>
<p>This configuration:</p>
<ul>
<li>1 player, spawns in 1 minute, respawns every 5 minutes</li>
<li>Minimal burn time for quick testing</li>
<li>Wreck cleans up fast so you can test repeatedly</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
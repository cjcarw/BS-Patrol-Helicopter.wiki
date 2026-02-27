<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Helicopter Settings</h1>
<p>The <code>HelicopterSettings</code> block controls the helicopter's identity, durability, aggression behavior, and the patrol routes it follows across the map.</p>
<hr>
<h2>Full Reference</h2>
<pre><code class="language-json">"HelicopterSettings": {
    "HelicopterClassName": "BS_AH64D_Apache",
    "HelicopterHealth": 0,
    "AggroWhilePatrolling": 0,
    "PatrolAggroRange": 300.0,
    "PatrolAggroPursue": 0,
    "PatrolRoutes": [
        {
            "RouteName": "Airfield Route",
            "SpawnPosition": "5213.19 390.0 9080.21",
            "Waypoints": [
                "4205.63 390.2 10859.44",
                "3953.76 390.0 10735.22",
                "4550.12 390.0 10520.33",
                "4246.88 390.0 10177.47"
            ]
        }
    ]
}
</code></pre>
<hr>
<h2>Option Details</h2>
<h3><code>HelicopterClassName</code></h3>

  |  
-- | --
Type | String
Default | "BS_AH64D_Apache"
Description | The class name of the helicopter object to spawn. Unless you have created a custom helicopter model that extends BS_AH64D_Apache_Base, you should leave this as the default.


<h3>Coordinate Format</h3>
<p>Coordinates are strings in the format <code>"X Y Z"</code> where:</p>
<ul>
<li><strong>X</strong> = East/West position</li>
<li><strong>Y</strong> = Altitude (height above sea level) — <strong>this is used as the helicopter's target flight altitude for the route</strong></li>
<li><strong>Z</strong> = North/South position</li>
</ul>
<blockquote>
<p><strong>Tip:</strong> The Y value in <code>SpawnPosition</code> determines where the helicopter initially appears. A good altitude is <code>300</code>–<code>500</code> to keep it high enough to fly in from the distance realistically. The helicopter's actual patrol altitude is controlled by <code>Difficulty.PatrolAltitude</code> (height above ground), so the Y value in waypoints is mostly cosmetic for spawn/despawn.</p>
</blockquote>
<h3>Getting Coordinates</h3>
<p>You can get coordinates in DayZ using:</p>
<ul>
<li><strong>In-game admin tools</strong> (press <code>F1</code> in many admin mods)</li>
<li><strong>iZurvive map</strong> (right-click → copy coordinates)</li>
<li><strong>DayZ Editor</strong></li>
<li>The <strong>DayZ server log</strong> (player positions are logged)</li>
</ul>
<blockquote>
<p>⚠️ <strong>Common Mistake:</strong> Make sure coordinates are separated by spaces, not commas. The format is <code>"X Y Z"</code> not <code>"X, Y, Z"</code>.</p>
</blockquote>
<h3>Example: Multi-Route Setup (Chernarus)</h3>
<pre><code class="language-json">"PatrolRoutes": [
    {
        "RouteName": "South Coast",
        "SpawnPosition": "14000.0 400.0 2500.0",
        "Waypoints": [
            "12800.0 400.0 3200.0",
            "10500.0 400.0 2200.0",
            "8200.0 400.0 3000.0",
            "6000.0 400.0 2500.0"
        ]
    },
    {
        "RouteName": "NWAF Circuit",
        "SpawnPosition": "5213.19 400.0 9080.21",
        "Waypoints": [
            "4205.63 400.0 10859.44",
            "3953.76 400.0 10735.22",
            "4550.12 400.0 10520.33",
            "4246.88 400.0 10177.47"
        ]
    },
    {
        "RouteName": "Tisy Military",
        "SpawnPosition": "1500.0 500.0 14000.0",
        "Waypoints": [
            "1867.30 500.0 13845.36",
            "1376.84 500.0 13662.82",
            "1677.32 500.0 14350.05"
        ]
    }
]
</code></pre>
<p>This setup creates three patrol zones. Each server cycle, the helicopter will randomly start on one and eventually cycle through all of them.</p>
<h3>Example: Single Route (Simple)</h3>
<pre><code class="language-json">"PatrolRoutes": [
    {
        "RouteName": "Main Route",
        "SpawnPosition": "14000.0 400.0 8000.0",
        "Waypoints": [
            "12000.0 400.0 9000.0",
            "10000.0 400.0 7000.0",
            "8000.0 400.0 8500.0",
            "6000.0 400.0 6000.0",
            "4000.0 400.0 9000.0",
            "2000.0 400.0 12000.0"
        ]
    }
]
</code></pre>
<p>A single route that traverses the map from east to west.</p>
<hr>
<h2>Tips for Route Design</h2>
<ol>
<li><strong>Start outside the action.</strong> Place <code>SpawnPosition</code> at the edge of the map or high in the air so the helicopter "arrives" rather than appearing suddenly over players.</li>
<li><strong>Space waypoints 1–3 km apart.</strong> Too close and the helicopter just wiggles in place. Too far and it takes ages between patrol areas.</li>
<li><strong>Cover high-traffic areas.</strong> Route the helicopter over military bases, high-tier loot zones, or known PvP hotspots for maximum engagement.</li>
<li><strong>Use 3+ routes for variety.</strong> With multiple routes, each helicopter feels different. Players can't predict exactly where it will go.</li>
<li><strong>Test on an empty server first.</strong> Watch the helicopter fly a full cycle to make sure it doesn't clip through terrain or fly over boring areas.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Notifications &amp; Markers</h1>
<p>This page covers the <code>Notifications</code>, <code>MarkerSettings</code>, and <code>SearchLightSettings</code> blocks. These control server-wide alerts, map markers (for Expansion and LBMaster), and the helicopter's searchlight.</p>
<hr>
<h2>Notifications</h2>
<p>The mod can send server-wide UI notifications for three event phases: spawn, crash, and despawn.</p>
<pre><code class="language-json">"Notifications": {
    "NotificationIcon": "BS_Event_Logo/Logo/BS_Patrol_Noti.paa",
    "NotificationTitleKey": "#STR_BS_Heli_Title",

    "EnableSpawnNotification": 1,
    "SpawnNotificationKey": "#STR_BS_Heli_Spawn_Alert",

    "EnableCrashNotification": 1,
    "CrashNotificationKey": "#STR_BS_Heli_Crash_Alert",

    "EnableDespawnNotification": 1,
    "DespawnNotificationKey": "#STR_BS_Heli_Despawn_Alert"
}
</code></pre>
<h3>Option Details</h3>

Option | Type | Default | Description
-- | -- | -- | --
NotificationIcon | String | "BS_Event_Logo/Logo/BS_Patrol_Noti.paa" | Path to the icon displayed in the notification popup. Uses DayZ's .paa texture format.
NotificationTitleKey | String | "#STR_BS_Heli_Title" | The title text of the notification. Can be a localization string key (prefixed with #) or plain text.
EnableSpawnNotification | Boolean | 1 | Show a notification to all players when the helicopter spawns.
SpawnNotificationKey | String | "#STR_BS_Heli_Spawn_Alert" | The message body when the helicopter spawns.
EnableCrashNotification | Boolean | 1 | Show a notification to all players when the helicopter crashes.
CrashNotificationKey | String | "#STR_BS_Heli_Crash_Alert" | The message body when the helicopter crashes.
EnableDespawnNotification | Boolean | 1 | Show a notification to all players when the wreck despawns.
DespawnNotificationKey | String | "#STR_BS_Heli_Despawn_Alert" | The message body when the wreck is removed.


<p><strong>Example — Powerful focused spotlight:</strong></p>
<pre><code class="language-json">"SearchLightSettings": {
    "Brightness": 60.0,
    "Radius": 800.0,
    "ConeAngle": 30.0
}
</code></pre>
<p><strong>Example — Subtle ambient glow:</strong></p>
<pre><code class="language-json">"SearchLightSettings": {
    "Brightness": 15.0,
    "Radius": 200.0,
    "ConeAngle": 60.0
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wreck &amp; Loot System</h1>
<p>This page covers the <code>WreckSettings</code>, <code>LootCategories</code>, and <code>LootCrates</code> blocks. Together, they control what happens after the helicopter crashes: the wreck object, how many crates spawn, what loot is inside them, and how to integrate with LBMaster for advanced loot presets.</p>
<hr>
<h2>Wreck Settings</h2>
<pre><code class="language-json">"WreckSettings": {
    "WreckClassName": "BS_AH64D_Crashed",
    "CrateCount": 5,
    "CrateClassNames": [
        "BS_Military_Flat",
        "BS_Military_Medium"
    ],
    "CrateSpawnRadiusMin": 4.0,
    "CrateSpawnRadiusMax": 7.0
}
</code></pre>

Option | Type | Default | Description
-- | -- | -- | --
WreckClassName | String | "BS_AH64D_Crashed" | The class name of the wreck object that replaces the helicopter after the crash. Leave as default unless using a custom model.
CrateCount | Integer | 5 | Number of loot crates to spawn around the wreck. Minimum: 1, Maximum: 20.
CrateClassNames | Array of Strings | ["BS_Military_Flat", "BS_Military_Medium"] | Pool of crate class names. When a crate is spawned without a specific assignment (see LootCrates below), a random type is chosen from this pool.
CrateSpawnRadiusMin | Float (meters) | 4.0 | Minimum distance from the wreck center where crates can spawn.
CrateSpawnRadiusMax | Float (meters) | 7.0 | Maximum distance from the wreck center. Crates spawn randomly within this ring.


<blockquote>
<p><strong>Important:</strong> If you have <code>CrateCount: 5</code> but only 3 entries in <code>LootCrates</code>, crates 4 and 5 will use a random type from <code>CrateClassNames</code> and <strong>will not receive any loot</strong> from the built-in system. Always make sure <code>LootCrates</code> has at least as many entries as <code>CrateCount</code>.</p>
</blockquote>
<hr>
<h2>LBMaster Integration</h2>
<p>If you use the <strong>LBMaster</strong> loot mod, you can use its preset system instead of (or alongside) the built-in loot system.</p>
<h3>How It Works</h3>
<ol>
<li>Set <code>LBPresetName</code> in a crate entry to the name of your LBMaster preset.</li>
<li>If LBMaster is installed (<code>#ifdef LBmaster_Rework</code>) and the preset is found, it is used to fill the crate.</li>
<li>If LBMaster is <strong>not</strong> installed, or the preset is not found, the system falls back to the built-in <code>Presets</code> array.</li>
</ol>
<pre><code class="language-json">{
    "ClassName": "BS_Military_Flat",
    "LBPresetName": "LBMaster_Military_Tier4",
    "Presets": ["Weapons", "Ammo"]
}
</code></pre>
<p>In this example:</p>
<ul>
<li><strong>With LBMaster:</strong> The crate is filled using the <code>LBMaster_Military_Tier4</code> preset.</li>
<li><strong>Without LBMaster:</strong> The crate gets items from the <code>Weapons</code> and <code>Ammo</code> categories.</li>
</ul>
<blockquote>
<p><strong>Tip:</strong> Always define both <code>LBPresetName</code> and <code>Presets</code> as a fallback. This ensures your server works correctly even if LBMaster is temporarily removed or a preset name changes.</p>
</blockquote>
<hr>
<h2>Complete Loot Example</h2>
<p>Here's a full working example with 3 themed crates:</p>
<pre><code class="language-json">"LootCategories": {
    "HighTierWeapons": {
        "Min": 1,
        "Max": 2,
        "Items": [
            {
                "LootClass": "M4A1",
                "LootAttachments": ["Mag_STANAG_30Rnd", "M4_RISHndgrd", "M68Optic"],
                "SpawnChance": 1.0
            },
            {
                "LootClass": "VSS",
                "LootAttachments": ["Mag_VSS_10Rnd"],
                "SpawnChance": 0.3
            },
            {
                "LootClass": "SVD",
                "LootAttachments": ["Mag_SVD_10Rnd", "PSO1Optic"],
                "SpawnChance": 0.4
            }
        ]
    },
    "MilitaryAmmo": {
        "Min": 4,
        "Max": 8,
        "Items": [
            { "LootClass": "AmmoBox_556x45_20Rnd", "LootAttachments": [], "SpawnChance": 1.0 },
            { "LootClass": "AmmoBox_762x54_20Rnd", "LootAttachments": [], "SpawnChance": 1.0 },
            { "LootClass": "Mag_STANAG_60Rnd", "LootAttachments": [], "SpawnChance": 0.5 },
            { "LootClass": "M67Grenade", "LootAttachments": [], "SpawnChance": 0.6 }
        ]
    },
    "SurvivalGear": {
        "Min": 2,
        "Max": 4,
        "Items": [
            { "LootClass": "NVGoggles", "LootAttachments": [], "SpawnChance": 0.25 },
            { "LootClass": "PlateCarrierVest", "LootAttachments": [], "SpawnChance": 0.5 },
            { "LootClass": "Rangefinder", "LootAttachments": [], "SpawnChance": 0.7 },
            { "LootClass": "Mich2001Helmet", "LootAttachments": [], "SpawnChance": 1.0 }
        ]
    }
},
"LootCrates": [
    { "ClassName": "BS_Military_Flat", "LBPresetName": "", "Presets": ["HighTierWeapons", "MilitaryAmmo"] },
    { "ClassName": "BS_Military_Medium", "LBPresetName": "", "Presets": ["SurvivalGear"] },
    { "ClassName": "BS_Military_Flat", "LBPresetName": "", "Presets": ["MilitaryAmmo", "SurvivalGear"] }
],
"WreckSettings": {
    "CrateCount": 3
}
</code></pre>
<p>This creates:</p>
<ul>
<li><strong>Crate 1:</strong> 1–2 high-tier weapons + 4–8 ammo items</li>
<li><strong>Crate 2:</strong> 2–4 survival gear items (NVGs, plate carriers, etc.)</li>
<li><strong>Crate 3:</strong> 4–8 ammo items + 2–4 survival gear items</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
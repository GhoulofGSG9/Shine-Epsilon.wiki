** Overview
This Plugin allows you to force set spawns for a given map.

To have a look at the exact spawn variant possible at each map with this plugin look into the [mods map folder](https://github.com/BrightPaul/ShineExtraPlugins/tree/master/maps). 

Each text file contains the given spawnpoint table for the map it is named after.

** Default Config
The default config looks something like this:

#+BEGIN_EXAMPLE
{
    "Maps": {
        "ns2_veil": false,
        "ns2_nsl_mineshaft": true,
        "ns2_docking": true,
        "ns2_nsl_eclipse": true,
        "ns2_mineshaft": true,
        "ns2_descent": true,
        "ns2_summit": true,
        "ns2_nsl_summit": true,
        "ns2_eclipse": true,
        "ns2_nsl_veil": false,
        "ns2_nsl_docking": true,
        "ns2_nsl_descent": true,
        "ns2_nsl_biodome": true,
        "ns2_biodome": true
    }
}
#+END_EXAMPLE

The file should be called "crossspawns.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

** Config Options
|Option|Description|
|------+-----------|
|Maps|This is a list of maps which the plugin supports atm. To diable a given map change its entry in the list to true or false.|

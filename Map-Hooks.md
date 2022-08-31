# [![HuskHomes banner](https://raw.githubusercontent.com/WiIIiam278/HuskHomes2/master/images/banner-graphic.png)](https://github.com/WiIIiam278/HuskHomes2)
# Map Hooks
HuskHomes supports displaying homes and warps as markers on server mapping plugins. Currently, only [Dynmap](https://github.com/webbukkit/dynmap) and [BlueMap](https://github.com/BlueMap-Minecraft/BlueMap) are supported. 

Pl3xMap/SquareMap and the wake of forks left after the original plugin was discontinued are unsupported due to lack of a consistent API for them at the moment. Support for [Pl3xMap v2](https://github.com/BillyGalbreath/Pl3xMap/) is planned for when that API matures.

To enable support for map hooks, edit your config.yml file under the `map_hook` section so that `enabled` is `true` and ensure that `map_plugin` is set to your supported map plugin of choice. You can additionally customise whether to show public homes, warps or both on the map.

## Dynmap
[![Dynmap markers screenshot](https://raw.githubusercontent.com/WiIIiam278/HuskHomes2/master/images/dynmap-hook.png)](#)
To enable Dynmap support, ensure `map_plugin` is set to `DYNMAP` and that the `map_hook` is enabled in config.yml. Then, restart your server and your map will be populated with HuskHomes' markers. 

Click on the markers to view information about them.

## BlueMap
[![Dynmap markers screenshot](https://raw.githubusercontent.com/WiIIiam278/HuskHomes2/master/images/bluemap-hook.png)](#)
To enable BlueMap support, ensure `map_plugin` is set to `BLUEMAP` and that the `map_hook` is enabled in config.yml. Then, restart your server and your map will be populated with HuskHomes' markers.
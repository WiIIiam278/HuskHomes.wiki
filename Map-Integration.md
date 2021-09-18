HuskHomes has optional support for integrating with popular server web map plugins. The following map plugins are supported:
* 🗺️ [Dynmap](https://github.com/webbukkit/dynmap) 
* 💙 [BlueMap](https://www.spigotmc.org/resources/bluemap.83557/)
* ⚡️ [Pl3xMap](https://github.com/pl3xgaming/Pl3xMap)

If enabled, HuskHomes will add markers to your map showing the location of public homes and warps all over your server! You can then click on them to bring up information about the home/warp and a description. This can be great to allow players to plan their next journey and help identify locations on your server world.

## Setup
1. Make sure you have one of the supported map plugins installed on your server and that it is running the latest version.
2. Turn off your server and navigate to `plugins/HuskHomes/config.yml`
3. Scroll down until you find the `map_integration` setting in config.
4. Under `map_integration`, make sure `enabled:` is set to `true`
5. Also under `map_integration`, ensure `plugin:` is set to one of the supported plugins:
   * `'dynmap'` for 🗺️ [Dynmap](https://github.com/webbukkit/dynmap) 
   * `'BlueMap'` for 💙 [BlueMap](https://www.spigotmc.org/resources/bluemap.83557/)
   * `'pl3xmap'` for ⚡️ [Pl3xMap](https://github.com/pl3xgaming/Pl3xMap)
6. Start your server and it will populate your map with markers wherever there are public homes or warps.

## Advanced options
### Toggle controls for Public Homes / Warps
Through the use of the following settings, you can enable/disable the display of public homes and warps on the map if you would prefer for only one or the other to appear.
```yml
map_integration:
    markers:
      public_homes:
        show: true/false
    [...]
    warps:
        show: true/false
```

### Changing the marker set names
If you'd like, you can change the name of the toggle-able marker set that appears on the map to something different, through the use of the following settings:
```yml
map_integration:
    markers:
      public_homes:
        set_name: 'Public Homes'
    [...]
    warps:
        set_name: 'Warps'
```

### Changing the marker icons
You can replace the HuskHomes default marker icons that display on the map by navigating to /plugins/HuskHomes/marker-icons and replacing the marker icons in there with your own .png images. Marker icons should be 32x32 pixels.

> ℹ️ Note: Depending on your map's settings, you may have to delete the marker icons cached by the map plugin. For instance, with Dynmap, by locating the markers directory in the web tiles folder in /plugin/dynmap/ and replacing the files in there with your custom ones.
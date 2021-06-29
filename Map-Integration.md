HuskHomes has optional support for integrating with popular server web map plugins. The following map plugins are supported:
* 🗺️ [Dynmap](https://github.com/webbukkit/dynmap) 
* 💙 [BlueMap](https://www.spigotmc.org/resources/bluemap.83557/)

If enabled, HuskHomes will add markers to your map showing the location of public homes and warps all over your server! You can then click on them to bring up information about the home/warp and a description. This can be great to allow players to plan their next journey and help identify locations on your server world.

## Setup
1. Make sure you have one of the supported map plugins installed on your server and that it is running the latest version.
2. Turn off your server and navigate to `plugins/HuskHomes/config.yml`
3. Scroll down until you find the `map_integration` setting in config.
4. Under `map_integration`, make sure `enabled:` is set to `true`
5. Also under `map_integration`, ensure `plugin:` is set to one of the supported plugins:
   * `'dynmap'` for 🗺️ [Dynmap](https://github.com/webbukkit/dynmap) 
   * `'BlueMap'` for 💙 [BlueMap](https://www.spigotmc.org/resources/bluemap.83557/)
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

### Changing the marker icons (Dynmap only)
> ⚠️ This only applies for 🗺️ [Dynmap](https://github.com/webbukkit/dynmap) users

If you are using Dynmap and would like to customise the marker icon that appears for public homes or warps, you can do so by changing the following settings to one of the marker icons provided by Dynmap. See below for a list of the different marker options.
```yml
map_integration:
    markers:
      public_homes:
        icon_id: 'house'
    [...]
    warps:
        icon_id: 'sign'
```
[<img src="https://camo.githubusercontent.com/564f8e6e4f240bcb3dd14876b4de0ccf5535fc3117e7160924c46eeb895152bf/687474703a2f2f6d696b657072696d6d2e636f6d2f696d616765732f4d61726b6572732e706e67" width="500" />](https://github.com/webbukkit/dynmap/wiki/Using-markers#marker-icons)
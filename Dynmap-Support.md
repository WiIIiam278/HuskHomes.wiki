# Dynmap Integration
HuskHomes has optional support for integrating with the [Dynmap](https://github.com/webbukkit/dynmap) plugin on your server. 

If enabled, HuskHomes will add markers to your Dynmap showing the location of public homes and warps all across your server! You can even click on them to bring up information about the home/warp and a description.
This can be a very nice feature as it allow your players to see where stuff is on your world and allow them to plan their next journey.

## Enabling Dynmap integration
> ⚠️ **Warning:** Ensure you have installed the [latest version of Dynmap](https://www.spigotmc.org/resources/dynmap.274/)!
1. Navigate to `plugins/HuskHomes/config.yml`
2. Scroll down to near the bottom of the config and change `enabled:` under `dynmap_integration:` to `true`.
3. Restart the server

## Advanced Dynmap Configuration
### Toggle controls for Public Homes / Warps
Through the use of the following settings, you can enable/disable the display of public homes and warps on the Dynmap, if you'd prefer for only one or the other to appear.
```yml
dynmap_integration:
    markers:
      public_homes:
        show: true/false
    [...]
    warps:
        show: true/false
```

### Changing the marker set names
If you'd like, you can change the name of the toggleable marker set that appears on the Dynmap to something different, through the use of the following settings:
```yml
dynmap_integration:
    markers:
      public_homes:
        set_name: 'Public Homes'
    [...]
    warps:
        set_name: 'Warps'
```

### Changing the marker icons
If you'd like to customise the marker icon that appears for public homes or warps, you can do so by changing the following settings to one of the marker icons provided by Dynmap. See below for a list of the different marker options.
```yml
dynmap_integration:
    markers:
      public_homes:
        icon_id: 'house'
    [...]
    warps:
        icon_id: 'sign'
```
[<img src="https://camo.githubusercontent.com/564f8e6e4f240bcb3dd14876b4de0ccf5535fc3117e7160924c46eeb895152bf/687474703a2f2f6d696b657072696d6d2e636f6d2f696d616765732f4d61726b6572732e706e67" width="500" />](https://github.com/webbukkit/dynmap/wiki/Using-markers#marker-icons)


## Notes
Since some plugins like Dynmap-GriefPrevention can be pretty bad on server performance, a couple notes on how that is handled on HuskHomes:
* The Dynmap markers will update when the server restarts or a public home is created.
* The Dynmap markers will be removed when they are privatized or deleted, or on a server restart.

This means that editing a home will not update the marker; they will only update when a public home is made, removed or on a server restart. This should mean performance remains stable without having to refresh everything every X minutes.

See also: [Dynmap-API](https://github.com/webbukkit/dynmap/wiki/Dynmap-API)
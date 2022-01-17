HuskHomes has a large number of permissions for all of the commands and administration functions. The 🖥️ [[Commands]] table also has all the commands' associated permissions next to it.

## Permission Node table
Node | Details
------------ | ------------ 
`huskhomes.*` | Grants access to all HuskHomes permissions
`huskhomes.basic` | Grants basic permissions for regular players; good for a Survival server
`huskhomes.commands` | Grants access to all command permissions in the plugin.
`huskhomes.bypass_timers` | Allows you to bypass the teleport warmup timer and rtp cooldown timer
`huskhomes.home` | Allows you to teleport to a home
`huskhomes.sethome` | Allows you to set homes
`huskhomes.delhome` | Allows you to delete homes
`huskhomes.delhome.all` | Allows you to delete all of your homes with one command
`huskhomes.publichome` | Allows you to teleport to public homes
`huskhomes.edithome` | Allows you to edit homes (such as rename, change description, etc)
`huskhomes.warp` | Allows you to teleport to a warp
`huskhomes.setwarp` | Allows you to set warps
`huskhomes.delwarp` | Allows you to delete warps
`huskhomes.delwarp.all` | Allows you to delete all warps with one command
`huskhomes.editwarp` | Allows you to edit warps (such as rename, change description, etc)
`huskhomes.back` | Allows you to return to your previous position with /back
`huskhomes.back.death` | Allows you to return to where you died with /back
`huskhomes.tpall` | Allows you to teleport everyone to your location with /tpall
`huskhomes.tpaall` | Allows you to request everyone to teleport to your location with /tpaall
`huskhomes.rtp` | Allows you to use the /rtp command (command must be enabled in config too)
`huskhomes.rtp.bypass_cooldown` | Lets you bypass the /rtp cooldown timer (command must be enabled in config too)
`huskhomes.about` | Lets you view plugin information with /huskhomes about
`huskhomes.reload` | Allows you to reload the config files through /huskhomes reload
`huskhomes.version_checker` | Lets you see a message when you join telling you if the plugin is up to date, and lets you access /huskhomes update to do the same.
`huskhomes.tp` | Allows you to force teleport to someone and allows you to teleport to a specific location (x/y/z)
`huskhomes.tphere` | Allows you to force teleport someone to your position
`huskhomes.tpa` | Allows you to request to teleport to someone
`huskhomes.tpahere` | Allows you to request someone to teleport to you
`huskhomes.tpaccept` | Allows you to accept a teleport request
`huskhomes.tpdeny` | Allows you to decline a teleport request
`huskhomes.tpignore` | Allows you to toggle ignoring or listening to teleport requests
`huskhomes.tpoffline` | Allows you to teleport to where an offline player last logged off from
`huskhomes.spawn` | Allows you to use the /spawn command (command must be enabled in config too)
`huskhomes.spawn.set` | Allows you to set the location of the /spawn command with /setspawn
`huskhomes.edithome.public` | Allows you to edit a home and then make it public.

## Controlling Max Sethomes & Free Sethomes via Permissions
Using the following permission nodes...
* `huskhomes.free_sethomes.<number>`
* `huskhomes.max_sethomes.<number>`

...it is possible to control per group/user how many sethomes they can make, and for servers using HuskHomes' economy features, how many home slots they get for free when joining.

## Restricting warps behind permissions
It's possible to restrict the usage of warps using permissions, meaning players need permission to use warps. [Click here for how to do this](https://github.com/WiIIiam278/HuskHomes2/wiki/Permission-restricted-Warps).

## Restricting Sethome in GriefPrevention claims
If you run GriefPrevention and you would like to restrict people setting homes within other player's claims unless they have access trust, you can do this through the GriefPrevention configuration file.
1. Navigate to `plugins/GriefPreventionData/config.yml`
2. Change `CommandsRequiringAccessTrust:` to `/sethome;/edithome`
    * NB: This will restrict players from editing homes altogether within other people's claims; this is so they can't get around not being able to set home by simply updating the home location while within a claim with /edithome <home> relocate.
3. Save and restart the server or type `/gpreload` in game or in the console.
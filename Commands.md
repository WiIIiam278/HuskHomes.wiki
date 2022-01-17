HuskHomes has a large amount of commands. See below for a table detailing all of them, and at the bottom of the page a list of useful command aliases.

## Commands Table
Command | Usage | Description | Permission
------------ | ------------ | ------------- | -------------
/home | `/home <name>` | Return to a home | `huskhomes.home`
/sethome | `/sethome <name>` | Set a new home | `huskhomes.sethome`
/delhome | `/delhome <name/all>` | Delete a home | `huskhomes.delhome`<br >`huskhomes.delhome.all`
/edithome | `/edithome <home> rename <text>`<br/>`/edithome <home> description <text>`<br/>`/edithome location`<br/>`/edithome <public/private>`| Edit home name/description, update location, toggle privacy|  `huskhomes.edithome`<br >`huskhomes.edithome.public` (to allow making a public home)
/warp| `/warp <name>` | Teleport to a warp | `huskhomes.warp` (See **Note 1**)
/setwarp | `/setwarp <name>` | Set a new warp | `huskhomes.setwarp`
/delwarp | `/delwarp <name/all>` | Delete a warp | `huskhomes.delwarp`<br >`huskhomes.delwarp.all`
/editwarp | `/editwarp <warp> rename <text>`<br/>`/editwarp <warp> description <text>`<br/>`/editwarp location`| Edit warp name/description & update location|  `huskhomes.editwarp`
/publichome | `/publichome <owner_name.home_name>` | Teleport to a public home | `huskhomes.publichome`
/homelist | `/homelist [player] [page no.]` | List your homes | `huskhomes.home`
/publichomelist | `/publichomelist [page no.]` | List all public homes | `huskhomes.publichome`
/back | `/back` | Return to your previous position | `huskhomes.back`<br >`huskhomes.back.death` (to allow /back from where you died)
/tp | `/tp <player>`<br/>`/tp <x> <y> <z> [world] [server]` | Teleport to a player or a location | `huskhomes.tp`
/tphere | `/tphere <player>` | Teleport another player to you | `huskhomes.tphere`
/tpa | `/tpa <player>` | Request teleport another player | `huskhomes.tpa`
/tpahere | `/tpahere <player>` | Request teleport another player to you | `huskhomes.tpahere`
/tpaccept | `/tpaccept` | Accept a teleport request | `huskhomes.tpaccept`
/tpdeny | `/tpdeny` | Deny a teleport request | `huskhomes.tpdeny`
/tpignore | `/tpignore` | Toggle ignoring or listening to tp requests | `huskhomes.tpignore`
/tpoffline | `/tpoffline <player>` | Teleport to where a player logged out | `huskhomes.tpoffline`
/spawn | `/spawn` | Teleport to spawn | `huskhomes.spawn`
/setspawn | `/setspawn` | Update the location of spawn | `huskhomes.spawn.set`
/rtp | `/rtp` | Randomly teleport to the wild | `huskhomes.rtp`
/tpall | `/tpall` | Teleport every player to your position | `huskhomes.tpall`
/tpaall | `/tpaall` | Request teleport every player to you | `huskhomes.tpaall`
/huskhomes | `/huskhomes <about/update/reload>` | View plugin info, check for updates, reload config | `huskhomes.about`<br >`huskhomes.version_checker`<br >`huskhomes.reload`

### Admin viewing other players homes
Administrators can view and edit other player's homes if they have these special permission nodes
* /home <username.home name>; /homelist [username] [page number]: `huskhomes.home.other`
* /delhome <username.home name>: `huskhomes.delhome.other`
* /edithome <username.home name>: `huskhomes.edithome.other`

**Note 1**: It's possible to restrict the usage of warps using permissions, meaning players need a permission (`huskhomes.warp.<warp_name>`) to use warps. [Click here for how to do this](https://github.com/WiIIiam278/HuskHomes2/wiki/Permission-restricted-Warps).

## Console commands
Commands are player-only with some exceptions:
* `/huskhomes` along with the migrator can be run from console
* `/warp` and `/phome` can be run by console:
   * `/warp <warp> <player>` to instantly force-teleport a player to a warp.
   * `/phome <owner_name.home_name>` <player> to instantly force-teleport a player to a home.

## Aliases
> ⚠️ Tip: You can create your own custom aliases in the Commands.yml file provided by Spigot!
* `/homelist`: /homes, /listhomes
* `/warplist`: /listwarps
* `/publichomelist`: /phomes, /phomelist, /listphomes, /listpublichomes
* `/publichome`: /phome
* `/tp`: /tpo
* `/tphere` /tpohere
* `/tpa`: /tprequest, /tpask
* `/tpahere`: /tphererequest, /tpaskhere
* `/tpaccept`: /tpyes
* `/tpdeny`: /tpno
* `/tpignore`: /tpaignore, /ignoretprequests
* `/tpall`: /tphereall, /tpallhere
* `/tpaall`: /tprequestall, /tpahereall, /tpaallhere
* `/rtp`: /wild, /randomtp, /randomteleport
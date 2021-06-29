# Migration from EssentialsX
HuskHomes supports migration from the EssentialsX plugin through a console command. The migrator will migrate all player set homes, warps and the /spawn position.

## Guide
> :warning: This guide requires that you have EssentialsX installed with some data present in either the /Essentials/userdata or /Essentials/warps folders (or both)
1. Install and Setup HuskHomes on your server(s).
2. Turn off the server.
3. Delete EssentialsX.jar
4. Start the server and ensure HuskHomes is enabled and working
5. **In console**, type `huskhomes migrate essentialsx`
6. The migrator will begin migrating all data from the `plugins/Essentials/userdata` folder, followed by all the warps from `plugins/Essentials/warps` and then the spawn position from `plugins/Essentials/spawn.yml`.
7. Once the migrator has finished, ensure that it worked correctly by teleporting to a home or warp.
8. Once you have verified the data has transferred properly, you should restart the server
9. _(Optional)_ You can now safely delete the EssentialsX Homes data.
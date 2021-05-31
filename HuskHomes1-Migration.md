> ⚠️ As of HuskHomes 2.5, the legacy migration function has been removed. To upgrade from HuskHomes versions 1.5.x to the latest version, please use HuskHomes 2.4.1 and then upgrade again to 2.5!

HuskHomes2 versions 2.0 - 2.4.1 will automatically migrate data from HuskHomes1 (versions 1.5.x) on startup. To upgrade, simply drag and drop the HuskHomes2 (versions 2.0-2.4.1) jar and delete the old HuskHomes 1 jar and it will migrate all your settings, homes and public homes over to the new format.

As HuskHomes2 uses a different database layout from HuskHomes 1.5.x, it will generate new tables for you on startup:
```yaml
player_data: 'huskhomes_player_data'
locations_data: 'huskhomes_location_data'
homes_data: 'huskhomes_home_data'
warps_data: 'huskhomes_warp_data'
```
Once HuskHomes has migrated, it will not delete the old tables. However, if you'd like, you can delete them manually by running the appropriate DROP statement.

Additionally, your old configuration and message files will not be deleted. HuskHomes2 will create a new directory inside `/plugins/HuskHomes` called `MigratedData`. You will find `OLD_config.yml` and `OLD_messages.yml` in there, which contain your old data.
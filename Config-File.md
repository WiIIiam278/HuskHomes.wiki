# Config File
This page provides an annotated version of the `config.yml` file that explains what all the configuration options do.
```yml
language: 'en-gb' #The language you want HuskHomes to be in; can be en-gb (English) or zh-tw (Chinese)
data_storage_options:
  storage_type: 'SQLite' #Storage type. Can be SQLite (local .db database file) or mySQL (provided database)
  mysql_credentials: #Credentials for the mySQL database
    host: localhost
    port: 3306
    database: database_name
    username: root
    password: password
  table_names: #Names of the tables to store data on the database. It's recommended you don't touch these.
    player_data: 'huskhomes_player_data'
    locations_data: 'huskhomes_location_data'
    homes_data: 'huskhomes_home_data'
    warps_data: 'huskhomes_warp_data'
general:
  max_sethomes: 10 #The maximum number of set homes each player can make. You can set this per-player or group through assigning the `huskhomes.max_sethomes.<number>` permission node.
  teleport_warmup_time: 5 #How long (in seconds) players have to stand still for before they can teleport. Set to 0 to disable warmup. Can be bypassed by players with the `huskhomes.bypass_timer` permission node.
  teleport_request_expiry_time: 60 #How long (in seconds) before teleport requests sent expire
bungee_options:
  enable_bungee_mode: false #Whether or not to enable Bungee mode for cross-server teleportation
  server_id: 'server' #If using Bungee mode, set this to the name of the server (i.e if the server is called "lobby" in the bungee config, set that here too)
  sounds: #Change the default HuskHomes sounds. See https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html for a list of options.
    teleportation_complete: 'ENTITY_ENDERMAN_TELEPORT'
    teleportation_warmup: 'BLOCK_NOTE_BLOCK_BANJO'
    teleportation_cancelled: 'ENTITY_ITEM_BREAK'
  lists: #Change the number of homes / warps to list per page on /homelist, /phomelist and /warplist
    private_homes_per_page: 10
    public_homes_per_page: 10
    warps_per_page: 10
enable_warp_command: true #Whether or not to enable the /warp command
spawn_command:
  enabled: true #Whether or not to enable the /spawn command
  position: #These values store the location of /spawn on the server. You can set it manually here, but it's recommended to do this in-game through /setspawn
    world:
    x:
    y:
    z:
    yaw:
    pitch:
random_teleport_command:
  enabled: true #Whether or not to enable /rtp
  range: 5000 #Range which players will be randomly teleported from 0, 0.
dynmap_integration:
  enabled: false #Whether or not to enable Dynmap integration (requires Dynmap dependency)
  markers: #Advanced marker settings for the Dynmap integration. See the Dynmap page on this wiki for details in configuring this.
    public_homes:
      show: true 
      set_name: 'Public Homes'
      icon_id: 'house'
    warps:
      show: true
      set_name: 'Warps'
      icon_id: 'sign'
economy_integration:
  enabled: false #Whether or not to enable economy integration (Requires Vault and an economy plugin)
  free_home_slots: 5 #If economy is enabled, how many sethome slots should the player get for free before they have to start paying for them?
  costs:
    additional_home_slot: 100 #How much should be charged to set an additional home (after the player has no more free sethomes)
    make_home_public: 50 #How much should be charged to make a home public
    random_teleport: 20 #How much should be charged to use /rtp
handle_vanished_players: true #Whether or not to check if players are vanished
config_file_version: 2 #An internal value used by the plugin, don't touch it!
```
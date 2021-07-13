# Configuration Guide
This page provides an annotated version of the `config.yml` file that explains what all the configuration options do.

## Config.yml
```yml
#  ------------------------------
# |       HuskHomes Config       |
# |    Developed by William278   |
#  ------------------------------
# Configuration guide: https://github.com/WiIIiam278/HuskHomes2/wiki/Config-File

language: 'en-gb' # The plugin language
check_for_updates: true # Whether to check for plugin updates on startup.
data_storage_options:
  storage_type: 'SQLite' # Type of database to use for storing data; MySQL or SQLite
  mysql_credentials: # If you are using MySQL for your database, put the credentials here
    host: localhost
    port: 3306
    database: HuskHomes
    username: root
    password: pa55w0rd
    params: '?autoReconnect=true&useSSL=false'
  table_names: # Names of the tables to be used in the databases. Do not change unless you need to!
    player_data: 'huskhomes_player_data'
    locations_data: 'huskhomes_location_data'
    homes_data: 'huskhomes_home_data'
    warps_data: 'huskhomes_warp_data'
general:
  max_sethomes: 10 # The maximum number of sethomes a player can make. Can be overridden on a per-player basis with permissions.
  teleport_warmup_time: 5 # How many seconds a player needs to stand still for before teleporting
  teleport_request_expiry_time: 60 # How many seconds tp requests stay before expiring
  allow_unicode_descriptions: true # Whether to allow unicode characters in home and warp descriptions
  sounds: # Sounds that play when certain actions occur.
    teleportation_complete: 'ENTITY_ENDERMAN_TELEPORT'
    teleportation_warmup: 'BLOCK_NOTE_BLOCK_BANJO'
    teleportation_cancelled: 'ENTITY_ITEM_BREAK'
  lists: # How many items should appear per page on warp and home lists
    private_homes_per_page: 10
    public_homes_per_page: 10
    warps_per_page: 10
  help_menu:
    hide_commands_without_permission: true # Whether commands users dont have permissions to use should be hidden on /huskhomes help
    hide_huskhomes_command: false # Whether to hide the /huskhomes command from /huskhomes help
bungee_options:
  enable_bungee_mode: false # Whether to enable Bungee features & cross-server support (requires a MySQL database)
  server_id: 'server' # The name of this server, as defined in BungeeCord's config.yml
  cluster_id: 0 # The ID of this cluster of servers, don't change unless you know what you are doing.
  tab_complete_cross_server:
    enabled: true # Whether to tab complete player names cross-server
    delay: 60 # How often, in seconds, this server should fetch the player list of all the other servers
warp_command:
  enabled: true # Whether to enable the /warp and /setwarp commands
  permission_restrictions:
    require_permission: false # Whether to enable permission-restricted warps, requiring users to have the correct permissions to use warps
    format: 'huskhomes.warp.' # Format of the warp permission node; the default here specifies huskhomes.warp.<warp_name> as the node
    hide_restricted_warps: true # Whether to hide warps players do not have permission to use from the warp list
spawn_command:
  enabled: true # Whether to enable the /spawn and /setspawn commands
  force_teleport_on_login: false # Whether players should always be teleported to spawn when they log in
  bungee_network_spawn:
    enabled: false # Whether to enable having one /spawn position across the network of HuskHomes-enabled servers
    warp_name: 'Spawn' # Name of the warp that is used for /spawn
  position: # Spawn position on this server (It's best to let /setspawn generate this for you).
    world:
    x:
    y:
    z:
    yaw:
    pitch:
random_teleport_command:
  enabled: true # Whether to enable the /rtp command
  cooldown: 30 # How many minutes should players need to wait before using /rtp again?
  range: 5000 # The radius from 0, 0 players will be randomly teleported 
map_integration:
  enabled: false # Whether or not to enable integration with a map plugin
  plugin: 'dynmap' # The plugin to integrate with (Dynmap or BlueMap are supported)
  markers:
    public_homes: # Settings for displaying Public Homes on your server map
      show: true
      set_name: 'Public Homes'
      icon_id: 'house'
    warps: # Settings for displaying Warps on your server map
      show: true
      set_name: 'Warps'
      icon_id: 'sign'
economy_integration:
  enabled: false # Whether to enable integration with your server economy through. Vault
  free_home_slots: 5 # The number of set homes a player gets for free by default before they have to pay for more
  costs:
    additional_home_slot: 100 # After a player has used their free slots, how much it costs to set a home
    make_home_public: 50 # How much it costs to make a home public
    random_teleport: 20 # How much it costs to use the /rtp command
    back: 0 # How much it costs to use the /back command
handle_vanished_players: true # Whether or not to respect vanished players as set by another plugin
config_file_version: 6 # An internal value; do not change this!
```
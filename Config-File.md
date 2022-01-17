# Configuration Guide
This page provides an annotated version of the `config.yml` file that explains what all the configuration options do.

## Config.yml
```yml
#  ------------------------------
# |       HuskHomes Config       |
# |    Developed by William278   |
#  ------------------------------
# Configuration guide: https://github.com/WiIIiam278/HuskHomes2/wiki/Config-File

language: 'en-gb' # Default language file to copy (english by default, see Translate page for more)
check_for_updates: true # Whether to run the update checker on startup
data_storage_options: 
  storage_type: 'SQLite' # Where data should be stored. By default, it's an SQLite flatfile database.
  mysql_credentials: # If you change SQLite to MySQL, put your credentials here. This is required for cross-server.
    host: localhost
    port: 3306
    database: HuskHomes
    username: root
    password: pa55w0rd
    params: '?autoReconnect=true&useSSL=false&zeroDateTimeBehavior=convertToNull'
  connection_pool_options: # HikariCP connection pool options. Don't touch unless you know what you're doing.
    maximum_pool_size: 10
    minimum_idle: 10
    maximum_lifetime: 1800000
    keepalive_time: 0
    connection_timeout: 5000
  table_names: # Table names, in case you want to have multiple huskhomes tables in your database for some reason.
    player_data: 'huskhomes_player_data'
    locations_data: 'huskhomes_location_data'
    homes_data: 'huskhomes_home_data'
    warps_data: 'huskhomes_warp_data'
general:
  max_sethomes: 10 # The maximum number of sethomes a player can make. Can be overridden via Permissions (See Permissions page).
  auto_complete_player_names: true # Not to be confused with TAB completion, this will autocomplete things like /tpa William assuming you mean /tpa William278 when you execute the command.
  home_limit_permission_stacking: false # Whether or not the home limit override permissions should stack if you have multiple of them
  teleport_warmup_time: 5 # How long players need to stand still for before they teleport.
  teleport_warmup_display: ACTION_BAR # Where the warmup countdown will display; ACTION_BAR, TITLE or SUBTITLE
  teleport_request_expiry_time: 60 # How long before pending teleport requests should expire
  allow_unicode_descriptions: true # Whether or not home / warp name descriptions should be allowed to contain UTF-8 characters
  enable_back_command: true # Whether or not the /back command should be enabled
  sounds: # What sounds should play when teleporting
    teleportation_complete: 'ENTITY_ENDERMAN_TELEPORT'
    teleportation_warmup: 'BLOCK_NOTE_BLOCK_BANJO'
    teleportation_cancelled: 'ENTITY_ITEM_BREAK'
  lists: # How many items should be shown on a page in the /homelist, /phomelist and /warplist chat menus
    private_homes_per_page: 10
    public_homes_per_page: 10
    warps_per_page: 10
  help_menu:
    hide_commands_without_permission: true # Whether players shouldn't see commands they can't use in /huskhomes help
    hide_huskhomes_command: false # Whether the /huskhomes command should be hidden in the /huskhomes help menu
bungee_options:
  enable_bungee_mode: false # Whether to enable cross-server teleportation and functionality. Requires MySQL storage type.
  server_id: 'server' # The ID of the server on the network. E.g. If you access this server with /server survival, the ID should be 'survival'
  cluster_id: 0 # ID of this cluster of servers; do not touch unless you know what you're doing - See "Multi-cluster setup" page for more.
  messenger_type: 'pluginmessage' # What type of cross-server communication system to use.
  redis_credentials: # If you change 'pluginmessage' to 'redis', put your Redis server credentials here.
    host: localhost
    port: 6379
    password: ''
  tab_complete_cross_server: # Settings for auto-completing player names in HuskHomes commands cross-server. 
    enabled: true
    delay: 60
warp_command:
  enabled: true # Whether to enable the /warp command
  permission_restrictions:
    require_permission: false # Require permission to visit warps?
    format: 'huskhomes.warp.' # What format should the warp permission be? (default: huskhomes.warp.<warp_name>)
    hide_restricted_warps: true # Whether warps players don't have permission to access should be hidden from the warp list menu
spawn_command:
  enabled: true # Whether to enable the /spawn command
  force_teleport_on_login: false # Whether players should always be teleported to spawn when they join
  bungee_network_spawn:
    enabled: false # Enable this if you want one /spawn location on your Bungee network
    warp_name: 'Spawn' # The name of the /spawn warp to act as the /spawn on your Bungee network
random_teleport_command:
  enabled: true # Whether to enable the /rtp command
  cooldown: 30 # Cooldown, in minutes, before people can use the /rtp command again
  range: 5000 # Range of the /rtp command
map_integration:
  enabled: false # Whether or not to display homes on a compatible map plugin
  plugin: 'dynmap' # Map plugin. Options are 'dynmap', 'bluemap' or 'squaremap'
  markers: # Options for which markers should be shown on the map.
    public_homes:
      show: true
      set_name: 'Public Homes'
    warps:
      show: true
      set_name: 'Warps'
economy_integration:
  enabled: false # Whether to enable economy (Vault) integration
  free_home_slots: 5 # How many homes should players be able to set for free? Can be overridden with permissions.
  costs:
    additional_home_slot: 100 # How much it should cost to set a home after the user has used their free homes.
    make_home_public: 50 # How much it should cost to make a home public
    random_teleport: 20 # How much it should cost to use /rtp
    back: 0 # How much it should cost to use /back
handle_vanished_players: true # Whether players who are vanished should not be able to be teleported/TAB completed/included in tpall and tpaall
config_file_version: 8 # Internal value, do not touch.
```
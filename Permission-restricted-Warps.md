It's possible to restrict warps behind permissions as of HuskHomes versions 2.4+. This means that players will require the pre-requisite permission in order to use the warp, otherwise they will see an error message informing them they do not have permission.

## Setup
1. Navigate to `/plugins/HuskHomes/` and open `config.yml`
2. Scroll down to the `warp_command:` section of the file.
```yml
warp_command:
  enabled: true
  permission_restrictions:
    require_permission: false
    format: 'huskhomes.warp.'
```
3. Change `require_permission:` under `permission_restrictions` to true.
4. Type `/huskhomes reload` in-game or restart the server.
5. Apply permissions to players and groups to grant them access to use certain warps.
    * The default permission node for granting people homes is `huskhomes.warp.<warp_name>`
    * If you'd like, you can change the prefix of the format by modifying the `format` string in config.yml under `permission_restrictions`.
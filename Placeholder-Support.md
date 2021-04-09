HuskHomes supports **placeholders** via the [PlaceholderAPI (PAPI) plugin](https://github.com/PlaceholderAPI/PlaceholderAPI) through a [special expansion](https://github.com/WiIIiam278/HuskHomes-Expansion/).

## Setup
1. Install PAPI and HuskHomes (version 2.3.1+) on your server.
2. Run `/papi ecloud download HuskHomes` to download the HuskHomes expansion.
   * If that doesn't work, download `HuskHomes-Expansion.jar` from the [PlaceholderAPI eCloud](https://api.extendedclip.com/expansions/huskhomes/) and manually place this in your expansions directory under `/plugins/PlaceholderAPI/expansions`.
3. Type `/papi reload` or restart the server
4. You will now be able to make use of the supported placeholders (see below).
   * You can test these in-game with the `/papi bcparse <player> <placeholder>` command.

## Placeholders
Placeholder | Details
------------ | ------------ 
`%huskhomes_homes_set%` | Number of homes that player has set
`%huskhomes_homes_max%` | Maximum number of homes that player can set
`%huskhomes_homes_free%` | Number of homes the player can set for free
`%huskhomes_homes_set_list%` | Comma separated list of the player's homes
`%huskhomes_homes_set_public%` | Number of public homes the player has set
`%huskhomes_homes_set_public_list%` | Comma separated list of the player's public homes
# [![HuskHomes banner](https://raw.githubusercontent.com/WiIIiam278/HuskHomes2/master/images/banner-graphic.png)](https://github.com/WiIIiam278/HuskHomes2)
# PlaceholderAPI support
HuskHomes offers a [PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) expansion, available [via the PAPI eCloud](https://api.extendedclip.com/expansions/huskhomes/), that provides a number of placeholders that return HuskHomes data for players.

You can download the expansion using the `/papi ecloud download huskhomes` command, or by downloading the jar file directly off the eCloud and adding it to your PlaceholderAPI expansions folder.

The HuskHomesPlaceholders expansion is also [available on GitHub](https://github.com/WiIIiam278/HuskHomesPlaceholders).

## List of placeholders
| Placeholder                        | Description                                                         | Example Value       |
|------------------------------------|---------------------------------------------------------------------|---------------------|
| `%huskhomes_homes_count%`          | The number of homes this user has set                               | 3                   |
| `%huskhomes_max_homes%`            | The maximum number of homes this user can set                       | 10                  |
| `%huskhomes_max_public_homes%`     | The number of homes this user can make public                       | 5                   |
| `%huskhomes_free_home_slots%`      | The number of homes this user can make for free&dagger;             | 5                   |
| `%huskhomes_home_slots%`           | The number of additioanl home slots this user has purchased&dagger; | 2                   |
| `%huskhomes_homes_list%`           | A comma-separated list of this user's homes                         | home, castle, tower |
| `%huskhomes_public_homes_count%`   | The number of homes this user has set to public                     | 3                   |
| `%huskhomes_public_homes_list%`    | A comma-separated list of this user's public homes                  | castle, tower       |
| `%huskhomes_ignoring_tp_requests%` | Whether this user is ignoring tp requests                           | true                |

&dagger;Only effective on servers that make use of the [[Economy Hook]].
# Economy Support
HuskHomes supports a number of optional economy features through Vault. This page outlines how to enable and configure Vault/economy integration with the plugin.

## Enabling economy features
You will need:
1. Vault plugin installed on the Spigot server.
2. An economy plugin installed on the Spigot server.

### Economy Setup
To enable economy integration, first turn off your server and make sure your Economy plugin is configured correctly and supports Vault. Now open your HuskHomes **config.yml** file in `/plugins/HuskHomes/`. These five values under `economy_integration` control the economy features provided by the plugin:

```yml
economy_integration:
    enabled: true 
```
Ensure this is set to true to enable economy integration

***

```yml
economy_integration:
    costs:
        make_home_public: 50
```
This accepts a decimal number that sets how much editing a home to make it public costs. Set it to `0.0` to make this free.

***

```yml
economy_integration:
    costs:
        additional_home_slot: 100
```
By default, players start with a certain number of set home slots. This value accepts a decimal number that sets how much it costs for someone to purchase an additional set home. If someone deletes a set home, they won't be charged twice for setting an additional home as the plugin remembers how many slots players have bought.

***

```yml
economy_integration:
    free_home_slots: 5
```
This accepts a positive integer that determines how many free set home slots a player gets when they join. After they have set all of their free homes, they will be able to pay for additional set homes (up to the maximum number of homes set by `max_sethomes:` under `general:`). If set to 0, players will get no free home slots.

***

```yml
economy_integration:
    costs:
        random_teleport: 20
```
This accepts a decimal number that sets how much the /rtp command costs for each use. Set it to `0.0` to make this free.
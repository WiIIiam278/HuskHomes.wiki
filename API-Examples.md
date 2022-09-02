[![HuskHomes banner](https://raw.githubusercontent.com/WiIIiam278/HuskHomes2/master/images/banner-graphic.png)](https://github.com/WiIIiam278/HuskHomes2)
# API Examples (WIP)

HuskHomes provides API for getting `Home`s and `Warp`s, getting `UserData` and information about `User`s, teleporting `OnlineUser`s and letting you provide custom `RandomTeleportEngine`s for extending the /rtp command's functionality.

This is a work-in-progress. If you'd like to help edit this page, give me a ping on Discord (William).

## 1. Creating a class to interface with the API
- Unless your plugin completely relies on HuskHomes, you shouldn't put HuskHomes API calls into your main class, otherwise if HuskHomes is not installed you'll encounter `ClassNotFoundException`s

```java
public class HuskHomesAPIHook {

    public HuskHomesAPIHook() {
        // Ready to do stuff with the API
    }

}
```
## 2. Checking if HuskHomes is present and creating the hook
- Check to make sure the HuskHomes plugin is present before instantiating the API hook class

```java
public class MyPlugin extends JavaPlugin {

    public HuskHomesAPIHook huskHomesAPIHook;

    @Override
    public void onEnable() {
        if (Bukkit.getPluginManager().getPlugin("HuskHomes") != null) {
            this.huskHomesAPIHook = new HuskHomesAPIHook();
        }
    }
}
```

## 3. Getting an instance of the API
- You can now get the API instance by calling `HuskHomesAPI#getInstance()`

```java
import net.william278.huskhomes.api.HuskHomesAPI;

public class HuskHomesAPIHook {

    private final HuskHomesAPI huskHomesAPI;

    public HuskHomesAPIHook() {
        this.huskHomesAPI = HuskHomesAPI.getInstance();
    }

}
```

### 4. Getting a user's homes

```
public class HuskSyncAPIHook {

    private final HuskHomesAPI huskHomesAPI;

    public List<String> getPlayerHome(UUID uuid) {
        huskHomesAPI.adapt
        Player player = Bukkit.getPlayer(uuid);
    }

}
```
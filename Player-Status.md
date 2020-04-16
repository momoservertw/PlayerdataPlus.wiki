Automatically disable the special status of players such as flight mode and creative mode.  
Improves server security and make special states more customizable.  

> How to create a temporary fly for players?
> 1. A flight plugin like [EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/) and [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/).
> 2. Sets [temporary permission](https://github.com/lucko/LuckPerms/wiki/Command-Usage:-Permission#lp-usergroup-usergroup-permission-settemp-node-truefalse-duration-temporary-modifier-context) for players using [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/).  
> 3. Uses [ItemJoin](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) to create a [one-time](https://github.com/RockinChaos/ItemJoin/wiki/Creating-Items#defining-an-items-itemflags) item as a reward.  
***
**Index:**  
- [Fly](#Fly)
- [God](#God)
- [Op](#Op)
- [Gamemode](#Gamemode)
***
## Fly
Checks and disables illegal fly status.
```
Fly:
  Enable: false
  No-Safe-Location:
    Enable: true
    Teleport:
      Enable: true
      Range: 5
      Down-To-Top: true
  Ignore:
    Permissions:
      - cmi.command.fly
    CMI:
      tfly: true
    Residence: true
  Check:
    Schedule:
      Enable: true
      Interval: 100
    Login: true
    Leave: false
    World-Change: false
  Location:
    - world
    - world_nether
    - world_the_end
```
* **Enable** - Enable checking fly status and cancel it if player doesn't have permission or other ignore conditions.
* **No-Safe-Location**
  * **Enable** - Bypass cancel if there don't have safe location on the button of player.
  * **Teleport**
    * **Enable** - Teleport players to save location and cancel their fly status.
    * **Range** - The searching range of blocks.
    * **Down-To-Top** - Checks the down side first.
* **Ignore**
  * **Permissions** - Bypass cancel if players have certain permissions.
  * **[CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)**
    * **tfly** - Bypass cancel if players have CMI tfly time.
  * **[Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/)** - Bypass cancel if player stays in a residence with "fly" flags.
* **Check**
  * **Schedule**
    * **Enable** - Check online players every a specific time.
    * **Interval** - The check interval. (ticks)
  * **Login** - Checks when the players join the server.
  * **Leave** - Checks when the players leave the server.
  * **World-Change** - Checks when the players teleport to another world.
* **Location** - The checking location. More information: [Location](https://github.com/momoservertw/PlayerdataPlus/wiki/Location)
***
## God
Checks and disables illegal god status.  
Need: [CMI](https://www.spigotmc.org/resources/cmi-270-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/)  
```
God:
  Enable: false
  Ignore:
    Permissions:
      - cmi.command.god
    CMI:
      tgod: true
  Auto-Disable:
    Schedule:
      Enable: true
      Interval: 100
    Login: true
    Leave: false
    World-Change: false
  Location:
    - world
    - world_nether
    - world_the_end
```
***
## Op
Checks and disables illegal op status.
```
Op:
  Enable: false
  Ignore:
    Permissions: []
  Auto-Disable:
    Schedule:
      Enable: true
      Interval: 100
    Login: true
    Leave: false
    World-Change: false
  Location:
    - world
    - world_nether
    - world_the_end
```
***
## Gamemode
Checks and disables illegal gamemode.
```
Gamemode:
  Enable: false
  Ignore:
    Survival:
      Enable: false
      Default: "Survival"
      Permissions:
        - cmi.command.gm.survival
    Creative:
      Enable: true
      Default: "Survival"
      Permissions:
        - cmi.command.gm.creative
    Adventure:
      Enable: true
      Permissions:
        - cmi.command.gm.adventure
    Spectator:
      Enable: true
      Default: "Survival"
      Permissions:
        - cmi.command.gm.spectator
  Auto-Disable:
    Schedule:
      Enable: true
      Interval: 100
    Login: true
    Leave: false
    World-Change: false
  Location:
    Survival: []
    Creative: []
    Adventure: []
    Spectator: []
```
* **Ignore**
  * **Survival**
    * **Enable** - Checks and disables illegal survival mode.
    * **Default** - The changing default gamemode if players failed checking.
* **Location**
  * **Survival** - The location of checking survival mode. "[]" means to check all worlds. More information: [Location](https://github.com/momoservertw/PlayerdataPlus/wiki/Location)
***
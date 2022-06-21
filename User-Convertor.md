Convert player data to another one.  
***
**Index:** 
***
**Support Data Types**

Plugin | Data Types  
--- | ---  
[CMI](https://www.spigotmc.org/resources/cmi-298-commands-insane-kits-portals-essentials-economy-mysql-sqlite-much-more.3742/) | Inventory, money, nick, homes  
[PlayerPoints](https://dev.bukkit.org/projects/playerpoints) | Points  
[LuckPerms](https://www.spigotmc.org/resources/luckperms.28140/) | Permissions  
[Residences](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-18.11480/) | Residences  
[MyPet](https://www.spigotmc.org/resources/mypet.12725/) | Pets  

**Configurations**
```
User-Convertor:
  Enable: false
  Groups:
    # CMI features: Money, Nick, Home, Inventory, EnderChest.
    CMI: true
    PlayerPoints: true
    MyPet: true
    MySuite: true
    Residence: true
    LuckPerms: true
```

> Command: /pdp convert \<action\> \<oldName/oldUUID\> \<newName/newUUID\>

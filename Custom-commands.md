To execute custom commands. You can use this option in following features.
* [Clean](https://github.com/momoservertw/PlayerdataPlus/wiki/Clean) - Execute commands when clean a data. 
***
**Index:**  
- [log](#log)
- [/entityplus help](#entityplus-help)
- [/entityplus reload](#entityplus-reload)
***

> Commands can be executed by following types.
> Support [Placeholders](https://github.com/momoservertw/EntityPlus/wiki/Placeholders).
* **log** - sends the message to server's console.  
* **broadcast** - sends the message to all players.  
* **console** - executes the command by server.  

* **op** - executes the player command as operator. It will bypass that command permission.  
* **player** - executes the player command.  
* **chat** - sends chat message from player.  
* **message** - sends message to player.  
* **bungee** - executes BungeeCord command. (need BungeeCord)  
* **switch** sends player to another server. (need BungeeCord)  

### Example
```
Commands:
  - "log: &eLog~"
  - "player: msg %player% msg to %player%."
  - 'console: Say hi! This is a console message.'
  - 'broadcast: hi! This is a broadcast message.'
```
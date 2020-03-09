Clean the old data and improve the server's performance.
> Bypass permission:  
> - playerdataplus.bypass.nick.*  
> - playerdataplus.bypass.nick.length  
> - playerdataplus.bypass.nick.purecolor  
> - playerdataplus.bypass.nick.blacklist
> - ...  
***
**Index:**  
- [Settings](#Settings)
- [Server](#Server)
  -  [1. Logs](#1-Logs)
  -  [2. Playerdata](#2-Playerdata)
  -  [3. Regions](#3-Regions)
***
## Settings
```
Config-Version: 3
Debugging: false
Check-Updates: true

Settings:
  Expiry-Days: 60
  Log: true
  Max-Clean-Per-Data: 10000
  Timeout-Warning: true
  Auto-Clean:
    Enable: false
  Backup:
    Enable: true
    Mode: 'plugin'
    Folder-Name: 'Backup'
    Custom-Path: 'C:\Backup'
    To-Zip: true
```
* **Config-Version** - The version of this configuration. It will automatically generate a new one if this config is out date.
* **Debugging** - If you want to see if the player data is out of date or bypassed, you can turn on the Debug mode.
* **Check-Updates** - Check the plugin updates when server starting and an operator joined the game.
* **Expiry-Days** - The expiration days of the data.
* **Log** - Create a detail log file in plugin folder.
* **Max-Clean-Per-Data** - It will clean up a limited amount of data once and then restart the clean process again. Set "0" to disable this feature.
* **Timeout-Warning** - If your "timeout-time" setting in spigot.yml is too low, it may cause the server to restart in the middle of cleaning. Please set a higher number of seconds based on the number of server players, especially for the first time.
* **Auto-Clean**
  * **Enable** - Automatic clean the old data when the server is starting.
* **Backup**
  * **Enable** - Backup the data in plugin folder, it only support some data types.
  * **Mode** - The backup folder, support: **plugin, custom**
  * **Folder-Name** - The name of the backup folder.
  * **Custom-Path** - Custom the backup path like "C:\Server". You need to set the Backup Mode to "custom".
  * **To-Zip** - Compress the backup folder to zip.
***
## Server
### 1. Logs
```
Logs:
 Enable: false
 Expiry-Days: 90
 Backup: true
```
* **Enable** - The default is true.
* **Expiry-Day** - You can specific the expiry day for each data.
* **Backup** - You can disable the backup feature for each data. The default is true.

***
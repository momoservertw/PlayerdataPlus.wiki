Clean the old data and improve the server's performance.
> Player bypass permission: playerdataplus.bypass.clean
***
**Index:**  
- [Default-Settings](#Default-Settings)
***
## Default-Settings
The default settings if you don't add any custom options.
```
Default-Settings:
  Time: 60
  Auto-Clean:
    Enable: true
    Notify-On-Success: true
  Backup:
    Enable: true
    Mode: 'plugin'
    Custom-Path: '%title%'
    Name: 'yyyy-MM-dd HH-mm-ss'
    To-Zip: true
```
* **Time** - The default expiration days
* **Auto-Clean** - It will automatic purge the old data when the server is starting.
  * **Notify-On-Success** - 
* **Backup** - 
  * **Mode** - The backup folder, support: plugin, custom
  * **Custom-Path** - If you set the Mode to "custom", you can set this option like "C:\%title%"
  * **Name** - 
  * **To-Zip** - 
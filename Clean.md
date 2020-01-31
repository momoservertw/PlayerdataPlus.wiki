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
  Log: true
  Auto-Clean:
    Enable: true
    Notify: true
  Backup:
    Enable: true
    Mode: 'plugin'
    Custom-Path: '%title%'
    Name: 'yyyy-MM-dd HH-mm-ss'
    To-Zip: true
```
* **Time** - The default expiration days
* **Log** - Log the delete action in folder "Log".
* **Auto-Clean** - It will automatic purge the old data when the server is starting.
  * **Notify** - Print the message in the console.
* **Backup** - Backup the data source before deleted it. It only support mode "source" and some [Dependence​](https://github.com/momoservertw/PlayerdataPlus/wiki/Dependence) plugins.
  * **Mode** - The backup folder, support: **plugin, custom**
  * **Custom-Path** - If you set the Mode to "custom", you can set this option like "C:\%title%"
  * **Name** - The name of the backup file.
  * **To-Zip** - Compress the file to zip.
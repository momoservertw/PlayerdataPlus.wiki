<pre><code># Supported placeholders in commands:
#   %player% is replaced with the player name.
#   %uuid% is replaced with the player's uuid.
#
# For example, if you want to delete expire playerdata in special plugin:
# ExamplePlugin:
#   enable: false
#   older-than: 90
#   source:
#   - plugins\ExanplePlugin1\userdata\%uuid%.yml
#
# Using commands to delete the data from database. Very useful in MySQL database.
# ExamplePlugin:
#   enable: false
#   older-than: 90
#   remove-command:
#   - /exampleplugin2 purge %player%

# Don't touch.
config-version: 1

language: 'English'
check-updates: true
log-coloration: true
debug-mode: false

# You can using command /pp remove  to remove the data if you disable the auto-clean.
auto-clean:
  enable: false
  notify-on-success: true

#Player expiration time without login
expire-time: 90

# The permisssion to  bypass the old data purging.
bypass-permission: playerdataplus.bypasspurge

# You can add any plugin if you want.
clean:
  Logs:
    enable: false
    older-than: 30
  Playerdata:
    enable: false
    source:
    - world\playerdata\%uuid%.dat
    - world\stats\%uuid%.json
    - world\Advancements\%uuid%.json
  Authme:
    enable: false
    remove-command:
    - '/authme purgeplayer %player%'
  Essentials:
    enable: false
    source:
    - plugins\Essentials\userdata\%uuid%.yml
  CMI:
    enable: false
    remove-command:
    - '/cmi removeuser %uuid%'
  MySQLPlayerDataBridge:
    enable: false
    remove-command:
    - '/mpdb delete %player%'
  McMMO:
    enable: false
    remove-command:
    - '/mcremove %player%'
  Mycommand:
    enable: false
    remove-command:
    - '/mycmd-playerdata deleteaccount %uuid%'
  SkinsRestorer:
    enable: false
    remove-command:
    - '/sr drop %player%'
  Houses:
    enable: false
    remove-command:
    - '/house delete %player%'
  SuperProtect:
    enable: false
    remove-command:
    - '/protect admin player %Player% delete confirm'
</code></pre>
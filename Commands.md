# Commands

🍓 stratum-watchdog (service)
``` bash
systemctl start|stop|restart stratum-watchdog
```

🍓 stratum, help, shows help page
``` shell
stratum --help #CLI
str --help #DOP, CLI
https://api01.stratum.com/str--help&auth:key #API
```

🍓 stratum, update
``` shell
stratum stratum:update #CLI
str str:u #CLI, DOP
```

🍓 stratum, update from specified website
``` shell
stratum stratum:update --site:github #CLI, update from repo github.com/StratumOS
stratum stratum:update --site:stratumos #CLI, update from official StratumOS site
str str:u --url:https://stratumos.com #CLI, DOP
```
---
🍇 busy4.me, create empty table in default database
``` shell
busy DB --create [table]
```
EXAMPLES
``` shell
busy DB --create fb_groups #create empty table "fb_groups"
busy DB --create fb_groups #create empty table "fb_friends"
busy DB --create all #create all tables
```
---
🍇 busy4.me, search all groups and save in fb_friends table  
needs: logged fb account in browser
``` shell
busy DB --update-data fb_friends --save-my-friends
```
---
🍇 busy4.me, search all friends and save in fb_friends table  
needs: logged fb account in browser
``` shell
busy DB --update-data fb_groups --key key_word
```
EXAMPLES
``` shell
busy DB --update-data fb_groups --key chicago
# scratch and save in table "fb_groups" all groups with word "chicago"
```




| command | place:action | StratumOS | Linux | busy4.me | description |
| --- | ---: | :-: | :---: | :---: | :---:
| stratum | stratum:update | ✅ |  | - | - |
| --- | xterm:htop | ✅ |  | - | - | run and show htop in xterm |
| --- | --- | --- | --- | --- |
| busy | --- | --- | --- | --- |
| --- | DB | --create | --- | --- |
| --- | -''- | --delete | --- | --- |
| --- | --- | --- | --- | --- |
| --- | --- | --- | --- | --- |
| --- | --- | --- | --- | --- |
---  

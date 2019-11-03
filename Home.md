# Stratum OS wiki

1. [Live streaming](https://github.com/StratumOS/StratumOS/wiki/_Home#%EF%B8%8F-live-streaming)
2. [Cron](https://github.com/StratumOS/StratumOS/wiki/_Home#%EF%B8%8F-cron)
3. [Database](https://github.com/StratumOS/StratumOS/wiki/_Home#%EF%B8%8F-database)
4. [Copyrights](https://github.com/StratumOS/StratumOS/wiki/_Home.md#--copyrights)
* Elo
* Kolo

`busy` - command

_syntax:_

`busy "PLACE" --action parameter1 --option2 [parameter2] (...n)`

***

### ⭐️ Live streaming
`busy LIVE start|stop|status`
 * by default, live stream DISPLAY :0 to 1st portal from `user_db.portals` DB table

`busy LIVE start [--socket 'url' -d ':0']`
 * socket = eg.  'rtmp://live-api-s.facebook.com:80/rtmp/109xxx' -d [:display]

`busy LIVE stop`
* stops all live channels and delete from portal

`busy LIVE status`
* show all live channels
***

### ⭐️ Cron
`busy CRON` _or_ `busy CRONTAB`

`busy CRON --disable all`

`busy CRON --disable 'job_command'`
***

### ⭐️ Database
`busy DB --create|--show|--drop|--clear|--delete [table]` 
> examples:\
`busy DB --show fb_groups`
***

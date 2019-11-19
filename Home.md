# 💻 StratumOS Wiki Pages

# [Table of content](#table-of-content)
1. [What is StratumOS](#StratumOS-is)
2. What StratumOS can do?
3. What StratumOS has got?
4. [Main goals](#Main)
5. Installation
6. Setup
7. Genesis  
  7.2. Source
8. Developers guide
 - Basic Syntax
 - Avanced syntax
9. [Copyrights](#Copyrights)
10. Many thanks

[Stratum OS]: http://stratumos.com
[StratumOS]: http://stratumos.com
[website]: http://stratumos.com
[syntax]: http://stratumos.com
[personal assistant]: http://stratumos.com

⭐️
# StratumOS is:
* a special purpose Linux machine (eg. to do some automatic tasks) runs 24/7,
* safe, ie. all sensitive data are encrypted and stored locally,
* safe, behind firewall with default SSL and SSH authentication enabled for internet connection,
* open source under [Apache v.2](https://github.com/StratumOS/StratumOS/blob/master/LICENSE) license,
* controlled via Internet webpage, smartphone and tablet app,
* accessed behind firewall without open ports,
* Plug&Play, designed to be easy to use and get started (ie. runs without complicated setup and installation for standard user),
* deeply configured for developers,
* under development Beta version,

⭐️
# StratumOS can run:
* as Virtual Machine appliance (VMware, VirtualBox, Docker Container etc.),
* as machine on dedicated hardware platform (PC i386, ARM, RaspberryPi, headless hardware eg. router)

⭐️
# StratumOS has:
* own REST API - Representational State Transfer - Application Programming Interface
* virtual or real desktop interface,
* remote CLI - Command Line Interface available locally,
* remote DOP - Developer's Online Platform available on [website]
* easy devop's [syntax],

⭐️
# Main goals
* clean and simple implementation in main Linux distributions eg. Ubuntu, Debian, CentOS, Rasbian
* minimalistic simple code,
* save storage and operating memory usage,
* independent,
* full support for automatic processes
* full support for high standard encrypted internet connection,

```
 ________              ______________             _____________  
|        |            |              |           |             |  
|        |            |              |           |             |  
|  User  | ---------> |   website    | --------> |  StratumOS  |  
|        |            |  /phone App  |           |             |  
|________|            |______________|           |_____________|  
```

```  
```
⭐️
# 5. Installation  
* Download from [website] or clone from github and run _stratum_ file
``` bash
wget stratumos.com/stratum && chmod +x ./stratum && ./stratum --init
```
* Run locally and connect remotely,
* For more detailed information see the wiki,


During installation:  
- script: __install.sh__ (trigger installation process)
  - install _screen_ program
  - create and run _stratum-watchdog_ service
  - create user _admin_ (for admin purpose)
  - download and run _init-0_
  - download and run in screen background _init-1_
  - optionally download and run _init-2_


- script: __init-0__ (remove unnecessary things)
 - create logfile _stratumos.log_
 - remove standard linux packages, vim, manpages etc.
 - create user _busyman_ (executive user)  
 - remove apt _sources.list_ and create with Debian Jessie main
 - tune linux standard functions
 - install ssh-server


- script: __init-1__ ()
 - create user _admin_ (for admin purpose)  

### Deploy the StratumOS
There are a few options for deploying the Stratum OS in your project
1. As Virtual machine at VirtualBox, VMware, Docker or Kubernetes
2. As dedicated microcomputer runs with Linux.
3. As additional instance at existed device with Linux embedded.  
⭐️
# Setup
* Login on website or App,
* For more detailed information see the wiki,

⭐️
# Genesis

Let's suppose you have some regular online tasks to do. For example, checking commercial process, running regular personal process, checking if any specific event has occurred and react with specific action, etc.
In that case you have to login to your device and spend some time to do that tasks. Every day, week, month and so on, and if you have a lot tasks to do , that will take a lot of your time.  
[StratumOS] will help to automate boring stuff and you will spend time for more attractive things from life.
Yes, it is some kind of robot, but in this case, more advanced, more personal and safe to use.
The benefits are unbelievable.
You have time to go on green grass and machine will do everything for you.  
Be free and use your life!  

The machine with Stratum OS installed can be named as "[personal assistant]".
That machine can be technically every electronic device with any operating system installed. At this time only Linux system is supported.

---
[Basic Syntax]: #basic-syntax

⭐️
# Developers guide
- linux bash CLI
  - [Basic Syntax]
  - [Advanced Syntax](advanced-syntax)
  -
- API


Test with some lines...
Space  
 ┌─│┐└┘  
Space U+2000 En Quad  
 ┌─│┐└┘  
Space U+2006 Six-Per-Em Quad  
 ┌  ─│┐└┘  
Horizontal Bar  

| Linux Distribution | Platform | Desktop | CLI | API | DOP |
|---|---|:---:|:---:|:---:|:---:|
| Debian | VM, i686, x64, RISC | ✔️ | ✔️ | ✔️ | ✔️ |
| Ubuntu | VM, i686, x64 | ☑️  | ☑️ | ☑️  | ✔️ |
| Fedora | VM, i686, x64 | ☑️  | ☑️  | ☑️ | ✔️ |
| Raspbian | ARM | ✔️ | ✔️ | ❌ | ✔️ |
| Enigma 2 | ARM, MIPS, Cortex | ☑️  | ☑️  | ❌ | ✔️ |
| DD-WRT | ARM, MIPS | ☑️  | ☑️  | ❌| ✔️ |

✔️ - ready, ☑️ - under development, ❌ - not available  


# Syntax

## Basic syntax

``` sh
stratum [--option:value]... [:place]
```
or alias _"str"_ for _"stratum"_
``` sh
str [--option:value]... [:place]
```
where [_place_](#️⃣-allowed-places) can be an specific system command or environment e.g. crontab, shell, xterminal, web_browser, service etc.  
in other words,
_stratum_ command runs specific [_action_](#️⃣-allowed-actions) in specific [_place_](#️⃣-allowed-places).  

🔣 command _"stratum"_ can use up to 64 [parameters](#️⃣-allowed-parameters) passed to the [_place_](#️⃣-allowed-places)  
🔡 by default, limited allowed [_actions_](#️⃣-allowed-actions) and [_what_](#️⃣-allowed-what-things) things are passed to the [_place_](#️⃣-allowed-places)  
▶️ command _"stratum"_ can be used with just --parameter only, without _place:action:what_ (in this case default _place_, _action_ and _what_ specified in [_stratum.json_](#️⃣-default-parameters-in-stratumjson-file) or [_stratum.conf_](#️⃣-or-stratumconf-file) file will be used.


``` bash
st --path='/path/file' # runs on default place, ie. tty1
#or
st [-p='/path/file']

### EXAMPLES ###
stratum --action=on --path=/path/to/script.sh --time=12:40 :cron # switch cron task at 12:40 every day
stratum --action=disable --path=/path/to/script.sh :cron #disable all crontab task with '/path/script.sh'
stratum --action=off :cron # switch off all, user's cron tasks
stratum --mem=percent # return used memory in percent
stratum --mem=usage # return used memory in percent
stratum --mem=free # return free memory, or st --mem:free (or st -m:free)
stratum --action=create --table='database_01.table1' # create 'table1' in 'database_01' in default\
 database engine
st --action=delete --table='database_01.table1'
st --action=insert --table='database_01.table1' --data="SQL syntax"

st --action=open --url="https://www.stratumos.com" :0 #open default web browser in DISPLAY :0 \
 (or last seen)
st xterm:run:htop
st xterm:clear
st --x:tty1 # reset X server in tty1
st --r:0 # restart all windows in DISPLAY :0
st --status :openbox
st --refresh :tint2

stratum aliases: "st" "str" "sos"
st ...
str ...
sos ...
```
###### [#️⃣](#️⃣-allowed-places) Allowed _places_
``` bash
db #database
cron #crontab
shell #shell
screen #default screen session
browser #default web browser
xterm #default X terminal
term #default terminal
x #X server
tint2 #tint2 bar
```

###### [#️⃣](#️⃣-allowed-actions) Allowed _actions_

``` bash
--action=
on|start|run|open #
off|stop|close #
status #
delete #
create #
modify #
insert #
refresh #
reset #
restart #
reload #
```

###### [#️⃣](#️⃣-allowed-parameters) Allowed _values_ in _option_

```
--time= #e.g. 14:25, default 00:00 UCT
--date #e.g. 25.10.2019, default _now_ UCT
```

###### [#️⃣](#️⃣-default-parameters-in-stratumconf-file) or _.stratum.conf_ file

``` bash
 display=":0"
 db_engine="sqlite3"
 web_browser="chrome"
 terminal="term"
 xterminal="xterm"
 shell="bash"
 python="3.2"
```
⭐️
[🔝 back to top](#table-of-content)

# Advanced syntax

``` sh
stratum [--option=value]... [:place]
```
``` sh
st --action=start :99
# where
# :99 - DISPLAY :99
```
[🔝 back to top](#table-of-content)

[🔝 back to top](#table-of-content)

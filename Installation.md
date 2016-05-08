## Installation
### Installing on Windows
Use the [installer](https://github.com/ImagicalCorp/ImagicalMine/releases/download/1/ImagicalMine-Installer-x86.exe) to install ImagicalMine. You can download the latest phar from [here](http://imagicalcorp.github.io/ImagicalMine/service-download/ImagicalMine.phar).

### Installing on Linux or OS X
Use ```curl``` or ```wget``` to install ImagicalMine using the following command.

```curl -sL http://get.imagicalmine.net | bash```
```wget -q -O - http://get.imagicalmine.net | bash```

Follow the instructions when the installer starts to install ImagicalMine. It will also install the latest version of ImagicalMine.

### Starting for the first time
Now you should be able to start ImagicalMine. The first time it starts with a set-up wizard. If you're on Linux or OS X, this can be disabled by running ```./start.sh --no-wizard```. If you're on Windows, you can skip it later!

```
[*] ImagicalMine set-up wizard
[*] Please select a language:
English => en
EspaÃ±ol => es
ä¸­æ–‡ => zh
PyccÄ¸Ð¸Ð¹ => ru
æ—¥æœ¬èªž => ja
Deutsch => de
í•œêµ­ì–´ => ko
Nederlands => nl
FranÃ§ais => fr
Italiano => it
Melayu => ms
Norsk => no
Svenska => sv
Suomi => fi
TÃ¼rkÃ§e => tr
[?] Language (en):

[*] English has been correctly selected.
Welcome to ImagicalMine!
Before starting setting up your new server you have to accept the license.
ImagicalMine is licensed under the LGPL License,
that you can read opening the LICENSE file on this folder.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Lesser General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

[?] Do you accept the License? (y/N):
```
Do you accept the license?
```
[?] Do you want to skip the set-up wizard? (y/N):
```
You can skip the wizard from here and start the server with the default settings or continue.
```
[*] You are going to set up your server now.
[*] If you don't want to change the default value, just press Enter.
[*] You can edit them later on the server.properties file.
[?] Give a name to your server (Minecraft: PE Server):
[*] Do not change the default port value if this is your first server.
[?] Server port (19132):
[*] The RAM is the maximum amount of memory PocketMine-MP will use. A value of 128-256 MB is recommended
[?] Server RAM in MB (256):
[*] Choose between Creative (1) or Survival (0)
[?] Default Game mode: (0):
[?] Max. online players (20):
[*] The spawn protection disallows placing/breaking blocks in the spawn zone except for OPs
[?] Enable spawn protection? (Y/n):
[*] An OP is the player admin of the server. OPs can run more commands than normal players
[?] OP player name (example, your game name):
[!] You will be able to add an OP user later using /op <player>
[*] The white-list only allows players in it to join.
[?] Do you want to enable the white-list? (y/N):
[!] Query is a protocol used by different tools to get information of your server and players logged in.
[!] If you disable it, you won't be able to use server lists.
[?] Do you want to disable Query? (y/N):
[*] RCON is a protocol to remote connect with the server console using a password.
[?] Do you want to enable RCON? (y/N):
[*] Getting your external IP and internal IP
[!] Your external IP is xxx.xxx.xxx.xxx. You may have to port-forward to your internal IP xxx.xxx.xxx.xxx
[!] Be sure to check it, if you have to forward and you skip that, no external players will be able to join. [Press Enter]
[*] You have finished the set-up wizard correctly
[*] Check the plugin repository to add new features, minigames, or advanced protection to your server
[*] ImagicalMine will now start. Type /help to view the list of available commands.

[Server thread/INFO]: Loading pocketmine.yml...
[Server thread/INFO]: Loading server properties...
[Server thread/INFO]: Selected English (eng) as the base language
[Server thread/INFO]: Starting Minecraft: PE server version v0.14.x alpha
[Server thread/INFO]: Opening server on 0.0.0.0:19132
[Server thread/INFO]: This server is running ImagicalMine version 1.3 "[ELITE]" (API 20.0)
[Server thread/INFO]: ImagicalMine is distributed under the LGPL License
[Server thread/INFO]: Preparing level "world"
[Server thread/INFO]: Starting GS4 status listener
[Server thread/INFO]: Setting query port to 19132
[Server thread/INFO]: Query running on 0.0.0.0:19132
[Server thread/INFO]: Default game type: Survival Mode
[Server thread/INFO]: Done (19.485s)! For help, type "help" or "?"
```
The server should have started now and you should be able to join.
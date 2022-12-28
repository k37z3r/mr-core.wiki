# Welcome to the mr-core wiki!

## What do i need?<br>
altV-Server version >= 13.37<br>
NodeJS<br>
mysql-server (e.g. MariaDB)<br>

## Where can i get a mysql server and what do i need?<br>
The easiest way to get a mysql-server is, you install xampp.<br>
I'm not part of the xampp development team, so please check: https://www.apachefriends.org/

## Where can i get a altV-Server and what do i need?
I'm not part of the altV development team, so please check: https://altv.mp/

## I already have altV, NodeJS and mysql-server, what else do I need?<br>
**if you have plesk at debian-distribution:**<br>
`/opt/plesk/node/18/bin/nmp install axios`<br>
`/opt/plesk/node/18/bin/nmp install discord.js`<br>
`/opt/plesk/node/18/bin/nmp install discord-rpc`<br>
`/opt/plesk/node/18/bin/nmp install dotenv`<br>
`/opt/plesk/node/18/bin/nmp install fs`<br>
`/opt/plesk/node/18/bin/nmp install mysql`<br>
<br>
**if you haven't plesk at debian-distribution:**<br>
`nmp install axios`<br>
`nmp install discord.js`<br>
`nmp install discord-rpc`<br>
`nmp install dotenv`<br>
`nmp install fs`<br>
`nmp install mysql`<br>

## What need to do at mr-core?<br>
**1.**<br>
you need to setup a bot at: https://discord.com/developers/applications<br>
look at https://gfycat.com/ancientpositivebobcat to know what is todo<br>
you need to add redirect at OAuth2/General: `http://127.0.0.1`<br>
at Bot, activate `PRESENCE INTENT` `SERVER MEMBERS INTENT` `MESSAGE CONTENT INTENT`<br>
now, you have to invite your bot to your discord:<br>
click OAuth2-->URL Generator<br>
check at SCOPES: `bot`<br>
check at BOT PERMISSIONS: `Administrator`<br>
copy the URL is generated at bottom<br>
open a new windows or tab and paste&open the url<br>
accept the bot<br>
<br>
**2.**<br>
copy this resoures to your resource-folder<br>
`git clone https://github.com/k37z3r/myroleplay.git`<br>
or<br>
`wget https://github.com/k37z3r/myroleplay/archive/refs/heads/main.zip`<br><br>
open `./mr-functions/config/config.js` and setup every option<br>
**3.**<br>
execute the sql-file<br>
**4.**<br>
login at https://gta-spot.com/ and get secretSID and secretPID<br>
**5.**<br>
open your server.cfg (if you have toml, then open server.toml)<br>
find resources and put into the brackets: `'mr-functions', 'mr-discord', 'mr-phone', 'mr-casino', 'mr-pillbox', 'mr-iplloader', 'mr-dancinginnightclub', 'mr-toplist-updater'`<br>
put at the end of server.cfg: `secretSID: 'irgfsehiurgs'` (here comes your SID in, to get your SID login at https://gta-spot.com)
<br>
## What todo with .env?<br>
setup every settings, save and move it to the root of your altv<br>
## Sometimes i get kicked: "you have to need discord"?<br>
this is due to discord, because sometimes it happens that alt:V is forbidden to connect to discord. Just restart your alt:V-Client, then it works again
<br>
## i,ve an error: Using .cfg files is discouraged, consider using the '--convert-config-format' commandline argument<br>
start your server with argument --convert-config-format<br>
example: `./altv-server --convert-config-format`
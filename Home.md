# Welcome to the myroleplay (mr-core) wiki!

## What do i need?<br>
altV-Server<br>
NodeJS<br>
mysql-server (e.g. MariaDB)<br>

## Where can i get a mysql server and what do i need?<br>
The easiest way to get a mysql-server is, you install xampp.<br>
I'm not part of the xampp development team, so please check: https://www.apachefriends.org/

## Where can i get a altV-Server and what do i need?
<br>I'm not part of the altV development team, so please check: https://altv.mp/

## I already have altV and NodeJS, what else do I need?<br>
`nmp install axios`<br>
`nmp install discord.js`<br>
`nmp install dotenv`<br>
`nmp install fs`<br>
`nmp install mysql`<br>

## What need to do at myroleplay?<br>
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
open your server.cfg<br>
find resources and put into the brackets: `'mr-functions', 'mr-discord', 'mr-phone', 'mr-casino', 'mr-pillbox', 'mr-iplloader', 'mr-dancinginnightclub'`
<br>
## What todo with .env?<br>
setup every settings, save and move it to the root of your altv<br>
## Sometimes i get kicked: "you have to need discord"?<br>
this is due to discord, because sometimes it happens that alt:V is forbidden to connect to discord. Just restart your alt:V-Client, then it works again
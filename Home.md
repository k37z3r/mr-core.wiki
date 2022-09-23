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
`nmp install util`<br>
`nmp install discord.js`<br>
`nmp install fs`<br>
`nmp install dotenv`<br>

## What need to do at mr-discord?<br>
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
copy this resoure in your resource-folder
open `./config/config.js` and setup every option<br>
**3.**<br>
execute the sql-file<br>
**4.**<br>
open your server.cfg and put in: `'mr-discord'`
<br>
## What todo with .env?<br>
setup every settings, save and move it to the root of your altv
# Welcome to the myroleplay (mr-core) wiki!

## What do i need?<br>
altV<br>
NodeJS<br>

## What do i need for altV?
<br>I'm not part of the altV development team, so please check: https://altv.mp/#/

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
**2.**
copy this resoure in your resource-folder
open `./config/config.js` and setup every option<br>
<br>
## What todo with .env?<br>
setup every settings, save and move it to the root of your altv
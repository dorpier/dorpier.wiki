# NOTE
To use this library, you must first copy it from [HERE](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js) and paste it into your inspect element console, on the Discord page. After that, everything will work.

## TOC
Everything important about this lib.
- [First Selfbot](https://github.com/13-05/discord.js-pure/wiki#making-your-first-selfbot)
- [Event Logging](https://github.com/13-05/discord.js-pure/wiki/Functions#event-logging)
- [Stable 'Client' & More Functions](https://github.com/13-05/discord.js-pure/wiki/Functions#stable-functions)
- [Experimental Functions](https://github.com/13-05/discord.js-pure/wiki/Functions#experimental)
- [Discord Clientside-API/Default Module Access](https://github.com/13-05/discord.js-pure/wiki/Functions#discord-module-editing--access)
- [Discord Webpack Docs](https://github.com/13-05/discord.js-pure/wiki/Discord's-Custom-Webpack#discord-webpack-docs)

## Making Your First Selfbot!
Alright, so this is kinda prone to issues do to the fact that I can't seem to keep up a heartbeat connection to Discord's gateway, but if you keep sending commands to the selfbot it'll respond and stay alive. Here's some example code (paste this in the console after pasting [the minified library](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js)):
```js
let token = client.get_token();
var userid = await client.get_userid(token);
let discord = Discord;

client.on_message = function(message, token){
  if (message.author.id == userid){
    if (message.content.trim() == "enable super dark"){
      discord.experimental.amoled_dark_mode.enable();
      client.send_message("enabled super dark mode!", message.channel_id, token);
    }
  }
}

client.run(token);
```
## More Documentation
Check [here](https://github.com/13-05/discord.js-pure/wiki/Functions) for all functions included in this lib and their use cases!
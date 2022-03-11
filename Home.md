# Making Your First Selfbot!
Alright, so this is kinda prone to issues do to the fact that I can't seem to keep up a heartbeat connection to Discord's gateway, but if you keep sending commands to the selfbot it'll respond and stay alive. Here's some example code (paste this in the console after pasting [the minified library](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js)):
```js
let token = client.get_token();
let userid = client.get_userid(token);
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
*know some parts of these docs aren't up to date, if you're not sure how to use the lib just try to learn from the [examples](https://github.com/13-05/discord.js-pure/tree/main/examples).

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
~~Alright, so this is kinda prone to issues do to the fact that I can't seem to keep up a heartbeat connection to Discord's gateway, but if you keep sending commands to the selfbot it'll respond and stay alive. Here's some example code (paste this in the console after pasting [the minified library](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js)):~~

Got heartbeating working with the help of [L](https://github.com/L5050), so, as of Discord.JS-Pure_v2, this is a great way to make use of this lib!
```js
/* required for the selfbot to run */
client.token = await client.get_token();
let token = client.token;
client.user = await client.get_current_user(client.token);


/* actual code now */
let userid = await client.get_userid();
let PREFIX = "?"; // prefixes are recommended

client.on_ready = async function() {
  Discord.Logger.Log(`Selfbot's up and running on ${client.user}! Prefix is ${PREFIX}`);
  window.alert(`Selfbot's up and running on ${client.user}! Prefix is ${PREFIX}`); /* if you don't have the console open */
}

client.on_message = async function(message) {
  if (message.author.id != userid) { return; }

  if (message.content.trim() == `${PREFIX}ping`) { // `.trim()` is required, or else the checking won't be accurately done.
    await client.send_message("pong!", message.channel_id);
  }
}

client.run();
```
## More Documentation
Check [here](https://github.com/13-05/discord.js-pure/wiki/Functions) for all functions included in this lib and their use cases!
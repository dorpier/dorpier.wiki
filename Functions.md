# All Functions Included In Discord.JS-Pure
## Event Logging (enabled by default)
```js
Discord.Logger.enable(); // enables event logging (messy console due to many console.logs)
Discord.Logger.disable(); // disables event logging (slightly cleaner console due to way less console.logs)
```
If you've worked with Discum in python before, you likely know the `log=True` thing you declare when you declare the client variable and token. Well, this is kinda similar, but doesn't log as many events and mainly just logs events initiated by the library/the process of events.

## Stable Functions
```js
client.get_token();
```
gets the current session's token; has two fallbacks if a `localStorage` grab doesnt work, so this function basically always works.
```js
await client.get_userid('tokenhere');
```
gets the userid of a certain token; makes a get request to `...@me...` and returns the token. note that it's an async function due to it being a web request and futures exist and stuff
```js
client.send_message("message ez", CHANNELID, 'token'); // 'token' can be a variable, ex: let token = client.get_token(); client.send_message("owo", CHANNELID, token); etc
```
sends a message in a guild's channel (doesn't work in dms or group messages, currently)
```js
client.delete_message(message_obj, 'token'); // deletes a message, works best in the client.on_message() event so you can say `client.delete_message(message, 'token');` ykyk
```
deletes a message (doesn't work if you don't have sufficient permissions!)
```js
client.run('token', SOCKET_LOGGING=false);
```
the `token` argument is require, the `SOCKET_LOGGING` argument is optional. defaults to false. this function runs the selfbot; make sure to have the below code before you try and run the selfbot so it'll actually respond!
```js
client.on_message = function(message, token) {
  // code here...
}
```
alright, this is a pretty important & weird function. it doesnt look like the others, and it won't. you can call things like `message.content`, though you should run `message.content.trim();` to get accurate message content due to discord whitespacing and such. also, say `message.channel_id` for a channelid. check the [example](https://github.com/13-05/discord.js-pure#example-code) for example usage of this function.

## Experimental
NOTE: to use any of this, you gotta copy the code from [here](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js) and then paste it into your inspect element console. After that, all the stuff should work.


TL;DR: experimental functions are funcs that are either only client-side or don't currently work.


All experimental functions are part of the `Discord.experimental` object. Usage below:
```js
let discord = Discord;
discord.experimental.EXPERIMENTAL_FUNCTION_NAME_HERE.enable(); // to enable
discord.experimental.EXPERIMENTAL_FUNCTION_NAME_HERE.disable(); // to disable!
```
### All Experimental Functions
```js
staff_mode
```
enables staff stuff in settings. credit: https://gist.github.com/MPThLee/3ccb554b9d882abc6313330e38e5dfaa
```js
nsfw_allowed
```
gives access to nsfw channels on an account whose known age is < 18.
```js
amoled_dark_mode
```
enables an amoled dark theme port for pc!
```js
silent_typing
```
stops other users from seeing that you're typing while you type!
```js
disable_discord_tracking
```
stops discord from posting to `/track` and `/science` with your userdata! ofc doesnt disable *all* tracking discord does, but disables whichever ones it uses the most.

## Discord Module Editing & Access
The below function can be used to edit Discord default modules (after you inject the [minified version of this library](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js)!):
```js
Discord.experimental.find_module.BY_WHAT("MODULENAME").MODULEPROPERTY();
```
`BY_WHAT` should be replaced with either `by_props` or `by_display_name`; if one returns undefined, try the other. if both return undefined, the module doesnt exist.
An example:
```js
Discord.experimental.find_module.by_display_name("getToken").getToken(); // discord default module and function to return token, likely used in gateways and such...
```
This function accesses the `getToken` default Discord module by its name and runs the `getToken();` function inside that module. This works for every module, and is how many of the `Discord.experimental` functions work!

## Sending Messages As Clyde...
Alright, so there's a builtin function to do this, *though*, it doesn't let you send Clyde embeds ~~yet~~ and probably never will. So, here's how you can send Clyde messages n stuff.

Sending a normal, "text" message:
```js
Discord.experimental.send_clyde_message("yay im a text-based message weow bro");
```

Sending a message with embeds:
```js
Discord.experimental.find_module.by_display_name('sendBotMessage').sendBotMessage(Discord.experimental.find_module.by_display_name('getLastSelectedChannelId', 'getChannelId').getChannelId(),"",[{"title":"title","description":"description here","color":"11111111111111111111111"}]) // no clue what system discord uses for their colors lmfao, i just typed numbers until i got (based) red.
```

###### soo yea

###### lord i need to document way more webpack modules
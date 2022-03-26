# All Functions Included In Discord.JS-Pure
*see [note](https://github.com/13-05/discord.js-pure/wiki#note)
## Event Logging (enabled by default)
```js
Discord.Logger.enable(); // enables event logging (messy console due to many console.logs)
Discord.Logger.disable(); // disables event logging (slightly cleaner console due to way less console.logs)
```
If you've worked with Discum in python before, you likely know the `log=True` thing you declare when you declare the client variable and token. Well, this is kinda similar, but doesn't log as many events and mainly just logs events initiated by the library/the process of events.

## Stable Functions
```js
await client.get_token();
```
gets the current session's token; has two fallbacks if a `localStorage` grab doesnt work, so this function basically always works.
```js
await client.get_userid();
```
gets the userid (optional argument of token string); makes a get request to `...@me...` and returns the token. note that it's an async function due to it being a web request and futures exist and stuff
```js
client.send_message("message ez", CHANNELID); 
```
sends a message in a guild's channel (doesn't work in dms or group messages, currently. also, if you're sending the message with the on_message event, you can just say message.channel_id for the channelid var)
```js
client.delete_message(message_obj); // deletes a message, works best in the client.on_message() event so you can say `client.delete_message(message);` ykyk
```
deletes a message (doesn't work if you don't have sufficient permissions!)
```js
client.run('token', SOCKET_LOGGING=false);
```
the `token` argument is optional, as well as the `SOCKET_LOGGING` one. the token defaults to your token, and the socket logging to false. this function runs the selfbot; make sure to have the below code before you try and run the selfbot so it'll actually respond! (usually you can just say client.run(); if you have the `client.token` defined as `await client.get_token();`
```js
client.on_message = async function(message) {
  // code here...
}
```
on message event; the code inside the function is ran when a message sends.
```js
client.on_ready = async function() {
  // code here...
}
```
onready event; the code inside the function is ran when the selfbot's ready.

## Experimental
*see [note](https://github.com/13-05/discord.js-pure/wiki#note)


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
enables an amoled dark theme port for pc! (CREDIT: [LuckFire's AmoledCORD](https://github.com/LuckFire/amoled-cord))
```js
silent_typing
```
stops other users from seeing that you're typing while you type!
```js
disable_discord_tracking
```
stops discord from posting to `/track` and `/science` with your userdata! ofc doesnt disable *all* tracking discord does, but disables whichever ones it uses the most.
```js
send_client_side_message
```
sends a discord message that only you can see

## Discord Module Editing & Access
The below function can be used to edit Discord default modules (after you inject the [minified version of this library](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js)!):
```js
Discord.find_module.BY_WHAT("MODULENAME").MODULEPROPERTY();
```
`BY_WHAT` should be replaced with either `by_props` or `by_display_name`; if one returns undefined, try the other. if both return undefined, the module doesnt exist.
An example:
```js
Discord.find_module.by_props("getToken").getToken(); // discord default module and function to return token, likely used in gateways and such...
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
Discord.find_module.by_display_name('sendBotMessage').sendBotMessage(Discord.find_module.by_display_name('getLastSelectedChannelId', 'getChannelId').getChannelId(),"",[{"title":"title","description":"description here","color":"11111111111111111111111"}]) // no clue what system discord uses for their colors lmfao, i just typed numbers until i got (based) red.
```

###### soo yea

###### lord i need to document way more webpack modules
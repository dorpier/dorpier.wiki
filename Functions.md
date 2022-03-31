# All Functions Included in Discord.JS-Pure
*see [note](https://github.com/13-05/discord.js-pure/wiki#note) before trying any of these.

## "Discord" Object
```js
await Discord.load_required_variables();
```
Asynchronous (await-ed) function that loads the `client.token` and `client.user` variables.
```js
Discord.portal.link(HOST_CHANNEL_ID_str, HOOK_CHANNEL_ID_str, WEBHOOK_URL_str, YOUR_TOKEN_str, YOUR_USERID_str);
```
Binds/bridges two Discord channels; if you send messages in the `HOOK_CHANNEL`, they send to the `HOST_CHANNEL`, and messages sent from the `HOST_CHANNEL` are received in the `HOOK_CHANNEL`, using webhooks.

```js
Discord.random(MIN_int, MAX_int);
```
Shorthand for `Math.floor(Math.random() * (max_int - min_int)) + min_int;`; finds a random number in the range of the supplied minimum and maximum.

```js
Discord.get_rand_useragent();
```
Generates a random browser User-Agent; used internally by Discord.JS-Pure's functions.

```js
Discord.sleep(milliseconds);
```
Shorthand program sleep command similar to Python's `time.sleep(ms);`

```js
Discord.Logger.enable();
```
Enables the prebuilt Discord.JS-Pure logger.

```js
Discord.Logger.disable();
```
Disables the prebuilt Discord.JS-Pure logger.

```js
Discord.Logger.Log(MESSAGE_str);
```
Logs a certain message with the prefix `[Discord.JS-Pure] (LOGGER)` (the prefix is red, logged text isn't). Used internally many times to log events in Discord.JS-Pure's prebuilt functions.

```js
Discord.find_module.by_display_name(MODULENAME_str);
```
Finds a Discord webpack module ([hidden disc documentation](https://github.com/13-05/hidden-disc-docs#discords-api-frontend-a-custom-webpack-implementation) for the uninitiated) by its display name. Similar to the BetterDiscord API command to find a module by its display name.

```js
Discord.find_module.by_props(MODULEPROP_str);
```
Finds a Discord webpack module ([hidden disc documentation](https://github.com/13-05/hidden-disc-docs#discords-api-frontend-a-custom-webpack-implementation) for the uninitiated) by its properties. Similar to the BetterDiscord API command to find a module by its properties.

```js
Discord.experimental.send_client_side_message(MESSAGE_str, EMBED_json_optionalparam);
```
Sends a client side message. Similar to Clyde messages, but with you as the author.

```js
Discord.experimental.send_clyde_message(MESSAGE_str);
```
Sends a message through Clyde; only you can see it. Self-explanatory?

```js
Discord.experimental.silent_typing.enable();
```
Makes it so other users can't see the `••• User is typing...` message for you. Blatant clone of BetterDiscord's silent typing plugin.

```js
Discord.experimental.silent_typing.disable();
```
~~Disables the silent typing "plugin."~~ No clue how to make it "disable" since right now it's just an "instead" patch on the typing event, so it just tells you through `Discord.Logger.Log();` that you have to reload to make it go away.

```js
Discord.experimental.staff_mode.enable();
```
Patches Discord's webpack in a way that makes them think you're a dev (client-side patch). Gives access to `Experiments` and stuff.

```js
Discord.experimental.staff_mode.disable();
```
Disables the staff mode patch; now you're just a "regular user."

```js
Discord.experimental.nsfw_allowed.enable();
```
Allows access to NSFW channels on an account whose known age is below eighteen.

```js
Discord.experimental.nsfw_allowed.disable();
```
Disables the access to NSFW channels; now you can't see p*rn.

```js
Discord.experimental.amoled_dark_mode.enable();
```
Injects [LuckFire's AmoledCord](https://github.com/LuckFire/amoled-cord) into the page; now you have ultra dark mode on PC!

```js
Discord.experimental.amoled_dark_mode.disable();
```
~~Disables the amoled dark theme.~~ No clue how to undo CSS injection so it just tells you to reload or whatever.

## "client" Object
```js
await client.get_token();
```
Asynchronous (await-ed) function to grab the current user's token. Has a couple fallbacks so you'll always get the token, regardless of where you are or what's happening with your browser. Used internally by `Discord.load_required_variables();`

```js
await client.get_userid(TOKEN_str_optionalparam);
```
Fetches the UserID of a specific token. If no token is provided, it falls back to the `client.token` variable, which should **always be defined in a selfbot using this library.**

```js
await client.send_message(MESSAGE_str, CHANNELID_str, TOKEN_str_optionalparam);
```
Sends a message in a specific channel. If no token is provided, it falls back to the `client.token` variable, which should **always be defined in a selfbot using this library.**

```js
client.delete_message(MESSAGE_obj, TOKEN_str_optionalparam);
```
Deletes a specific message. If no token is provided, it falls back to the `client.token` variable, which should **always be defined in a selfbot using this library.**

```js
client.get_current_user(TOKEN_str_optionalparam);
```
Gets the current user's `USERNAME#DISCRIMINATOR` string. If no token is provided, it falls back to the `client.token` variable, which should **always be defined in a selfbot using this library.** Used internally by `Discord.load_required_variables();`

```js
client.run(TOKEN_str_optionalparam, SOCKET_LOGGING_boolean_optionalparam);
```
Runs the selfbot! If no token is provided, it falls back to the `client.token` variable, which should **always be defined in a selfbot using this library.** If no value is provided for the `SOCKET_LOGGING`, it falls back to `false`.
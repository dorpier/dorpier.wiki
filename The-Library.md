# The Library
This page includes every function, what they do, and how to use them.

## Plugins
```js
Plugins
```
- Object
- Base `Plugin` object
- `{}`

```js
Plugins._plugins
```
- Array
- Array of plugins, empty so you can add your own
- `[]`

```js
Plugins._corePlugins
```
- Array
- Array of prebuilt plugins, used by Discord.JS-Pure internally
- `[]`

```js
Plugins._findPluginByName
```
- Function
- Function to find a plugin by its `name` property, used by Discord.JS-Pure internally
- `(pluginName)`

```js
Plugins.start
```
- Function
- Function to start a plugin that you've added
- `(pluginName)`

```js
Plugins.stop
```
- Function
- Function to stop a running plugin that you've added
- `(pluginName)`

```js
Plugins.add
```
- Function
- Function to add a plugin, appends JSON to the `Plugins._plugins` array
- `(pluginJson)`


## Logger
```js
Logger
```
- Object
- Base `Logger` object
- `{}`

```js
Logger._log
```
- Boolean
- Boolean that determines whether to log anything to the console when `Logger.log(toLog)` is called
- ` `

```js
Logger.enable
```
- Function
- Changes the above boolean to true
- `()`

```js
Logger.disable
```
- Function
- Changes the `Logger._log` boolean to false
- `()`

```js
Logger.log
```
- Function
- Internal logger system for Discord.JS-Pure
- `(toLog)`


## Utils
```js
Utils
```
- Object
- Base `Utils` object
- `{}`

```js
Utils.random
```
- Function
- Gathers a random vale based on a minimum and maximum
- `(min, max)`

```js
Utils.sleep
```
- Function
- Pauses the program for some ms
- `(milliseconds)`


## Discord
```js
Discord
```
- Object
- Base `Discord` object
- `{}`

```js
Discord.__version__
```
- Object
- Object containing Discord.JS-Pure's current version, as well as if the version you're running is nightly or stable
- `{}`

```js
Discord._originalFunctions
```
- Object
- Object used internally by Discord.JS-Pure to keep track of unpatched versions of patched functions
- `{}`

```js
Discord._currentPatches
```
- Array
- Array used internally by Discord.JS-Pure to keep track of the current patches made by the patcher
- `[]`

```js
Discord._createCommand
```
- Function
- Used internally to create slash commands, message commands, and user commands.
- `(commandName, commandDescription, commandOptions, commandType, commandCallback)`

```js
Discord._createMessage
```
- Function
- Used internally to send Clyde messages
- `(messageContent, messageEmbeds)`

```js
Discord._sendLocalMessage
```
- Function
- Used internally to send local messages (messages only you can see)
- `(messageChannel, messageContent)`

```js
Discord._getCurrentChannelID
```
- Function
- Used internally to get the current channelID
- `()`

```js
Discord.findModule
```
- Object
- Base `findModule` object
- `{}`

```js
Discord.findModule.byDisplayName
```
- Function
- Finds a provided Discord internal webpack module by its display name
- `(displayName)`

```js
Discord.findModule.byProps
```
- Function
- Finds a provided Discord internal webpack module by its properties (props)
- `(modulePropertyName)`

```js
Discord.findModule.asFunction
```
- Function
- Runs a provided Discord internal webpack module function based on the provided name
- `(fnNameStr, [fnArg1, fnArg2])` (NOTE: the `fnArgs` are optional. if the function requires no arguments, just specify the function name when calling it through `asFunction`.)

```js
Discord.findAllModules
```
- Function
- Finds every Discord internal webpack module
- `(filter)` (ex: `Discord.findAllModules(() => true)` will find every module, no filter)

```js
Discord.patchModule
```
- Function
- Patches a provided Discord internal webpack module
- `(patchType, moduleObj, funcName, callback, patchSignature)` (ex: `Discord.patchModule("before", Discord.findModule.byProps("sendBotMessage"), "sendBotMessage", function(channelId, content) { console.log("Clyde just sent message '" + content + "'!"); }, "clydeMessagePatch" );` will log every time a Clyde message is sent in your client)

```js
Discord._unpatchEntireModule
```
- Function
- Reverts all patches done to a Discord webpack module function, used internally by Discord.JS-Pure
- `(moduleObj, funcName)`

```js
Discord._removePatchesFromList
```
- Function
- Removes all patches signed by a specific signature from the `Discord._currentPatches` array, used internally by Discord.JS-Pure
- `(funcName, patchSignature)`

```js
Discord._stepOneOfPatchSignatureUnpatching
```
- Function
- Does half the work of `Discord.unpatchByPatchSignature` because it wasn't working with everything inside one function for whatever reason (I hate JS), used internally by Discord.JS-Pure
- `(moduleObj, funcName, patchSignature)`

```js
Discord.unpatchByPatchSignature
```
- Function
- Unpatches a module's patches which are signed by a provided patch signature
- `(moduleObj, funcName, patchSignature)`

```js
Discord.unpatchModule
```
- Function
- Unpatches an entire Discord webpack module
- `(moduleObj, funcName)`

```js
Discord.dispatch
```
- Function
- Uses Discord's inbuilt `dirtyDispatcher` to send an event to the client
- `(eventName, eventData)`

```js
Discord.changeDeveloperOptions
```
- Function
- Changes Discord's developer options
- `(settingsJSON)`

```js
Discord.login
```
- Function
- Logs you into a Discord account by its token
- `(token)`

```js
Discord.getToken
```
- Function
- Grabs your token 100% of the time
- `()`

```js
Discord.tracking
```
- Object
- Base `tracking` object
- `{}`

```js
Discord.tracking.disable
```
- Function
- Disables as much of Discord's tracking as we can
- `()`

```js
Discord.tracking.enable
```
- Function
- Re-enables Discord's tracking (why would you do that?)
- `()`

```js
Discord.typing
```
- Object
- Base `typing` object
- `{}`

```js
Discord.typing.disable
```
- Function
- Makes it so others can't see that you're typing (basically BetterDiscord's `silentTyping`)
- `()`

```js
Discord.typing.enable
```
- Function
- Makes it so others can see that you're typing again
- `()`

```js
Discord.developerMode
```
- Object
- Base `developerMode` object
- `{}`

```js
Discord.developerMode.enable
```
- Function
- Makes Discord think that you're a developer (secret-ish settings + experiments)
- `()`

```js
Discord.developerMode.disable
```
- Function
- Makes Discord think that you're a standard user
- `()`

```js
Discord.nsfw
```
- Object
- Base `nsfw` object
- `{}`

```js
Discord.nsfw.enable
```
- Function
- Enables NSFW channel access on an account whose known age is below 18
- `()`

```js
Discord.nsfw.disable
```
- Function
- Disables NSFW channel access on an account whose known age is below 18
- `()`

```js
Discord.amoledDarkMode
```
- Object
- Base `amoledDarkMode` object
- `{}`

```js
Discord.amoledDarkMode.enable
```
- Function
- Injects an AMOLED mode desktop port (Credit goes to [LuckFire's AMOLEDcord Theme](https://github.com/LuckFire/amoled-cord/blob/main/src/support/compiled.css)!)
- `()`

```js
Discord.amoledDarkMode.disable
```
- Function
- Placeholder; I can't disable themes yet, so it just tells you that you gotta reload
- `()`


## Client
NOTE: `Client` is a class, so to use these functions you must initialize it as an object. EX: `let client = new Client();` Then, for each example, just replace `Client` with `client`
```js
Client
```
- Class
- Base `Client` class
- `{}`

```js
Client.user // getter
```
- Getter (property)
- Calls Discord's inbuilt `getCurrentUser` function and returns the response
- ` `

```js
Client.on
```
- Function
- Hooks into Discord's dispatcher and runs functions when certain events are triggered
- `(event, callback)`

```js
Client.emit // async
```
- Function
- Internal function for handling dispatcher responses
- `(event, data)`

```js
Client.getGuild
```
- Function
- Gets a guild's information
- `(guildId)`

```js
Client.getChannel
```
- Function
- Gets a channel's information
- `(channelId)`

```js
Client.getUser
```
- Function
- Gets a user's information
- `(userId)`

```js
Client.startLurking
```
- Function
- Does the "Preview Server" thing for a supplied guildId
- `(guildId)`

```js
Client.stopLurking
```
- Function
- Stops previewing whatever guildId you supply, providing you're currently previewing it (this function should ALWAYS be called after you're done with `Client.startLurking`)
- `(guildId)`

```js
Client.sendMessage
```
- Function
- Sends a message in the provided channelId; if none are provided, it's sent in the current channel
- `(channelOPTIONAL, contentREQUIRED, ttsOPTIONAL, messageReferenceOPTIONAL, allowedMentionsOPTIONAL, stickerIDsOPTIONAL)`

```js
Client.createSlashCommand
```
- Function
- Creates a Discord slash command!
- `(commandName, commandDescription, commandCallback)`

```js
Client.createUserCommand
```
- Function
- Creates a Discord "User" command
- `(commandName, commandCallback)`

```js
Client.createMessageCommand
```
- Function
- Creates a Discord message command
- `(commandName, commandCallback)`

```js
Client.sendEphemeralMessage
```
- Function
- Sends a "ghost message" (one that only you can see)
- `(messageContentREQUIRED, messageEmbedsOPTIONAL, messageTypeOPTIONAL, ttsOPTIONAL, stickerIDsOPTIONAL)`

```js
Client.sendClydeMessage
```
- Function
- Sends a Clyde message!
- `(messageContent)`

```js
Client.sendClydeMessage
```
- Function
- Sends the Clyde message that's sent when a user has blocked you & you try to DM them
- `()`

```js
Client.connect
```
- Function
- Hooks into the client's websocket connection; used for selfbots
- `()`

```js
Client.disconnect
```
- Function
- Un-hooks from the client; disables whatever selfbot you had running
- `()`
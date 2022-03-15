# Discord Webpack Docs
Alright, so discord has like, tons of custom modules n stuff. This is the documentation of most of them (documented by usability with this library).
#### NOTE: Although I hope to get to most of the functions and webpack modules, it's highly unlikely I'll get to new, undiscovered ones. If you're wondering about how to do something or a certain module, many of the people over at [BetterDiscord](https://discord.com/invite/0Tmfo5ZbORCRqbAd) know how Discord's webpack works, so feel free to reach out to them for help.

## Irrelevant Weirdly-CamelCased Funcs?
```js
Discord.experimental.find_module.by_props("EnterLeaveCounter").EnterLeaveCounter;
```
- not sure what this does, the name seems to indicate it's a function grabbing an int of leaves and joins for a certain guild or sum.
- returns `e(t)` (constructor), `enter(e)`, `leave(e)`, and `reset()`

```js
Discord.experimental.find_module.by_props("GuildSettingsRoleSubscriptionsEmptyHeader").GuildSettingsRoleSubscriptionsEmptyHeader;
```
- not sure what this does, name means it's probably a subscription event to grab roles for certain servers (privileged intent?)
- returns `I()`

## Stage Funcs
```js
Discord.experimental.find_module.by_props("audienceAckRequestToSpeak").audienceAckRequestToSpeak;
```
- probably an ack request to speak onstage
- returns `E(e, t)`

```js
Discord.experimental.find_module.by_props("editStage").editStage;
```
- probably a func to edit portions of a stage object
- returns `editStage(e, t, n)`

```js
Discord.experimental.find_module.by_props("endStage").endStage;
```
- probably a function that ends a stage process
- returns `endStage(e)`

```js
Discord.experimental.find_module.by_props("inviteUserToStage").inviteUserToStage;
```
- seems to invite a user to the stage object, lmao
- returns `inviteUserToStage(e, t)`

```js
Discord.experimental.find_module.by_props("moveSelfToAudience").moveSelfToAudience;
```
- likely moves the current user obj to the audience sector of a stage obj
- returns `moveSelfToAudience(e)`

```js
Discord.experimental.find_module.by_props("moveUserToAudience").moveUserToAudience;
```
- moves a user (not yourself) to the audience, xd
- returns `moveUserToAudience(e, t)`

```js
Discord.experimental.find_module.by_props("removeUserFromChannel").removeUserFromChannel;
```
- probably removes a user's access from a stage channel.
- returns `removeUserFromChannel(e, t)`

```js
Discord.experimental.find_module.by_props("setEveryoneRolePermissionAllowed").setEveryoneRolePermissionAllowed;
```
- probably toggles the ability of the `@everyone` role to mention themselves
- returns `setEveryoneRolePermissionAllowed(e, t, n)`

```js
Discord.experimental.find_module.by_props("setUserSuppress").setUserSuppress;
```
- no clue what this does
- returns `S(e, t, n)`

```js
Discord.experimental.find_module.by_props("startStage").startStage;
```
- based on the name, likely starts a stage lol
- returns `startStage(e, t, n, r)`

```js
Discord.experimental.find_module.by_props("toggleRequestToSpeak").toggleRequestToSpeak;
```
- probably 'toggles' the raised hand, requesting to speak.
- returns `toggleRequestToSpeak(e, t)`

```js
Discord.experimental.find_module.by_props("generateDirectoryRows").generateDirectoryRows
```
- probably 'generates directory rows'; of what? idk...
- returns `generateDirectoryRows(e, t)`

```js
Discord.experimental.find_module.by_props("useThrottledFunction").useThrottledFunction;
```
- no clue what's being throttled
- returns `s(e, t, n, o)`

```js
Discord.experimental.find_module.by_props("useThrottledState").useThrottledState;
```
- again, no clue what's being throttled
- returns `useThrottledState(e, t, n, a)`

```js
Discord.experimental.find_module.by_props("AudienceEmptyTile").AudienceEmptyTile;
```
- probably related to stages..?
- returns `AudienceEmptyTile()`

###### TODO: everything after `BdApi.findAllModules(()=>true);`.`[0 ... 99]`.`21`.`AudienceEmptyTile`
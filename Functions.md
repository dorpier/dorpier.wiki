# All Functions Included In Discord.JS-Pure
## Stable
```js
client.get_token();
```
gets the current session's token from localStorage.
```js
client.get_userid('tokenhere');
```
gets the userid of a certain token; base64 decodes the first segment (before first period).
```js
client.send_message("message ez", CHANNELID, 'token'); // 'token' can be a variable, ex: let token = client.get_token(); client.send_message("owo, CHANNELID, token); etc
```
sends a message in a guild's channel (doesn't work in dms or group messages, currently)
```js
client.delete_message(message_obj, 'token'); // deletes a message, works best in the client.on_message() event so you can say `client.delete_message(message, 'token');` ykyk
```
deletes a message (doesn't work if you don't have sufficient permissions!)
```js
client.run('token');
```
runs the selfbot; make sure to have the below code before you try and run the selfbot so it'll actually respond!
```js
client.on_message = function(message, token) {
  // code here...
}
```
alright, this is a pretty important & weird function. it doesnt look like the others, and it won't. you can call things like `message.content`, though you should run `message.content.trim();` to get accurate message content due to discord whitespacing and such. also, say `message.channel_id` for a channelid. check the [example](https://github.com/13-05/discord.js-pure#example-code) for example usage of this function.

## Experimental
TL;DR: experimental functions are funcs that are either only client-side or don't currently work
All experimental functions are part of the `User.experimental` object. Usage below:
```js
let user = User;
user.experimental.<EXPERIMENTALFUNCTIONNAMEHERE>();
```
### All Experimental Functions
```js
enable_staff()
```
enables staff stuff in settings. credit: https://gist.github.com/MPThLee/3ccb554b9d882abc6313330e38e5dfaa
```js
allow_nsfw()
```
gives access to nsfw channels on an account whose known age is < 18.
```js
enable_amoled_dark()
```
enables an amoled dark theme port for pc!
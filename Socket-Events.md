# Discord Socket Events
During a connection to Discord's WebSocket, events are sent indicating what has happened. To log these in your console, paste [the minified version of Discord.JS-Pure](https://raw.githubusercontent.com/13-05/discord.js-pure/main/inspect-console/minified.js), and then paste the below code example:
```js
Discord.Logger.disable(); await Discord.load_required_variables(); client.run(client.token, SOCKET_LOGGING=true);
```
Once you do so, you should see events like these logged in your console:

![image](https://user-images.githubusercontent.com/64506392/161027026-e55a8514-b00f-4027-8d19-a31f92485061.png)

If that's the case, you're good to go! Now, every socket event will be logged for you to see.
## Known Socket Messages
```js
"READY" // the socket is ready for you to collect the session id and such. no functions are triggered by this.

"READY_SUPPLEMENTAL" // the socket is ready for you to receive other events, such as messages and such. the 'on_ready()' asynchronous function defined by the user is triggered by this.

"ACTIVITY_JOIN_REQUEST" // no clue what this is. no functions are triggered by this.

"ACTIVITY_START" // no clue what this is either. no functions are triggered by this.

"BRAINTREE_POPUP_BRIDGE_CALLBACK" // lmao, no clue what this is and it sounds wack. no functions are triggered by this.

"CALL_CREATE" // sent whenever someone starts a call. no functions are triggered by this.

"CALL_DELETE" // sent whenever someone ends a call. no functions are triggered by this
```
*These events were grabbed from [Discum's Internals](https://github.com/Merubokkusu/Discord-S.C.U.M/blob/master/discum/gateway/event.py) and yea. I gotta finish this.
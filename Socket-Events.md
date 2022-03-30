# Connection Socket Events
During a connection to Discord's WebSocket, events are sent indicating what has happened. Here are the known & most *useful/important* socket messages sent by the API:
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
# Usage & Explanations
to send a message:
```js
client.send_message("message", "124124124", "LSDKFJsdflkS-LSKDf.kjsdUHJLdf"); // you send messages with this in the format of message (str), channelid (str), and token (str).
```

to spam a message:

```js
client.spam_message("message", 69, "124124123", "SDFKLdjfm.SDJF-KLSDFJl.LSKDFJLSDK-sdkj"); //you spam messages with this in the format of message (str), amount (int), channelid (str), and token (str).
```

In each API interaction the token is present, and so each function like `client.send_message();` REQUIRES a token to be provided, or else the API responds with `401; Unauthorized.` which means we can't send a message.
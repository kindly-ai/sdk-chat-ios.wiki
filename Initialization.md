### Initialize the SDK

The first step to use the Kindly SDK is to initialize it with your bot key:

```Swift
KindlySDK.start(botKey: "YOUR_BOT_KEY")
```

You can also provide an authentication callback if your bot requires authentication:

```Swift
KindlySDK.start(botKey: "YOUR_BOT_KEY") { chatId, promise in
    // Generate JWT token
    // On success, call
    promise.fulfill("JWT_TOKEN")
    // On error
    promise.reject(ERROR)
}
```

For more details on authentication, see [Authentication](https://github.com/kindly-ai/sdk-chat-ios/wiki/Using-Authentication). 
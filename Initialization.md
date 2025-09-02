### Initialize the SDK

The first step to use the Kindly SDK is to initialize it with your bot key:

```Swift
KindlySDK.start(botKey: "YOUR_BOT_KEY")
```

You can also specify a language code (defaults to "en" if not provided):

```Swift
KindlySDK.start(botKey: "YOUR_BOT_KEY", languageCode: "en")
```

You can also specify the behavior type to choose between native UI and web-based UI:

```Swift
// Use native iOS UI (default)
KindlySDK.start(botKey: "YOUR_BOT_KEY", languageCode: "en", behaviorType: .native)

// Use web-based UI in a WebView
KindlySDK.start(botKey: "YOUR_BOT_KEY", languageCode: "en", behaviorType: .web)
```

You can also provide an authentication callback if your bot requires authentication:

```Swift
KindlySDK.start(botKey: "YOUR_BOT_KEY", languageCode: "en", behaviorType: .native) { chatId, promise in
    // Generate JWT token
    // On success, call
    promise.fulfill("JWT_TOKEN")
    // On error
    promise.reject(ERROR)
}
```

### Change Language at Runtime

You can change the language after initialization using:

```Swift
KindlySDK.setLanguage("lt")  // Change to Lithuanian
```

The language setting will persist across chat sessions until explicitly changed.

### Behavior Types

The SDK supports two display modes:

#### Native Behavior (Default)
- Uses native iOS UI components
- Fully integrated with iOS design patterns
- Optimal performance and user experience
- Full feature support

#### Web Behavior
- Displays the chat interface in a WebView
- Uses the same web-based chat interface as your website
- Consistent cross-platform appearance
- Automatic chat opening and closing
- JavaScript bridge for seamless integration

```Swift
// Native behavior (recommended for most apps)
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .native)

// Web behavior (for consistent web experience)
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .web)
```

**Note:** The behavior type can only be set during SDK initialization and cannot be changed at runtime.

For more details on authentication, see [Authentication](https://github.com/kindly-ai/sdk-chat-ios/wiki/Using-Authentication). 
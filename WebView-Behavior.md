# WebView Behavior

The Kindly SDK supports a WebView-based display mode that renders the chat interface using the same web-based UI as your website. This provides a consistent cross-platform experience while maintaining seamless integration with your iOS app.

## Overview

When using WebView behavior (`.web`), the SDK:
- Displays the chat interface in a `WKWebView`
- Automatically opens the chat when displayed
- Handles chat closure events to dismiss the WebView
- Provides JavaScript bridge for seamless communication
- Supports all Kindly widget events and functionality

## Initialization

To use WebView behavior, specify `behaviorType: .web` when initializing the SDK:

```swift
KindlySDK.start(
    botKey: "YOUR_BOT_KEY", 
    languageCode: "en", 
    behaviorType: .web
)
```

## Features

### Automatic Chat Management
- **Auto-Open**: Chat automatically opens when the WebView is displayed
- **Auto-Close**: WebView dismisses when the chat is closed from within the interface
- **Smart State Monitoring**: Efficient polling system that monitors chat state changes

### JavaScript Bridge
- **Two-Way Communication**: Native code can communicate with the web chat
- **Event System**: All Kindly widget events are forwarded to native code
- **State Synchronization**: Chat state is synchronized between web and native layers

### Event Support
The WebView implementation supports all standard Kindly widget events:
- `kindly:load` - Settings and configuration loaded
- `kindly:message` - New messages sent/received
- `kindly:buttonclick` - Button interactions
- `kindly:ui` - UI actions (open, close, end chat)
- `kindly:globalicon` - Global icon interactions

## Technical Implementation

### WebView Configuration
The WebView is configured with:
- JavaScript enabled
- DOM storage enabled
- Mixed content allowed for flexibility
- Custom user agent for Kindly integration

### Smart Polling System
- **Resource Efficient**: Only monitors when chat is active
- **Fast Response**: 100ms polling interval for near-instant updates
- **Auto-Stop**: Stops monitoring when chat closes to save resources

### Security
- **Same-Origin**: WebView loads from trusted Kindly domains
- **Secure Bridge**: JavaScript bridge uses WKScriptMessageHandler for secure communication

## Differences from Native Behavior

| Feature | Native Behavior | WebView Behavior |
|---------|----------------|------------------|
| **UI Framework** | UIKit components | Web-based UI |
| **Performance** | Optimal native performance | Good web performance |
| **Customization** | Full native theming | Web-based styling |
| **Offline Support** | Limited offline features | Web-dependent |
| **Integration** | Deep iOS integration | Web-consistent experience |
| **File Access** | Native file pickers | Web file inputs |

## When to Use WebView Behavior

### Recommended For:
- **Cross-Platform Consistency**: Same UI across web, iOS, and Android
- **Rapid Development**: Leverage existing web chat configuration
- **Custom Web Features**: Using advanced web-specific chat features
- **Brand Consistency**: Maintaining exact brand appearance from website

### Consider Native For:
- **Maximum Performance**: Apps requiring optimal performance
- **Deep Integration**: Apps needing tight iOS integration
- **Offline Features**: Apps requiring offline chat capabilities
- **Native UX**: Apps prioritizing native iOS user experience

## Troubleshooting

### Common Issues

**WebView Not Displaying**
- Verify internet connection
- Check bot key configuration
- Ensure WebView server is accessible

**Chat Not Auto-Opening**
- Check JavaScript console for errors
- Verify Kindly widget loads correctly
- Ensure event listeners are properly set up

**Events Not Firing**
- Confirm JavaScript bridge is initialized
- Check WKScriptMessageHandler setup
- Verify event listener registration

### Debug Mode

For debugging WebView behavior, enable verbose logging:

```swift
KindlySDK.verboseLogging = true
```

This will log:
- WebView load events
- JavaScript execution results
- Chat state changes
- Event bridge communications

## Best Practices

1. **Test Thoroughly**: Test WebView behavior on various iOS versions and devices
2. **Monitor Performance**: Monitor memory usage and performance with WebView
3. **Handle Errors**: Implement proper error handling for WebView failures
4. **Network Awareness**: Consider network conditions for WebView loading
5. **Fallback Strategy**: Consider fallback options if WebView fails to load

## Migration

### From Native to WebView
```swift
// Old initialization
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .native)

// New initialization
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .web)
```

### From WebView to Native
```swift
// Old initialization  
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .web)

// New initialization
KindlySDK.start(botKey: "YOUR_BOT_KEY", behaviorType: .native)
```

**Note**: Behavior type changes require app restart as it cannot be changed at runtime.

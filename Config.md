### Config

Enable crash reporting

```swift
KindlySDK.enableCrashReporting = true
```

**Note:** To use crash reporting, you must add Sentry as a dependency to your project:

**Swift Package Manager (SPM):**
1. In Xcode, go to File → Add Package Dependencies
2. Add the package URL: `https://github.com/getsentry/sentry-cocoa.git`
3. Select version `8.16.0` or later

**CocoaPods:**
Add to your Podfile:
```ruby
pod 'Sentry', '~> 8.16.0'
```

Without Sentry installed, the SDK will log a warning message but continue to function normally.

Enable verbose logging (useful for debugging)

```swift
KindlySDK.verboseLogging = true
```

### Chat State

Check if the chat UI is currently displayed

```swift
let isDisplayed = KindlySDK.isChatDisplayed
```

### Notification Handling

Get the notification delegate for handling push notifications

```swift
UNUserNotificationCenter.current().delegate = KindlySDK.notificationDelegate
```

### Attachments

Allow form attachments from camera

```swift
KindlySDK.config.allowCameraAccess = true
```

Allow form attachments from photo library

```swift
KindlySDK.config.allowPhotoLibraryAccess = true
```


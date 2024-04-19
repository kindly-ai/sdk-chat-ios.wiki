### Kindly notification support in handover
First provide the SDK with the Apple push notification token using:

```Swift
KindlySDK.setAPNSDeviceToken(_ deviceToken: Data)
```

```Swift
KindlySDK.setAPNSDeviceToken(_ deviceToken: String)
```

### When a push notification is received
Forward the notification to SDK using

```Swift
KindlySDK.notificationReceived(_ userInfo: [AnyHashable : Any])
```

```Swift
KindlySDK.notificationReceived(_ notification: UNNotification)
```
The SDK will double-check if notification type is a Kindly notification before handling it

### When a notification is clicked
```Swift
KindlySDK.notificationResponseReceived(_ response: UNNotificationResponse)
```
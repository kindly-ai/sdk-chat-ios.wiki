### To support Kindly notifications in handover
First you have to provide Kindly with the Apple push notification token using:

```Swift
KindlySDK.setAPNSDeviceToken(_ deviceToken: Data)
```

```Swift
KindlySDK.setAPNSDeviceToken(_ deviceToken: String)
```

### And when a push notification is received you have to forward the notification to Kindly using:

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
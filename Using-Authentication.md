To use authentication initialize the SDK by adding an additional argument to the `start` method

`KindlySDK.start(botKey: String, authTokenCallback: (_ chatId: String) -> (String))`

```swift
KindlySDK.start(botKey: "") { chatId in
	// generate JWT token
	return JWT_TOKEN
}
```


This displays the chat bot with a pre-defined dialogue.

```swift
KindlySDK.displayChat(languageCode: "en", triggerDialogueId: "trigger_dialogue_id")
```

You can also trigger a dialogue while the chat bot is displayed using:

```swift
KindlySDK.triggerDialogue(id: "trigger_dialogue_id", displayChat: true)
```

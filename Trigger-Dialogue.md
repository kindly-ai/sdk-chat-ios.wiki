### Triggers dialogue
Display SDK UI and trigger the provided dialogueId automatically 

```swift
KindlySDK.displayChat(languageCode: "en", triggerDialogueId: "trigger_dialogue_id")
```

### Trigger dialogue manually
You can also trigger a dialogue manually using (this will not display the SDK UI):

```swift
KindlySDK.triggerDialogue(id: "trigger_dialogue_id")
```

# Custom Theming

Customize the appearance of the Kindly chat interface by setting your own color theme. The SDK provides two methods for theme customization:

1. Using a complete Theme object
2. Specifying individual colors

## Setting a Complete Theme

Create and configure a custom theme by implementing the `Theme` protocol or using the provided `CustomTheme` struct:

```swift
// Create a custom theme
let darkTheme = CustomTheme(
    background: UIColor.black,
    botMessageBackground: UIColor.darkGray,
    botMessageText: UIColor.white,
    buttonBackground: UIColor.blue,
    buttonText: UIColor.white, 
    userMessageBackground: UIColor.systemBlue,
    userMessageText: UIColor.white
    // Add other color properties as needed
)

// Apply the custom theme
KindlyChatClient.setCustomTheme(darkTheme)
```

## Setting Individual Colors

For convenience, you can also specify just the colors you want to customize without creating a complete theme:

```swift
KindlyChatClient.setCustomTheme(
    background: UIColor.white,
    botMessageBackground: UIColor.lightGray,
    botMessageText: UIColor.black,
    buttonBackground: UIColor.blue,
    buttonText: UIColor.white,
    userMessageBackground: UIColor.blue,
    userMessageText: UIColor.white
    // Only specify the colors you want to customize
)
```

## Available Theme Properties

The following properties can be customized:

| Property | Description |
|----------|-------------|
| `background` | Main background color of the chat interface |
| `botMessageBackground` | Background color for bot message bubbles |
| `botMessageText` | Text color for bot messages |
| `buttonBackground` | Background color for buttons |
| `buttonOutline` | Outline color for buttons |
| `buttonSelectedBackground` | Background color for selected buttons |
| `buttonText` | Text color for buttons |
| `defaultShadow` | Default shadow color |
| `inputBackground` | Background color for the input field |
| `inputCursor` | Color for the input cursor |
| `inputText` | Text color for the input field |
| `navBarBackground` | Background color for the navigation bar |
| `navBarText` | Text color for the navigation bar |
| `userMessageBackground` | Background color for user message bubbles |
| `userMessageText` | Text color for user messages |

## Theme Priority

When setting a custom theme:

1. User-defined theme (set via `setCustomTheme`) takes precedence over any other theme
2. If no user theme is set, the theme from Kindly settings (configured in app.kindly.ai) will be used
3. If neither is available, the default SDK theme will be applied 
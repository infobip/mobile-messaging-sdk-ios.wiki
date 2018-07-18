In-app notifications are alerts shown in foreground when user opens the app. Supported since 3.6.0.

## Usage
### Send message
After you implemented MM SDK, you just need to send a message using HTTP API or Portal and turn on in-app notification within notification settings of the message. Then the library will automatically display this message when user opens the app.

## Behaviour
In-app alert is displayed only for the last received message with in-app enabled. If the sent notification didn’t have any category, in-app alert will be shown with default actions: “Cancel”, “Open”. For [interactive notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Interactive-notifications), actions defined for category will be displayed. 

Button text color is taken from app global tint color. You can customise it with `InteractiveMessageAlertSettings.tintColor` parameter in AppDelegate, such as:
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    InteractiveMessageAlertSettings.tintColor = UIColor.blue
    return true
}
```

### In-app with default actions
<img src="Images/InAppDefaultActionsIos.png?raw=true" alt="In app dialog with default actions in iOS" width="300px"/>

### In-app for interactive notifications (predefined/custom categories)
<img src="Images/InAppPredefinedActionsIos.png?raw=true" alt="In app dialog with predefined actions (interactive) in iOS" width="300px"/>
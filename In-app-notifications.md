In-app notifications are alerts shown in foreground when user opens the app. Supported since 3.6.0.

## Usage
### Send message
After you implemented MM SDK, you just need to send a message using HTTP API or Portal and turn on in-app notification within notification settings of the message. Then the library will automatically display this message when user opens the app.

## Behaviour
When "showInApp" parameter added in API call or option added in Portal campaign a default in-app notification is triggered for the following cases:
- when application is opened not through notification tap after the message is received to the application. 
- when application is in foreground when notification is received
- for the message with interactive buttons in-app notification will be triggered if push notification tap happened but none of buttons is pressed


In-app notification is supported with silent push notifications as well or when end user opted-out from push notification at OS level, so that mobile users can be targeted with in-app message waiting them in the application and not get disturbed with notification on lock screen.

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
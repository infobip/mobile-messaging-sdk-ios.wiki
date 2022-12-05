In-app notifications are alerts shown in foreground when user opens the app. [Modal](#modal) supported since 3.6.0. [Banner](#banner) supported since 5.0.0.

## Usage
### Send message
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://dev.infobip.com/docs/send-push-notifications), [bulk](https://dev.infobip.com/push-messaging/send-bulk-push-notifications) or [OMNI](https://dev.infobip.com/omni-channel/push-example) API or Portal providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

## Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal In-app notification is supported for silent push notifications as well as for cases when the end user opted out from push notification in iOS Settings, so that mobile users can be targeted with in-app message waiting them in the application and not get disturbed with notification on lock screen.

Modal In-app notification displays only the most recently received message. In case of non-interactive messages, modal in-app alert will have default actions: "Cancel" and "Open".

<img src="Images/InAppDefaultActionsIos.png?raw=true" alt="In app dialog with default actions in iOS" width="300px"/>

For [interactive notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Interactive-notifications), actions defined for the notifications category will be displayed.

<img src="Images/InAppPredefinedActionsIos.png?raw=true" alt="In app dialog with predefined actions (interactive) in iOS" width="300px"/>

### Customize button text color
Button text color is taken from app global tint color. You can customize it with `MMInteractiveMessageAlertSettings.tintColor` parameter in AppDelegate, such as:
```swift
//Swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    MMInteractiveMessageAlertSettings.tintColor = UIColor.blue
    return true
}
```

```objective-c
//Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
   MMInteractiveMessageAlertSettings.tintColor = [UIColor blueColor];
   return YES;
}
```

## Banner
Temporary banners will simply appear at the top of your screen and then disappear after about three seconds. When `inAppStyle` notification option set to `BANNER` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received when application is in foreground state.

<img src="Images/banner.png?raw=true" alt="In-App style: banner" width="300px"/>

It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions was performed by user.

<img src="Images/banner_notification_center.png?raw=true" alt="In-App style: banner in notification center" width="300px"/>

## Setup custom view controller for presenting in-app

By default in-app notification or [web view, which opens by tapping in-app](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-leverage-in-app-web-view-to-forward-users-to-web-pages) will be presented on the topmost visible view controller, but in case you have a complex UI hierarchy and the common solution doesn't fit, this behaviour could be changed.

1. Implement `MMMessageHandlingDelegate` protocol and it's method `inAppPresentingViewController(for message: MM_MTMessage) -> UIViewController?`, for example:

    ```swift
    //Swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func inAppPresentingViewController(for message: MM_MTMessage) -> UIViewController? {
            return UIApplication.shared.keyWindow?.rootViewController
        }
    }
    ```

     ```objective-c
    //Objective-C
    @interface MyMessageHandlingDelegate : NSObject <MMMessageHandlingDelegate>
    @end

    @implementation MyMessageHandlingDelegate
    - (UIViewController *)inAppPresentingViewControllerFor:(MM_MTMessage *)message {
         return UIApplication.sharedApplication.keyWindow.rootViewController;
    }
    @end
    ```

    This method should return a view controller that would be used by MobileMessaging SDK as a presenting parent view controller for the in- 
    app or in-app web view. `UIApplication.shared.keyWindow?.rootViewController` in this example is a simplest general solution that fits many 
    simple iOS applications, however you should provide your own specific view controller, which fits your UI hierarchy.

2. Pass the delegate object to MobileMessaging SDK:

    ```swift
    //Swift
    MobileMessaging.messageHandlindDelegate = MyMessageHandlingDelegate()
    ```

    ```objective-c
    //Objective-C
    MobileMessaging.messageHandlingDelegate = [MyMessageHandlingDelegate new];
    ```

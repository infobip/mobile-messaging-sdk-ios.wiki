- [Mirror push notifications](#mirror-push-notifications)
    * [Usage](#usage)
        * [Send notification](#send-notification)
    * [Modal](#modal)
        * [Customize button text color](#customize-button-text-color)
        * [Handle pressed actions](#handling-tap-on-mirror-push-notification)
    * [Banner](#banner)
- [Disable Mirror push notifications](#disable-mirror-push-notifications)

# Mirror push notifications

> #### Notice
> Previously known as `Basic In-App notifications`, check [public documentation](https://www.infobip.com/docs/mobile-app-messaging/push-notification#mirror-push-notifications).

In addition to showing a push notification, you can show the notification within the app. When the end user is using the app, the notification is displayed as a pop-up within the app and overlaps a part of the screen. Use this feature for scenarios when you want to get the full attention of the end user and ask them to do something.

- If the end user misses a push notification, they can get the notification within their app.
- Mirrored push notifications are triggered within the app even if the end user has opted out from push notifications.

## Usage
Default displaying of Mirror push notifications is available by using of our SDK and sending a Mirror push notification. If you want to opt out use [this](#disable-mirror-push-notifications).

### Send notification
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-single-push-notification), [multiple](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) or [OMNI](https://www.infobip.com/docs/api/channels/omni-failover/send-omni-failover-message) API providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

## Modal
When `inAppStyle` notification option is set to `MODAL` for API call or in Portal campaign settings, the Mirror push notification will be shown up in the following cases:
- notification is received and application is opened by tapping on the apps icon;
- notification is received when application is in foreground state;
- for interactive notifications, user opens the app by tapping on the notification (but not performing a notification action).

Modal Mirror push notification is supported for silent push notifications as well as for cases when the end user opted out from push notification in iOS Settings, so that mobile users can be targeted with Mirror push notification waiting them in the application and not get disturbed with notification on lock screen.

Modal Mirror push notification displays only the most recently received message. In case of non-interactive messages, modal Mirror push alert will have default actions: "Cancel" and "Open".

<img src="Images/InAppDefaultActionsIos.png?raw=true" alt="Mirror push dialog with default actions in iOS" width="300px"/>

For [interactive notifications](Interactive-notifications), actions defined for the notifications category will be displayed.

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

   <details><summary>expand to see Objective-C code</summary>
   <p>

```objective-c
//Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
   MMInteractiveMessageAlertSettings.tintColor = [UIColor blueColor];
   return YES;
}
```

   </p>
   </details>

## Banner
Temporary banners will simply appear at the top of your screen and then disappear after about three seconds. When `inAppStyle` notification option set to `BANNER` for API call or in Portal campaign settings, the Modal push notification will be shown up in the following cases:
- notification is received when application is in foreground state.

<img src="Images/banner.png?raw=true" alt="Mirror push notification style: banner" width="300px"/>

It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions was performed by user.

<img src="Images/banner_notification_center.png?raw=true" alt="In-App style: banner in notification center" width="300px"/>

# Setup custom view controller for presenting Mirror push notification

By default, Mirror push notification or [web view, which opens by tapping Mirror push notification](How-to-leverage-Mirror-push-web-view-to-forward-users-to-web-pages) will be presented on the topmost visible view controller, but in case you have a complex UI hierarchy and the common solution doesn't fit, this behaviour could be changed.

1. Implement `MMMessageHandlingDelegate` protocol and it's method `inAppPresentingViewController(for message: MM_MTMessage) -> UIViewController?`, for example:

    ```swift
    //Swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func inAppPresentingViewController(for message: MM_MTMessage) -> UIViewController? {
            return UIApplication.shared.keyWindow?.rootViewController
        }
    }
    ```

   <details><summary>expand to see Objective-C code</summary>
   <p>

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

   </p>
   </details>

This method should return a view controller that would be used by MobileMessaging SDK as a presenting parent view controller for the Mirror push or In-App web view. `UIApplication.shared.keyWindow?.rootViewController` in this example is the simplest general solution that fits many
simple iOS applications, however you should provide your own specific view controller, which fits your UI hierarchy.

2. Pass the custom MessageHandlingDelegate object to MobileMessaging SDK:

   ```swift
   //Swift
   class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
       ...
   }
   ```

   ```swift
   //Swift
   MobileMessaging.messageHandlingDelegate = MyMessageHandlingDelegate()
   ```

   <details><summary>expand to see Objective-C code</summary>
   <p>

    ```objective-c
   //Objective-C
   @interface MyMessageHandlingDelegate : NSObject <MMMessageHandlingDelegate>
   @end

   @implementation MyMessageHandlingDelegate
   @end
   ```

   ```objective-c
   //Objective-C
   MobileMessaging.messageHandlingDelegate = [MyMessageHandlingDelegate new];
   ```

   </p>
   </details>

# Handling tap on Mirror push notification
Following on-tap actions are supported for the Banner and for the action buttons of other Mirror push notification types:
- Open URL in browser
- [Open URL within the webView](How-to-open-application-webView-on-message-tap)
- [Open page in mobile app](How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F).

> **Security Note**: For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-Domains-Security) for more information.

Additionally, MobileMessaging SDK will trigger:
- `MMNotificationMessageTapped` [event](Library-events) if user tapped the banner Mirror push notification
- `MMNotificationActionTapped` [event](Library-events) if user tapped action button of the Pop-up or Fullscreen notification
- method `didPerform(action: MMNotificationAction, forMessage message: MM_MTMessage?, notificationUserInfo: [String: Any]?, completion: @escaping () -> Void)` of the `MMMessageHandlingDelegate`([How to setup custom MessageHandlingDelegate](#setup-custom-view-controller-for-presenting-mirror-push-notification))

# Disable Mirror push notifications
It's possible to disable In-App messages and Mirror push notifications, by specifying return value in the following method of custom MessageHandlingDelegate ([How to setup custom MessageHandlingDelegate](#setup-custom-view-controller-for-presenting-mirror-push-notification)):

```swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func shouldShowModalInAppNotification(for message: MM_MTMessage) -> Bool {
            return false
        }
    }
```

   <details><summary>expand to see Objective-C code</summary>
   <p>

```objective-c
    //Objective-C
    @interface MyMessageHandlingDelegate : NSObject <MMMessageHandlingDelegate>
    @end

    @implementation MyMessageHandlingDelegate
    - (BOOL)shouldShowModalInAppNotificationFor:(MM_MTMessage *)message {
         return false;
    }
    @end
```

   </p>
   </details>

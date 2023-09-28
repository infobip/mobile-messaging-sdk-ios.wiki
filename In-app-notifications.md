- [Intro](#intro)
- [Full-featured In-App notifications](#full-featured-in-app-notifications)
    * [Enabling Full-featured In-Apps](#enabling-full-featured-in-apps)
    * [Send notification](#send-notification)
    * [Additional notes](#additional-notes)
- [Basic In-App notifications](#basic-in-app-notifications)
    * [Usage](#usage)
       * [Send notification](#send-notification-1)
    * [Modal](#modal)
      * [Customize button text color](#customize-button-text-color)
    * [Banner](#banner)
- [Setup custom view controller for presenting in-app](#setup-custom-view-controller-for-presenting-in-app)
- [Handling tap on In-App notification](#handling-tap-on-in-app-notification)
- [Disable In-App notifications](#disable-in-app-notifications)

# Intro
In-app messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

# Full-featured In-App notifications
Feature is available since [11.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/11.0.0) version. 

## Enabling Full-featured In-Apps

Full-featured In-App notifications are disabled by default, and in order to enable them, you need to call `.withFullFeaturedInApps()` method. Without enabling Full-featured In-app notifications `MMNotificationMessageReceived` event is triggered, but In-App not processed and not displayed within WebView.

>### Notice
>Enabling this feature also enables JavaScript execution on the webView for the feature proper work.

```swift
MobileMessaging
    .withApplicationCode(<#your application code#>, notificationType: <#for example MMUserNotificationType(options: [.alert, .sound])#>)?
    ...
    .withFullFeaturedInApps()
    .start()
```

   <details><summary>expand to see Objective-C code</summary>
   <p>

```objective-c
    [[[MobileMessaging withApplicationCode: <#your application code#> notificationType: <#your preferred MMUserNotificationType#>]
        withFullFeaturedInApps]
        start:nil];
```

   </p>
   </details>

## Send notification
After Mobile Messaging SDK is integrated into your app, you just need to create a Flow in [Infobip Customer Portal](https://portal.infobip.com/communications/flow/create?createdFrom=0), choose "Send Push or In-App notification" element and select "In-App notification", In-app notification Editor will be opened, where you can create In-app notification according to your preferences.

<table class="image">
<caption align="top"><b>In-app notification types</b></caption>
<tr>
<td>Banner</td>
<td>Pop-up</td>
<td>Fullscreen</td>
</tr>
<tr>
<td><img width=330 src="Images/FullFeaturedInApp/Banner.PNG?raw=true" alt="Banner"/></td>
<td><img width=330 src="Images/FullFeaturedInApp/Popup.PNG?raw=true" alt="Popup"/></td>
<td><img width=330 src="Images/FullFeaturedInApp/Fullscreen.PNG?raw=true" alt="Fullscreen"/></td>
</tr>
</table>


## Additional notes

- If you do not enable the feature, or use older versions of Mobile Messaging SDK, without this feature support, `MMNotificationMessageReceived` event will be triggered for this type of messages, but they won't be processed and displayed within WebView.

- For Full-featured In-App messages, `MM_MTMessage` object in the parameter `text` contains text "In-App", for the technical reasons, but this parameter won't be involved in the process of the displaying In-App notification in the WebView. Also, this message is marked as silent (`MM_MTMessage` has parameter `isSilent` as `true`).

# Basic In-App notifications
In-app notifications are alerts shown in foreground when user opens the app. [Modal](#modal) supported since 3.6.0. [Banner](#banner) supported since 5.0.0.

## Usage
Default displaying of in-app notifications is available by using of our SDK and sending an in-app message. If you want to opt out use [this](#disable-in-app-notifications).

### Send notification
After you integrated Mobile Messaging SDK into your app, you just need to send a message using Push HTTP [single](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-single-push-notification), [multiple](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) or [OMNI](https://www.infobip.com/docs/api/channels/omni-failover/send-omni-failover-message) API or Portal providing the desired `inAppStyle` notification option - either `MODAL` or `BANNER`. The Mobile Messaging SDK will automatically display the message with appropriate style.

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
Temporary banners will simply appear at the top of your screen and then disappear after about three seconds. When `inAppStyle` notification option set to `BANNER` for API call or in Portal campaign settings, the in-app notification will be shown up in the following cases:
- notification is received when application is in foreground state.

<img src="Images/banner.png?raw=true" alt="In-App style: banner" width="300px"/>

It is worth to mention that unlike modal notifications, banner notifications will be also added to Notification Center if not any actions was performed by user.

<img src="Images/banner_notification_center.png?raw=true" alt="In-App style: banner in notification center" width="300px"/>

# Setup custom view controller for presenting in-app

By default, In-App notification or [web view, which opens by tapping In-App](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-leverage-in-app-web-view-to-forward-users-to-web-pages) will be presented on the topmost visible view controller, but in case you have a complex UI hierarchy and the common solution doesn't fit, this behaviour could be changed.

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

This method should return a view controller that would be used by MobileMessaging SDK as a presenting parent view controller for the In-App or In-App web view. `UIApplication.shared.keyWindow?.rootViewController` in this example is the simplest general solution that fits many 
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

# Handling tap on In-App notification
Following on-tap actions are supported for the Banner and for the action buttons of other In-App notification types:
- Open URL in browser
- [Open URL within the webView](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-open-application-webView-on-message-tap)
- [Open page in mobile app](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F).

Additionally, MobileMessaging SDK will trigger:
- `MMNotificationMessageTapped` [event](Library-events) if user tapped the banner In-App notification
- `MMNotificationActionTapped` [event](Library-events) if user tapped action button of the Pop-up or Fullscreen notification 
- method `didPerform(action: MMNotificationAction, forMessage message: MM_MTMessage?, notificationUserInfo: [String: Any]?, completion: @escaping () -> Void)` of the `MMMessageHandlingDelegate`([How to setup custom MessageHandlingDelegate](#2-pass-the-custom-messagehandlingdelegate-object-to-mobilemessaging-sdk))

# Disable In-App notifications
It's possible to disable the Basic Modal In-App and Full-Featured In-Apps by specifying return value in the following method of custom MessageHandlingDelegate ([How to setup custom MessageHandlingDelegate](#2-pass-the-custom-messagehandlingdelegate-object-to-mobilemessaging-sdk)):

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

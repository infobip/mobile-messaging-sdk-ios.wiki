- [Intro](#intro)
- [In-App messages](#in-app-messages)
    * [Enabling In-App messages](#enabling-in-app-messages)
    * [Pausing In-App messages display](#pausing-in-app-messages-display)
    * [Send notification](#send-notification)
    * [Additional notes](#additional-notes)
- [Setup custom view controller for presenting in-app](#setup-custom-view-controller-for-presenting-in-app)
- [Handling tap on In-App messages](#handling-tap-on-in-app-message)
- [Disable In-App messages](#disable-in-app-messages)

# Intro
In-App messages are a type of communication tool with mobile users that includes banners, pop-ups and other formats that appear on screen of mobile applications while users are interacting with it.
[Read more documentation](https://www.infobip.com/docs/mobile-app-messaging/send-in-app-message)

> ### Notice
> Previously known as `Full-featured In-App notifications`.

# In-App messages
Feature is available since [11.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/11.0.0) version. 

## Enabling In-App messages

In-App messages are disabled by default, and in order to enable them, you need to call `.withFullFeaturedInApps()` method. Without enabling In-App messages `MMNotificationMessageReceived` event is triggered, but In-App message is not processed and not displayed within WebView.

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

## Pausing In-App messages display
Available since [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) version.

You can pause the display of In-App messages and allow it again later, for example to show In-App messages only after the user has logged in, or not to interrupt onboarding or checkout. The display is allowed by default.

To set the initial value, use `.withFullFeaturedInAppDisplayEnabled(_:)`. It only controls the display, so you still need to call `.withFullFeaturedInApps()`:

```swift
MobileMessaging
    .withApplicationCode(<#your application code#>, notificationType: <#for example MMUserNotificationType(options: [.alert, .sound])#>)?
    .withFullFeaturedInApps()
    .withFullFeaturedInAppDisplayEnabled(false) // pause until login
    .start()
```

To change it while the app is running, for example after login:

```swift
MobileMessaging.setFullFeaturedInAppDisplayEnabled(true)
let enabled = MobileMessaging.isFullFeaturedInAppDisplayEnabled
```

   <details><summary>expand to see Objective-C code</summary>
   <p>

```objective-c
[[[[MobileMessaging withApplicationCode: <#your application code#> notificationType: <#your preferred MMUserNotificationType#>]
    withFullFeaturedInApps]
    withFullFeaturedInAppDisplayEnabled:NO] // pause until login
    start:nil];

[MobileMessaging setFullFeaturedInAppDisplayEnabled:YES];
BOOL enabled = MobileMessaging.isFullFeaturedInAppDisplayEnabled;
```

   </p>
   </details>

How it works:
- While the display is paused, In-App messages are still received, their delivery is reported and the [MMNotificationMessageReceived](Library-events#mmnotificationmessagereceived) event is triggered. They are just not shown.
- Only the most recent In-App message (by send time) is kept. Older ones are dropped and never shown, even if they arrive later.
- When you allow the display again, the latest message is shown right away if the app is in the foreground and the message hasn't expired. If the app is in the background, it is shown when the app comes to the foreground.
- The kept message is held in memory only. If the app process ends, it is lost. The value set with `setFullFeaturedInAppDisplayEnabled` isn't stored either: each app start uses the value from `withFullFeaturedInAppDisplayEnabled`, so call the setter again after each start (for example, once the user is logged in).
- Pausing doesn't close a message that is already on the screen.
- A message is marked as [seen](Message-seen-status) only when it is actually shown.
- The setting also applies to In-App messages displayed with `MobileMessaging.showModalInAppNotification(forMessage:)`.
- [Mirror push notifications](Mirror-push-notifications) are not affected.
- [Depersonalization](Users-and-installations#depersonalization) drops the kept message, but doesn't change the setting.

## Send notification
After Mobile Messaging SDK is integrated into your app, you just need to create a Journey (formerly Flow) in [Infobip Customer Portal](https://portal.infobip.com/journeys), choose "Send In-App message" element and select "New messages", In-App message Editor will be opened, where you can create In-App message according to your preferences.

<table class="image">
<caption align="top"><b>In-App message types</b></caption>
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

- For In-App messages, `MM_MTMessage` object in the parameter `text` contains text "In-App", for the technical reasons, but this parameter won't be involved in the process of the displaying In-App messages

# Setup custom view controller for presenting in-app

By default, In-App messages or [web view, which opens by tapping In-App](How-to-leverage-Mirror-push-web-view-to-forward-users-to-web-pages) will be presented on the topmost visible view controller, but in case you have a complex UI hierarchy and the common solution doesn't fit, this behaviour could be changed.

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

# Handling tap on In-App message
Following on-tap actions are supported for the Banner and for the action buttons of other In-App message types:
- Open URL in browser
- [Open URL within the webView](How-to-open-application-webView-on-message-tap)
- [Open page in mobile app](How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

More information can be found on the [How to define specific action on notification or in-app primary button tap(open url, deeplink)?](How-to-define-specific-action-on-notification-or-in-app-primary-button-tap(open-url,-deeplink)%3F).

Additionally, MobileMessaging SDK will trigger:
- `MMNotificationMessageTapped` [event](Library-events) if user tapped the banner In-App message
- `MMNotificationActionTapped` [event](Library-events) if user tapped action button of the Pop-up or Fullscreen notification 
- method `didPerform(action: MMNotificationAction, forMessage message: MM_MTMessage?, notificationUserInfo: [String: Any]?, completion: @escaping () -> Void)` of the `MMMessageHandlingDelegate`([How to setup custom MessageHandlingDelegate](#setup-custom-view-controller-for-presenting-in-app))

# Disable In-App messages
It's possible to disable the Mirror push notification and In-App messages by specifying return value in the following method of custom MessageHandlingDelegate ([How to setup custom MessageHandlingDelegate](#setup-custom-view-controller-for-presenting-in-app)):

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
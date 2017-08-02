Interactive notifications are push notifications that provide an option for end user to interact with application through button tap action. This interaction can be accomplished by using our [predefined categories](#predefined-categories) or [creating your own](#custom-categories). 

Feature is provided since Mobile Messaging SDK version 2.6.9.

Each category has its own ID and actions with their IDs. `mm_` prefix is reserved for all predefined IDs and cannot be used for custom actions. Actions may bring app to foreground or leave it in the background.

## Configure project to use interactive notifications

### Configuration for [App delegate composition](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-app-delegate-composition) approach of integrating Mobile Messaging SDK.
1. Override method `application:handleActionWithIdentifier:forRemoteNotification:completionHandler:` in order Mobile Messaging SDK to be able to handle actions for remote notifications:
	```swift
	// Swift
	func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?, forRemoteNotification userInfo: [AnyHashable : Any], completionHandler: @escaping () -> Void) {
		MobileMessaging.handleActionWithIdentifier(identifier: identifier, forRemoteNotification: userInfo, responseInfo: nil, completionHandler: completionHandler)
	}
	```
2. Override method `application:handleActionWithIdentifier:for:completionHandler:` in order Mobile Messaging SDK to be able to handle actions for local notifications:
	```swift
	// Swift
	func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?, for notification: UILocalNotification, completionHandler: @escaping () -> Void) {
		MobileMessaging.handleActionWithIdentifier(identifier: identifier, localNotification: notification, responseInfo: nil, completionHandler: completionHandler)
	}
	```
3. Implement your own notification action hanlder class by implementing the `NotificationActionHandling` protocol
	```swift
	// Swift
        class CustomNotificationActionHandler: NotificationActionHandling {
	      func handle(action: MMNotificationAction, forMessage message: MTMessage, withCompletionHandler completionHandler: @escaping () -> Void) {
		//your logic here
		completionHandler()
	      }
        }

        ...
        //Provide custom notification action handler to Mobile Messaging SDK
        MobileMessaging.notificationActionHandler = CustomNotificationActionHandler()
	```
### Configuration for [App delegate inheritance](https://github.com/infobip/mobile-messaging-sdk-ios#app-delegate-inheritance) approach of integrating Mobile Messaging SDK.
1. Implement your own notification action hanlder class by implementing the `NotificationActionHandling` protocol
	```swift
	// Swift
        class CustomNotificationActionHandler: NotificationActionHandling {
	      func handle(action: MMNotificationAction, forMessage message: MTMessage, withCompletionHandler completionHandler: @escaping () -> Void) {
		//your logic here
		completionHandler()
	      }
        }

        ...
        //Provide custom notification action handler to Mobile Messaging SDK
        MobileMessaging.notificationActionHandler = CustomNotificationActionHandler()
	```

## Send interactive notification

Interactive notifications can be tested through our [Single PUSH message](https://dev.infobip.com/docs/send-push-notifications) and [Multiple PUSH messages](https://dev.infobip.com/docs/send-bulk-push-notifications) APIs by using `category` parameter. 

## Predefined categories

Mobile Messaging SDK provides one predefined interactive category for now, but this list will be extended.
 
Displaying of Interactive Notifications with predefined categories can be tested without any additional implementation on SDK side through Push API.

> A = action

| Category ID | Action ID | A - Title | A - Foreground | A - isAuthenticationRequired | A - Destructive |
| --- | --- | --- | --- | --- | --- |
| mm_accept_decline | mm_accept | Accept | true | true | false |
|| mm_decline | Decline | false | true | true |

> ### Note
> Mobile Messaging SDK provides localization for action button titles of predefined categories. Titles are localized for the following languages: Arabic, Czech, Danish, German, English, Spanish (Latin America), Spanish, Finnish, French, Hebrew, Croatian, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Dutch, Polish, Portuguese (Portugal), Portuguese, Romanian, Russian, Slovak, Swedish, Thai, Turkish, Vietnamese, Chinese (Simplified), Chinese (Traditional), Hindi.

## Custom categories

Setting up custom categories enables you to configure interactive notification categories along with their actions. 

Maximum of four (4) actions are shown in the default notification mode (alert). If there are more than four action objects provided, the system displays only the first four in alert mode. When displaying banner notifications, the system displays only the first two actions for iOS 8-9. Actions are displayed in the order they've been set.

### Configuration for [App delegate composition](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-app-delegate-composition) approach of integrating Mobile Messaging SDK.

In order to provide custom notification categories call the `withInteractiveNotificationCategories:` method within the constructor chain while starting the Mobile Messaging session
```swift
//Swift
var session = MobileMessaging.withApplicationCode(<#application code#>, notificationType: <#notification types#>)
		
let cancelAction = MMNotificationAction(identifier: "cancel",
		                        title: "Cancel",
		                        options: [.destructive, .authenticationRequired])
		
let shareAction = MMNotificationAction(identifier: "share",
		                       title: "Share",
		                       options: [.foreground, .authenticationRequired])
if let cancelAction = cancelAction,
   let shareAction = shareAction,
   let category = MMNotificationCategory(identifier: "category_share_cancel",
					actions: [shareAction, cancelAction]) {
	session = session?.withInteractiveNotificationCategories([category])
}
session?.start()
```

### Configuration for [App delegate inheritance](https://github.com/infobip/mobile-messaging-sdk-ios#app-delegate-inheritance) approach of integrating Mobile Messaging SDK.

In order to provide custom notification categories override the `interactiveNotificationCategories` in your Application Delegate which is inherited from `MobileMessagingAppDelegate`

```swift
//Swift
override var interactiveNotificationCategories: Set<MMNotificationCategory>? {
	guard let cancelAction = MMNotificationAction(identifier: "cancel",
		                                      title: "Cancel",
		                                      options: [.destructive, .authenticationRequired]),
	      let shareAction = MMNotificationAction(identifier: "share",
			                              title: "Share",
			                              options: [.foreground, .authenticationRequired]),
	      let category = MMNotificationCategory(identifier: "category_share_cancel",
			                            actions: [shareAction, cancelAction]) else {
				return nil
		}
	return [category]
}
```

<center><img height=200 src="Images/Interactive_Share_Cancel.png?raw=true" alt="Share and Cancel buttons in Notification"/></center>

> ### Note
> For iOS 10, minimal context currently not supported, so in banner notification only default buttons will be displayed.

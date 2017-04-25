Mobile Messaging SDK is designed to provide notification content to the application as soon as possible, even if notification arrives when application is on the background or on not running state.

To accomplish this, all notifications include content-available key with it's value set to 1 ([Apple Notifications Payload](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/PayloadKeyReference.html#//apple_ref/doc/uid/TP40008194-CH17-SW1)). 
This means that new content is available and system can run application in the background (or wake it up into the background) so that application can begin downloading the new content right away ([Apple Background Execution Documentation](https://developer.apple.com/library/content/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/BackgroundExecution/BackgroundExecution.html)).

> ### Notice 
> To support this, Remote notifications option from the Background modes section of the Capabilities tab should be enabled in your Xcode project.

When the system wakes the app in the background (or launches it into the background), Mobile Messaging SDK immediately starts notification handling, reports it's delivery and performs fetch of undelivered notifications ([Message fetching](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-can-I-be-sure-that-message-is-delivered%3F)). These operations are performed quickly with one request to the server and do not spend much resources.

When notification handling finished, Mobile Messaging SDK execute provided by the system completion handler block, passing the result that indicates whether new notifications were fetched ([UIBackgroundFetchResult](https://developer.apple.com/reference/uikit/uibackgroundfetchresult)). Execution of this block tells the system that it can move application back to the suspended state and evaluate its power usage.

You can download additional content and provide custom result into completion handler block. To achieve this integrate library via [app delegate composition](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-app-delegate-composition), in AppDelegate file find [application(_:didReceiveRemoteNotification:fetchCompletionHandler:)](https://developer.apple.com/reference/uikit/uiapplicationdelegate/1623013-application) and use example:
```swift
func application(_ application: UIApplication, 
	           didReceiveRemoteNotification userInfo: [AnyHashable: Any], 
	           fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
		
        let customCompletionHandler: (UIBackgroundFetchResult) -> Void = 
           { (result) in
                //...
		//download operation can be initialed here
                //...
		let customResult = <# either .noData, .newData or .failed in accordance of the result of download #>
		completionHandler(customResult)
	   }
	MobileMessaging.didReceiveRemoteNotification(userInfo, fetchCompletionHandler: customCompletionHandler)
}
```
Or you can use [DispatchGroup](https://developer.apple.com/reference/dispatch/dispatchgroup) and start custom download operation simultaneously with Mobile Messaging SDK message handling.

> ### Notice
> Apple will not wake up your application, when content-available notification arrives, in following cases:
> 1. Application was killed by the user, it prevents the application from being launched when a content-available notification is received.
> 2. Low power mode enabled, it's cut background activities.
> 3. In order to increase the devices battery life, system can not wake up your application when background notification is received.
>
> If notification contains either an alert, badge, or sound, it still will be displayed.





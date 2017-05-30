With the new iOS 10 you can attach a static or animated (GIF) image, or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.


### Creating a new Notification Service Extension

1. Add a new Notification Service Extension target to your project (Xcode: File -> New -> Target):
<center><img src="Images/NotificationServiceExtensions/001.png?raw=true" alt="Create a new target"/></center>

2. Embed the extension target in your application:
<center><img src="Images/NotificationServiceExtensions/002.png?raw=true" alt="Create a new target"/></center>

3. Set the Deployment Target 10.0 for the newly created target (Xcode: select the target -> "General" tab):
<center><img src="Images/NotificationServiceExtensions/003.png?raw=true" alt="Create a new target"/></center>


### Setting up App IDs

1. Create a separate App ID for the notification extension on Apple Developer portal (https://developer.apple.com/account/ios/identifier/bundle).

2. Create a new App Group with unique **App Group ID**, remember this ID for further integration steps (https://developer.apple.com/account/ios/identifier/applicationGroup).

3. Enable the newly created App Group for both, the extension App ID and your main application App ID, by editing them:
<center><img src="Images/NotificationServiceExtensions/004.png?raw=true" alt="Create a new target"/></center>

4. Enable the App Groups capability for both extension and application targets by turning on the switch control and marking the checkbox for the appropriate App Group that you've created in pt.2  (Xcode: select the target -> Capabilities tab)
<center><img src="Images/NotificationServiceExtensions/005.png?raw=true" alt="Create a new target"/></center>


### Setting up dependencies

> ### Notice 
> It's strongly recommended to have the latest version of CocoaPods (1.2.1+).

1. Modify your Podfile as follows:
```ruby
target 'YourMainAppTarget' do
    pod 'MobileMessaging'
     
    target 'YourNotificationServiceExtension' do
        inherit! :search_paths
    end
end
```
Run `pod update` from Terminal.

2. Link the "MobileMessaging.framework" with your Notification Service Extension manually (Xcode: select the target, go to "Build Phases" tab -> "Link Binary With Libraries" section). This step is here because of a known [CocoaPods issue](https://github.com/CocoaPods/CocoaPods/issues/5708).
<center><img src="Images/NotificationServiceExtensions/006.png?raw=true" alt="Create a new target"/></center>


### Code modifications

1. Use the following sample code for your extension (fill in the placeholders with your MobileMessaging Application Code and App Group ID, that you've created previously):
```swift
//
//  NotificationService.swift
//  NotificationServiceExtension
//
 
import UserNotifications
import MobileMessaging
 
class NotificationService: UNNotificationServiceExtension {
 
    var contentHandler: ((UNNotificationContent) -> Void)?
    var content: UNMutableNotificationContent?
 
    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        self.content = (request.content.mutableCopy() as? UNMutableNotificationContent)
        MobileMessagingNotificationServiceExtension.startWithApplicationCode(<# your application code #>, appGroupId: <# your app group identifier #>)
        MobileMessagingNotificationServiceExtension.didReceive(request, withContentHandler: contentHandler)
    }
 
    override func serviceExtensionTimeWillExpire() {
        MobileMessagingNotificationServiceExtension.serviceExtensionTimeWillExpire()
        if let contentHandler = contentHandler, let bestAttemptContent =  content {
            contentHandler(bestAttemptContent)
        }
    }
}
```

2. Pass your App Group ID to the MobileMessaging SDK within your main application.
Code examples for either "app delegate inheritance" way (override the `appGroupId` variable returning your App Group ID):
```swift
//
//  AppDelegate.swift
//  MobileMessaging
//
 
import UIKit
import MobileMessaging
 
@UIApplicationMain
class AppDelegate: MobileMessagingAppDelegate {
    var window: UIWindow?
 
    override var appGroupId: String { return <# your app group identifier #> }
 
    override var applicationCode: String { return "<# your application code #>" }
 
    override var userNotificationType: UIUserNotificationType { return [.alert, .sound] }
}
```

or for "app delegate composition" way (use additional `withAppGroupId(<# your app group identifier #>)` constructor method):
```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
    MobileMessaging.withApplicationCode(<# your application code #>, notificationType: <# for example [.Alert, .Sound] #>)?.withAppGroupId(<# your app group identifier #>)?.start()
    ...
}
```

> ### Notice
> If you are facing with the following error in your console:
> `[User Defaults] Failed to read values in CFPrefsPlistSource<0xXXXXXXX> (Domain: ..., User: kCFPreferencesAnyUser, ByHost: Yes, Container: (null)): Using kCFPreferencesAnyUser with a container is only allowed for SystemContainers, detaching from cfprefsd`
> you can shut the warning up by passing a prefixed (with your Team ID) App Group ID to Mobile Messaging SDK as follows: `MobileMessaging.withApplicationCode(<# your application code #>, notificationType: <# for example [.Alert, .Sound] #>)?.withAppGroupId("9S95Y6XXXX.group.com.mobile-messaging.notification-service-extension")?.start()`
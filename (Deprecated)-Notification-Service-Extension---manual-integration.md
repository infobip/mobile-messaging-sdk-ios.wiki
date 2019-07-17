> ## Disclaimer
> This documentation describes the manual process of integration of Mobile Messaging Notification Service Extension. This way of integration is deprecated in favor of automated integration using `mmine` toolset. For more details see [Delivery improvements and rich content notifications](Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10)
---
- [Creating a new Notification Service Extension](#creating-a-new-notification-service-extension)
- [Setting up App IDs](#setting-up-app-ids)
- [Setting up Xcode project](#setting-up-xcode-project)
  * [Notification Extension code modifications](#notification-extension-code-modifications)
- [Troubleshooting](#troubleshooting)

With the new iOS 10 you can attach a static or animated (GIF) image (see [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) for more details), or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.


## Creating a new Notification Service Extension

1. Add a new Notification Service Extension target to your project (Xcode: File -> New -> Target):
<center><img src="Images/NotificationServiceExtensions/001.png?raw=true" alt="Create a new target"/></center>

2. Embed the extension target in your application:
<center><img src="Images/NotificationServiceExtensions/002.png?raw=true" alt="Create a new target"/></center>

3. Set the Deployment Target 10.0 for the newly created target (Xcode: select the target -> "General" tab):
<center><img src="Images/NotificationServiceExtensions/003.png?raw=true" alt="Create a new target"/></center>


## Setting up App IDs

1. Create a new App Group with unique **App Group ID**, remember this ID for further integration steps (https://developer.apple.com/account/ios/identifier/applicationGroup).

2. Ignore this step if you use automatic signing management ("Automatically manage signing" option is enabled for the notification extensions target). Create a separate Explicit App ID for the notification extension on Apple Developer portal (https://developer.apple.com/account/ios/identifier/bundle).

3. Ignore this step if you use automatic signing management ("Automatically manage signing" option is enabled for the notification extensions target). Enable the newly created App Group (p.1) for both, the extension App ID and your main application App ID, by editing them:
<center><img src="Images/NotificationServiceExtensions/004.png?raw=true" alt="Create a new target"/></center>

4. Enable the App Groups capability for both extension and application targets by turning on the switch control and marking the checkbox for the appropriate App Group that you've created in pt.2  (Xcode: select the target -> Capabilities tab):
<center><img src="Images/NotificationServiceExtensions/005.png?raw=true" alt="Create a new target"/></center>

## Setting up Xcode project

> ### Notice 
> It's strongly recommended to have the latest version of CocoaPods.

1. Install MobileMessaging SDK by specifying the dependency in your Podfile as follows:

    ```ruby
    use_frameworks!
    target 'YourMainAppTarget' do
        pod 'MobileMessaging'
         
        target 'YourNotificationServiceExtension' do
            inherit! :search_paths
        end
    end
    ```
    Run `pod update` from Terminal to install/update the dependencies.

2. Put your App Group ID in the info.plist file as a value of `com.mobilemessaging.app_group` key:
<center><img src="Images/NotificationServiceExtensions/app_group_plist.png?raw=true" alt="Put your App Group ID in plist.info file"/></center>

### Notification Extension code modifications

Use the following code for your extension source file. Don't forget to fill in the placeholders with your Push Application Code:
```swift
//  NotificationService.swift

import UserNotifications
import MobileMessaging

@available(iOS 10.0, *)
class NotificationService: UNNotificationServiceExtension {

    var contentHandler: ((UNNotificationContent) -> Void)?
    var originalContent: UNNotificationContent?

    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        self.originalContent = request.content
        MobileMessagingNotificationServiceExtension.startWithApplicationCode(<# put your Application Code here #>)
        MobileMessagingNotificationServiceExtension.didReceive(request, withContentHandler: contentHandler)
    }

    override func serviceExtensionTimeWillExpire() {
        MobileMessagingNotificationServiceExtension.serviceExtensionTimeWillExpire()
        if let originalContent = originalContent {
            contentHandler?(originalContent)
        }
    }
}
```

> ### Notice
> If you are facing with the following error in your console:
> `[User Defaults] Failed to read values in CFPrefsPlistSource<0xXXXXXXX> (Domain: ..., User: kCFPreferencesAnyUser, ByHost: Yes, Container: (null)): Using kCFPreferencesAnyUser with a container is only allowed for SystemContainers, detaching from cfprefsd`.
>
> Although this warning doesn't mean that our code doesn't work, you can shut it up by prefixing your App Group ID with a Team ID of a certificate that you are signing the build with. For example: `"9S95Y6XXXX.group.com.mobile-messaging.notification-service-extension"`. The App Group ID itself doesn't need to be changed though.

## Troubleshooting

1. While developing, make sure you run the project right way. You should build and run the extension's scheme as follows:

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/1. scheme-list.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/2. edit-scheme.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/3. app-executable.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/4. run-extension.png?raw=true"/></center>

2. Make sure your extension allows arbitrary loads from non-secure sources (i.e. images from non-https (http) sources). In order to allow your extension to load from non-secure sources, append the following settings in your extensions Info.plist:

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/ats.png?raw=true"/></center>
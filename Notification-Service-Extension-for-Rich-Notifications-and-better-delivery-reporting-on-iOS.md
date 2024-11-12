- [Setting up App Group ID for an App ID](#setting-up-app-group-id-for-an-app-id)
- [Setting up Xcode project](#setting-up-xcode-project)
- [Customising the push notification content](#customising-the-push-notification-content)
- [App icon badge count](#app-icon-badge-count)
- [Troubleshooting](#troubleshooting)

In order to achieve full control over the push notification content that is displayed to the users, and offer [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) actions, you need a Notification Service Extension. With it you'll be able to attach static or animated (GIF) images, or even a video, to push notifications, as well as modifying the notification text content prior to showing it to the user. But what is more important: Notification Service Extensions can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. 

In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

## Requirements

* Ruby 2.3.8 or higher to run "mmine" command.

## Setting up App Group ID for an App ID

As a prerequisite, you need to register a new App Group with a unique **App Group Id** on this site: https://developer.apple.com/account/ios/identifier/applicationGroup. The App Group is needed for your application and notification extension to exchange important data via shared data container, remember this ID for further integration steps.

## Setting up Xcode project

> ### Warning
> * Please make sure you've committed all your project changes before going further!
> * If you are integrating Mobile Messaging SDK without `use_frameworks!`, check [this guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-integrate-MobileMessaging-Pod-without-%60use_frameworks!%60#notification-service-extension-integration)
> * If you are integrating Mobile Messaging SDK via Swift Package Manager, check [this guide](Integration-via-Swift-Package-Manager#Notification-Service-Extension)

1. Install and run our special Ruby Gem called "mmine", passing appropriate parameters:
    
    ```bash
    $ sudo gem install mmine
    $ mmine integrate \
    --application-code <your Push Application Code from Infobip portal> \
    --project <absolute path to your Xcode project (.xcodeproj file)> \
    --app-group <your App Group Id from previous section> \
    --target <name of your projects main target>
    ```
    This tool will automatically integrate Mobile Messaging Notification Extension into your Xcode project. Your Application Code will be automatically injected into `NotificationService.swift` source file as a hardcoded string parameter for `MobileMessagingNotificationServiceExtension.startWithApplicationCode(_)` method call.

> ### Notice
> Further steps applicable if you use Cocoapods to integrate MobileMessaging SDK.
> If you use Carthage, next steps are on [Integration via Carthage](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-Carthage) page.

2. Add settings for `MobileMessagingNotificationExtension` target to your Podfile as follows:

    > ### Notice 
    > It's strongly recommended to have the latest version of CocoaPods.

    ```ruby
    use_frameworks!
    target 'YourProjectsMainTarget' do
        pod 'MobileMessaging'
         
        target 'MobileMessagingNotificationExtension' do
            inherit! :search_paths
        end
    end
    ```

3. Run `pod update` from Terminal.

> ### Notice
> If you are facing with the following error in your console:
> `[User Defaults] Failed to read values in CFPrefsPlistSource<0xXXXXXXX> (Domain: ..., User: kCFPreferencesAnyUser, ByHost: Yes, Container: (null)): Using kCFPreferencesAnyUser with a container is only allowed for SystemContainers, detaching from cfprefsd`.
>
> Although this warning doesn't mean that our code doesn't work, you can shut it up by prefixing your App Group ID with a Team ID of a certificate that you are signing the build with. For example: `"9S95Y6XXXX.group.com.mobile-messaging.notification-service-extension"`. The App Group ID itself doesn't need to be changed though.

## Customising the push notification content

Originally, your newly created NotificationServiceExtension looks like this:

```swift
class NotificationService: UNNotificationServiceExtension {

    var contentHandler: ((UNNotificationContent) -> Void)?
    var originalContent: UNNotificationContent?

    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        self.originalContent = request.content
        MobileMessagingNotificationServiceExtension.startWithApplicationCode(<# here is your Application Code #>)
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

But you can alter the title and body texts of the notifications, for example applying localised strings of your own, as follows:

```swift
class NotificationService: UNNotificationServiceExtension {

    var contentHandler: ((UNNotificationContent) -> Void)?
    var originalContent: UNNotificationContent?

    override func didReceive(_ request: UNNotificationRequest, withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void) {
        self.contentHandler = contentHandler
        self.originalContent = request.content
        MobileMessagingNotificationServiceExtension.startWithApplicationCode(<# here is your Application Code #>)
        MobileMessagingNotificationServiceExtension.didReceive(
            content: customiseContentFor(request.content),
            withContentHandler: contentHandler)
    }

    private func customiseContentFor(_ content: UNNotificationContent) -> UNNotificationContent {
        guard let customContent = content.mutableCopy() as? UNMutableNotificationContent else {
            return content
        }
        customContent.title = "This is your custom push notification title"
        customContent.body = "This is your custom push notification body text. You can localise it or apply any logic according to your needs"
        return customContent
    }

    override func serviceExtensionTimeWillExpire() {
        MobileMessagingNotificationServiceExtension.serviceExtensionTimeWillExpire()
        if let originalContent = originalContent {
            contentHandler?(originalContent)
        }
    }
}
```

## App icon badge count

On iOS, you have full control on the notification badge count (the red indicator with a number in your app's icon). This number is meant to indicate "unread messages", but with a meaning and logic that depends on your app's use case. For example, you may want to receive a single push notification with a badge count of "25", indicating 25 unread messages exist, or you may want to increase the count for each push notification individually. It is up to you if you want to rely in the push notification badge value (which does not accumulate), or prefer to handle the counting yourself. An example of local count handling is shown in our [example app](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExample/NotificationExtension/NotificationService.swift), and would follow these steps:

**Step 1: increase the count when a push notification arrives**

There are several ways to achieve this:
* Using a notification service extension, as explained in this page, that will work even when your app is not running, not even in background. This is the recommended and most reliable option.
* Through the [library event](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events) MMNotificationInAppChatUnreadMessagesCounterUpdated.
* If you are using InAppChat, through MMInAppChatDelegate's didUpdateUnreadMessagesCounter(_ count: Int) method

**Step 2:**
Once you have the new count value, you need to apply it as follows:

```swift
 if #available(iOS 16.0, *) {
     UNUserNotificationCenter.current().requestAuthorization(options: .badge) { (authorised, error) in
         guard authorised, error == nil else { return }
         UNUserNotificationCenter.current().setBadgeCount(newValue, withCompletionHandler: { error in
             // you can ignore or handle the error here as you need
         })
     }
 } else {
     UIApplication.shared.applicationIconBadgeNumber = newValue // Note: badge count in older iOS versions need to use this UIApplication method, that CANNOT be used in notification service extensions, only in parent apps
 }
```

**Step 3:**

Reset the count to zero when you want, for example when your app goes to foreground, or when a specific view or "mark as seen" button has been tapped. 

**Note:**

If you expect the badge count to arrive within the data of the push notifications themselves, you can simply initialise the SDK accepting "badge" notification type, among others. That way, your app icon badge number will be refreshed/overwritten with each push. You can combine all of these strategies based on your needs.

```swift
MobileMessaging.withApplicationCode("<your actual app code>",
                    notificationType: MMUserNotificationType(options: [.badge, .alert, .sound]))?
                .start()
```

## Troubleshooting

1. While developing, make sure you run the project right way. You should build and run the extension's scheme as follows:

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/1. scheme-list.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/2. edit-scheme.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/3. app-executable.png?raw=true"/></center>

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/4. run-extension.png?raw=true"/></center>

2. Make sure your extension allows arbitrary loads from non-secure sources (i.e. images from non-https (http) sources). In order to allow your extension to load from non-secure sources, append the following settings in your extensions Info.plist:

<center><img src="Images/NotificationServiceExtensions/Troubleshooting/ats.png?raw=true"/></center>
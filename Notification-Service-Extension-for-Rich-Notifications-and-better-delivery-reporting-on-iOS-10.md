- [Creating a new Notification Service Extension](#creating-a-new-notification-service-extension)
- [Setting up App Group ID for an App ID](#setting-up-app-group-id-for-an-app-id)
- [Setting up Xcode project](#setting-up-xcode-project)
  * [Native iOS project](#native-ios-project)
  * [Cordova iOS project](#cordova-ios-project)
- [Notification Extension code modifications](#notification-extension-code-modifications)
- [Troubleshooting](#troubleshooting)

With the new iOS 10 you can attach a static or animated (GIF) image (see [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) for more details), or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

## Setting up App Group ID for an App ID

As a prerequisite, you need to register a new App Group with a unique **App Group Id** on this site: https://developer.apple.com/account/ios/identifier/applicationGroup. The App Group is needed for your application and notification extension to exchange important data via shared data container, remember this ID for further integration steps.

## Setting up Xcode project

### Native iOS project

> ### Notice 
> It's strongly recommended to have the latest version of CocoaPods.

1. Install and run our special Ruby Gem called "mmine", passing appropriate parameters:
    
    ```bash
    $ sudo gem install mmine
    $ mmine integrate --application-code <Application Code from Infopip Portal> --project <path to your Xcode project> --app-group <your App Group Id from previous section> --target <name of your projects main target>
    ```
    This tool will automatically integrate Mobile Messaging Notification Extension into your Xcode project.

2. Modify your Podfile replacing _YourProjectsMainTarget_ with actual value as follows:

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

### Cordova iOS project

1. Go to Notification Extension target' Build Settings tab and specify the following settings:

`Framework Search Paths`: `"$SRCROOT/$PROJECT/Plugins/com-infobip-plugins-mobilemessaging"`
<center><img src="Images/NotificationServiceExtensions/extension_framework_search_paths.png?raw=true" alt="Framework Search Paths"/></center>

`Runpath Search Paths`: `@executable_path/../../Frameworks`
<center><img src="Images/NotificationServiceExtensions/extension_runpath_search_paths.png?raw=true" alt="Runpath Search Paths"/></center>

2. Go to Notification Extension target' General tab and link the Notiication Extension target with the `libCordova.a` library:
<center><img src="Images/NotificationServiceExtensions/notification_extension_link_cordova_lib.png?raw=true" alt="Linking with Notification Extension with Cordova library"/></center>

3. Provide MobileMessaging plugin with your App Group ID:

    ```javascript
    onDeviceReady: function() {
        ...
        MobileMessaging.init({
                applicationCode: < your application code >,
                notificationExtensionAppGroupId: < your App Group ID >
                ...
                });
        ...
    }
    ```

## Notification Extension code modifications

Use the following code for your extension source file (fill in the placeholders with your MobileMessaging Application Code and App Group ID, that you've created previously):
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
        MobileMessagingNotificationServiceExtension.startWithApplicationCode(<# your application code #> , appGroupId: <# your App Group ID #>)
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
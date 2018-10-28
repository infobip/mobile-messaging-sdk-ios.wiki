- [Creating a new Notification Service Extension](#creating-a-new-notification-service-extension)
- [Setting up App IDs](#setting-up-app-ids)
- [Setting up Xcode project](#setting-up-xcode-project)
  * [Native iOS project](#native-ios-project)
  * [Cordova iOS project](#cordova-ios-project)
- [Troubleshooting](#troubleshooting)

With the new iOS 10 you can attach a static or animated (GIF) image (see [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) for more details), or even a video to push notifications as well as modify the notification content prior to show it to the user. But what is more important for us is that with the Notification Service Extensions we can run arbitrary code in background even if your main application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting. In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

## Setting up App Group ID for an App ID

As a prerequisite, you need to register a new App Group with a unique **App Group Id** on this site: https://developer.apple.com/account/ios/identifier/applicationGroup. The App Group is needed for your application and notification extension to exchange important data via shared data container, remember this ID for further integration steps.

## Setting up Xcode project

### Native iOS project

> ### Disclaimer
> Please make sure you've committed all your project changes before going further!

1. Install and run our special Ruby Gem called "mmine", passing appropriate parameters:
    
    ```bash
    $ sudo gem install mmine
    $ mmine integrate \
    --application-code <your Push Application Code from Infobip portal> \
    --project <path to your Xcode project> \
    --app-group <your App Group Id from previous section> \
    --target <name of your projects main target>
    ```
    This tool will automatically integrate Mobile Messaging Notification Extension into your Xcode project. Your Application Code will be automatically injected into `NotificationService.swift` source file as a hardcoded string parameter for `MobileMessagingNotificationServiceExtension.startWithApplicationCode(<application code>)` method call. Please note that it is not very secure to keep the API key (Application Code is an API key in fact) hardcoded so if the security is a crucial aspect, consider obfuscating the Application Code string (we can recommend [UAObfuscatedString](https://github.com/UrbanApps/UAObfuscatedString) for string obfuscation).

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

### Cordova iOS project

> ### Disclaimer
> Please make sure you've committed all your project changes before going further!

First, you have to [add the latest version of plugin `com-infobip-plugins-mobilemessaging`](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/README.md#quick-start-guide) if you haven't yet.
1. Just run `cordova prepare` providing special parameters as follows. This feature is in beta stage currently, so please let us know if you have any build or App Store submission issues:
    
    ```bash
    $ cordova prepare \
      --APPLICATION_CODE=<your Push Application Code from Infobip portal> \
      --APP_GROUP=group.com.mobile-messaging.notification-service-extension \
      --PROJECT=<path to your Xcode project (.xcodeproj file) > \
      --TARGET=<name of your projects main target>
    ```
    These parameters will trigger a script that will automatically integrate Mobile Messaging Notification Extension into your Xcode project. Your Application Code will be automatically injected into `NotificationService.swift` source file as a hardcoded string parameter for `MobileMessagingNotificationServiceExtension.startWithApplicationCode(<application code>)` method call. Please note that it is not very secure to keep the API key (Application Code is an API key in fact) hardcoded so if the security is a crucial aspect, consider obfuscating the Application Code string (we can recommend [UAObfuscatedString](https://github.com/UrbanApps/UAObfuscatedString) for string obfuscation).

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
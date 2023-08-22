[Swift Package Manager](https://www.swift.org/package-manager/) integration is supported since [10.22.0 version](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/10.22.0) of the Mobile Messaging SDK. 

## Requirements
- Requires Xcode 14.1 or above
- [iOS 12.0+](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Package.swift#L8)

## Installation
> ### Notice
> If you previously used CocoaPods, remove pods from project `pod deintegrate` and [integrate Notification Service Extension with SPM option](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-Swift-Package-Manager#notification-service-extension)

In Xcode select `File->Add Packages...`

<img src="Images/SPM/swiftpackage_step1.png?raw=true">

Search for the Mobile Messaging Swift Package using repository's URL `https://github.com/infobip/mobile-messaging-sdk-ios.git`, set the **Dependency Rule** to `Up to Next Major Version`, then, select `Add Package`.

<img src="Images/SPM/swiftpackage_step2.png?raw=true">

> ### Notice
> May be needed to add your GitHub account to the Xcode, to be able to search though repo's URLs. It can be added in `Xcode->Settings->Accounts`

Choose modules, which you want to add to your application.

<img src="Images/SPM/swiftpackage_step3.png?raw=true">

After that, it should be possible to use all added modules in the application as usual, just by importing the module you'd like to use:

```swift
import MobileMessaging
import MobileMessagingLogging
import MobileMessagingGeofencing
import MobileMessagingInbox
import InAppChat
import WebRTCUI
```
This is how project looks like after adding swift package:
<img src="Images/SPM/swiftpackage_step4.png?raw=true">

### Notification Service Extension

For more information on Notification Service Extension and how it improves push notifications delivery check [this documentation](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10).

To integrate Notification Service Extension automatically, install latest version of [mmine Ruby Gem](https://github.com/infobip/mobile-messaging-mmine) and run `integrate` command with the following parameters (`--spm` is for adding `MobileMessaging` module automatically to Notification Service Extension dependencies):
```
$ sudo gem install mmine
$ mmine integrate \
--application-code <your Push Application Code from Infobip portal> \
--project <absolute path to your Xcode project (.xcodeproj file)> \
--app-group <your App Group Id from previous section> \
--target <name of your projects main target> \
--spm
```


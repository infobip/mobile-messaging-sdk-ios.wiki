
# How to run example application

## Prepare application configuration in portal
As the first step, you will need to have an Application with Push enabled set up in Infobip Portal for your account. If you already have it, then you can skip this section, otherwise:
1. Prepare your App ID, provisioning profiles and APNs certificate ([APNs Certificate Guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/APNs-Certificate-guide)).
2. Prepare your Infobip account (https://portal.infobip.com/push/applications) to get your Application Code:
	1. [Create new application](https://www.infobip.com/docs/mobile-app-messaging/create-mobile-application-profile) on Infobip Push portal.
	2. Navigate to your Application where you will get the Application Code.
	3. Mark the "Available on iOS" checkbox.
	4. Click on "UPLOAD" under "APNS Certificates" and locate the .p12 certificate you exported from your Keychain earlier.

    <center><img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/CUPCertificate.png?raw=true" alt="CUP Settings"/></center>

## Run example application in Xcode
First you will need to clone the SDK repository and install all dependencies for the app. So please go into `Example` directory and run `pod install`:
```
$ cd infobip-mobile-messaging-ios/Example
$ pod install
```

Now open `MobileMessagingExample.xcworkspace` and add your application code to `AppDelegate.swift`:
```swift
MobileMessaging
    .withApplicationCode("your-application-code", notificationType: .alert)?
    .start()
```

To setup application code for [Notification Service Extension](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10) add your application code to `NotificationServise.swift`: 
```swift
MobileMessagingNotificationServiceExtension.startWithApplicationCode("your-application-code")
```

Then you can run the application on real device. Once application starts, you will be able to send and receive messages.

## Use-cases implemented in Example application

### Push messages

Received push messages will be displayed in list.

<center><img width="300px" src="Images/ExampleApp/MessagesList.png?raw=true" alt="Messages list"/></center>

### Deeplink

Deeplink handling as described in [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

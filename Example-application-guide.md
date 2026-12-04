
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
First you will need to clone the SDK repository and open the example project. Its dependencies are Swift packages, so Xcode resolves them automatically when the project is opened:
```
$ git clone https://github.com/infobip/mobile-messaging-sdk-ios.git
$ open mobile-messaging-sdk-ios/Example/MobileMessagingExample.xcodeproj
```

> ### Notice
> Before SDK version 16.0.0, the example application used CocoaPods (**DEPRECATED**). For those versions, go into the `Example` directory, run `pod install` and open `MobileMessagingExample.xcworkspace` instead:
> ```
> $ cd mobile-messaging-sdk-ios/Example
> $ pod install
> ```

Then add your application code to `AppDelegate.swift`:
```swift
MobileMessaging
    .withApplicationCode("your-application-code", notificationType: .alert)?
    .start()
```

Then you can run the application on real device. Once application starts, you will be able to send and receive messages.

## Use-cases implemented in Example application

### Push messages

Received push messages will be displayed in list.

<center><img width="300px" src="Images/ExampleApp/MessagesList.png?raw=true" alt="Messages list"/></center>

### Deeplink

Deeplink handling as described in [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

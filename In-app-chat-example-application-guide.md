
# How to run in-app chat example application

## Prepare application configuration in portal
As the first step, you will need to configure your mobile application profile and link it with the widget configuration as described in [Mobile In-App Chat Quick Start](https://www.infobip.com/docs/live-chat/mobile-in-app-chat-quick-start)

## Run example application in Xcode
First you will need to clone the SDK repository and install all dependencies for the app. So please go into `Example` directory and run `pod install`:
```
$ cd infobip-mobile-messaging-ios/ChatExample
$ pod install
```

Now open `MobileChatExample.xcworkspace` and add your application code to `AppDelegate.swift`:
```swift
MobileMessaging
    .withApplicationCode("your-application-code", notificationType: .alert)?
    .withInAppChat()
    .start()
```

Then you can run the application on real device.
In-app Chat Example application demonstrates different possible ways of showing in-app chat screen. You can click buttons on the first screen to check the differences.


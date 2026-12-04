
# How to run in-app chat example application

Within the SDK we offer the [ChatExample](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/ChatExample), a stand alone application for testing all available features first-hand, and for comparing its source code with yours, in case you are facing any issue in your implementation.

In order to test the `ChatExample` you need the first two steps of the [InAppChat Quick Start](https://www.infobip.com/docs/live-chat/mobile-in-app-chat-quick-start) ready, so you have a working `application code`.

Then open the `ChatExample` project. Its dependencies are Swift packages, so Xcode resolves them automatically when the project is opened:

```
$ git clone https://github.com/infobip/mobile-messaging-sdk-ios.git
$ open mobile-messaging-sdk-ios/ChatExample/MobileChatExample.xcodeproj
```

> ### Notice
> Before SDK version 16.0.0, the `ChatExample` used CocoaPods (**DEPRECATED**). For those versions, install its pods and open `MobileChatExample.xcworkspace` instead:
> ```
> $ cd mobile-messaging-sdk-ios/ChatExample
> $ pod install
> ```

Now, add your application code to `AppDelegate.swift`, here:
```swift
MobileMessaging
    .withApplicationCode("your-application-code", notificationType: .alert)?
    .withInAppChat()
    .start()
```

Then you can run the application on a real device.

Our `ChatExample` has different list of options, from the basic ways of presenting the chat (as modal, as part of a navigation controler, etc), to customising the chat, not forgetting the change of language for the UI, setting light or dark mode, etc. We invite you to play with it and discover everywhing Livechat has to offer.

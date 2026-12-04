> ### Notice
> Carthage integration is **DEPRECATED** and not supported from SDK version [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) onwards. This page applies to earlier SDK versions only. For 16.0.0 and newer, use [Swift Package Manager](Integration-via-Swift-Package-Manager).

If you use [Carthage](https://github.com/Carthage/Carthage/#readme) to manage your dependencies, just add MobileMessaging to your `Cartfile`:

```
github "infobip/mobile-messaging-sdk-ios"
```

# Carthage version 0.37.0
Starting from [Carthage](https://github.com/Carthage/Carthage/blob/master/README.md#getting-started) version 0.37.0 it's required to build XCFrameworks instead of Frameworks, information about migrating a project from framework bundles to xcframeworks provided on [Carthage github wiki](https://github.com/Carthage/Carthage/blob/master/README.md#migrating-a-project-from-framework-bundles-to-xcframeworks).

1. Build MobileMessaging.xcframework as described in [Carthage docs](https://github.com/Carthage/Carthage/blob/master/README.md#building-platform-independent-xcframeworks-xcode-12-and-above)
2. Add `MobileMessaging.xcframework` to the "Linked Frameworks and Libraries" section of your main application target
3. If you are using [MobileMessagingNotificationExtension](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10), add `MobileMessaging.xcframework` to the "Linked Frameworks and Libraries" section of `MobileMessagingNotificationExtension` target. 
4. If your application target does not contain Swift code at all, you should also set the EMBEDDED_CONTENT_CONTAINS_SWIFT build setting to “Yes”.

# Carthage version < 0.37.0
1. Build MobileMessaging.framework `carthage update --no-use-binaries` as described in [Carthage docs](https://github.com/Carthage/Carthage/blob/master/README.md#getting-started)
2. Add `MobileMessaging.framework` to the "Linked Frameworks and Libraries" section of your main application target
3. If you are using [MobileMessagingNotificationExtension](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS-10), add `MobileMessaging.framework` to the "Linked Frameworks and Libraries" section of `MobileMessagingNotificationExtension` target.
4. Include `MobileMessaging.framework` in your Carthage framework copying build phase (as described in [Carthage documentation](https://github.com/Carthage/Carthage/blob/master/README.md#if-youre-building-for-ios-tvos-or-watchos)).
5. If your application target does not contain Swift code at all, you should also set the `EMBEDDED_CONTENT_CONTAINS_SWIFT` build setting to “Yes”.
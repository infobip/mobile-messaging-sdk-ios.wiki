- [Changes in documentation](#changes-in-documentation)
- [Migration guide (from 15.x to 16.x)](#migration-guide-from-15x-to-16x)
- [Migration guide (from 14.x to 15.x)](#migration-guide-from-14x-to-15x)
- [Migration guide (from 14.3.x to 14.4.x)](#migration-guide-from-143x-to-144x)
- [Migration guide (from 14.1.x to 14.2.x)](#migration-guide-from-141x-to-142x)
- [Migration guide (from 13.x to 14.x)](#migration-guide-from-13x-to-14x)
- [Migration guide (from 13.10.x to 13.11.x)](#migration-guide-from-1310x-to-1311x)
- [Migration guide (from 13.6.x to 13.7.x)](#migration-guide-from-136x-to-137x)
- [Migration guide (from 12.x to 13.x)](#migration-guide-from-12x-to-13x)
- [Migration guide (from 12.15.x to 12.16.x)](#migration-guide-from-1215x-to-1216x)
- [Migration guide (from 11.x to 12.x)](#migration-guide-from-11x-to-12x)
- [Migration guide (from 10.x to 11.x)](#migration-guide-from-10x-to-11x)
- [Migration guide (from 9.x to 10.x)](#migration-guide-from-9x-to-10x)
- [Migration guide (from 8.x to 9.x)](Migration-guide-from-8.x-to-9.x)
- [Migration guide (from 4.x to 5.x)](Migration-guide-from-4.x-to-5.x)

## Migration guide (from 15.x to 16.x)

Starting from [version 16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0), the SDK is distributed **only via Swift Package Manager**. CocoaPods and Carthage integration is **DEPRECATED**: new SDK versions are no longer published as pods (the CocoaPods trunk becomes read-only), and the CocoaPods and Carthage documentation applies to 15.x and earlier versions only.

### 1. Remove the SDK pods

Remove the `MobileMessaging` pods (including any `MobileMessaging/...` subspecs) and the `MobileMessagingNotificationExtension` pod from your `Podfile`, including the Notification Service Extension target block that `mmine` added. Then:
- if the SDK was your only CocoaPods dependency, run `pod deintegrate` and from now on open your `.xcodeproj` instead of the `.xcworkspace`;
- otherwise, run `pod install` to remove the SDK pods and keep your other pods.

### 2. Add the Swift package

Add the package from `https://github.com/infobip/mobile-messaging-sdk-ios.git` as described in [Integration via Swift Package Manager](Integration-via-Swift-Package-Manager), with the **Dependency Rule** `Up to Next Major Version` from `16.0.0`. Choose the modules that correspond to the pods you used:

| CocoaPods (15.x and earlier) | Swift Package Manager module (16.0.0+) | Target |
| --- | --- | --- |
| `pod 'MobileMessaging'` (default, includes CocoaLumberjack) | `MobileMessaging` + `MobileMessagingLogging` | Main app |
| `pod 'MobileMessaging/Core'` | `MobileMessaging` | Main app |
| `pod 'MobileMessaging/InAppChat'` | `InAppChat` | Main app |
| `pod 'MobileMessaging/Inbox'` | `MobileMessagingInbox` | Main app |
| `pod 'MobileMessaging/WebRTCUI'` | `WebRTCUI` | Main app |
| `pod 'MobileMessagingNotificationExtension'` | `MobileMessagingNotificationExtension` | Notification Service Extension |

### 3. Update your imports

With CocoaPods, all subspecs were compiled into a single `MobileMessaging` module, so `import MobileMessaging` was enough. With Swift Package Manager each module is separate and must be imported where it is used:

| Feature | Swift | Objective-C |
| --- | --- | --- |
| Core SDK | `import MobileMessaging` | `@import MobileMessaging;` |
| In-app chat | `import InAppChat` | `@import InAppChat;` |
| Inbox | `import MobileMessagingInbox` | `@import MobileMessagingInbox;` |
| WebRTC calls and UI | `import WebRTCUI` | `@import WebRTCUI;` |
| CocoaLumberjack logging | `import MobileMessagingLogging` | `@import MobileMessagingLogging;` |

### 4. Set up logging explicitly

If you relied on the CocoaLumberjack logging of the default pod, add the `MobileMessagingLogging` module and set the logger before starting the SDK (see [How to enable SDK logging](How-to-enable-SDK-logging-for-troubleshooting-purposes#swift-package-manager)):
```swift
MobileMessaging.logger = MMLumberjackLogger(logOutput: .Console, logLevel: .Debug)
```

### 5. Re-link the Notification Service Extension

Add the `MobileMessagingNotificationExtension` module to your Notification Service Extension target (select the target, then **General > Frameworks, Libraries, and Embedded Content**), or re-run `mmine integrate` with the `--spm` flag as described in [Integration via Swift Package Manager](Integration-via-Swift-Package-Manager#notification-service-extension). Your `NotificationService.swift` keeps importing `MobileMessagingNotificationExtension`, no code changes are needed.

### 6. Plugin application delegate (React Native, Flutter, Cordova apps)

`MobileMessagingPluginApplicationDelegate` is now a Swift class in the `MobileMessaging` module, available through Swift Package Manager. Its API is unchanged: call `MobileMessagingPluginApplicationDelegate.install()` as before.
- Swift: `import MobileMessaging`.
- Objective-C: replace `#import <MobileMessaging/MobileMessagingPluginApplicationDelegate.h>` with `@import MobileMessaging;`.

`ApplicationLaunchedByNotification_Key` is still available with the same name and value:
- Swift: `import MobileMessaging` is enough.
- Objective-C: add `@import MobileMessagingObjC;` (the constant is declared there; `@import MobileMessaging;` only covers the Swift API).

### In-App messages

Since [version 16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0), you can pause the display of [In-App messages](In-app-messages) and allow it again while the app is running, for example to show them only after the user has logged in. Use `.withFullFeaturedInAppDisplayEnabled(_:)` when starting the SDK for the initial value, and `MobileMessaging.setFullFeaturedInAppDisplayEnabled(_:)` / `MobileMessaging.isFullFeaturedInAppDisplayEnabled` at runtime. While paused, only the most recent In-App message (by send time) is kept, in memory, and it is shown once the display is allowed again. No changes are needed if you don't use it: the display is allowed by default.

Other changes to In-App messages:
- An In-App message is marked as seen only when it is actually shown, no longer as soon as its content has loaded.
- A Mirror push notification with an image no longer blocks In-App messages and Mirror push notifications that are waiting to be shown.

## Migration guide (from 14.x to 15.x)

Starting from [version 15.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/15.0.0), the Notification Service Extension has been separated into a standalone module called `MobileMessagingNotificationExtension`. This lightweight module has **zero dependencies** on the main `MobileMessaging` SDK, resulting in a significantly smaller extension binary and improved extension reliability.

### What changed

- The extension no longer imports the full `MobileMessaging` SDK. Instead, it uses the standalone `MobileMessagingNotificationExtension` module.
- The `mmine` Ruby Gem (version 2.0.0+) now generates extension code that imports `MobileMessagingNotificationExtension` instead of `MobileMessaging`.
- The `--application-code` and `--static-linkage` flags have been removed from `mmine` — they are no longer needed.

### Migration steps for Swift Package Manager

After ensuring you are including the SDK version 15.0.0 or newer (In Xcode, go to **File > Packages > Update to Latest Package Versions**.), include also the following dependency in your Notification Service Extension target: `MobileMessagingNotificationExtension` (In Xcode, select your target, then **General > (scroll down) > Frameworks, Libraries, and Embedded Content**.). Then, change the import in your customised `NotificationService.swift` file:

| Old (14.x) | New (15.x) |
| --- | --- |
| `import MobileMessaging` | `import MobileMessagingNotificationExtension` |

### Migration steps for Cocoapods

#### 1. Update the SDK

**CocoaPods:**
Update your Podfile to use the latest SDK version, then run `pod update`.

#### 2. Update mmine

```bash
$ sudo gem install mmine
```

Verify you have version **2.0.0** or later:
```bash
$ gem list mmine
```

#### 3. Remove the old Notification Service Extension

In Xcode:
1. Select the `MobileMessagingNotificationServiceExtension` target in your project navigator.
2. Delete the target (select the target, press **Delete** or right-click > Delete).
3. Remove all files associated with the extension group: `NotificationService.swift`, `Info.plist`, and the `.entitlements` file.
4. If using CocoaPods, remove the extension target entry from your Podfile (the block containing `MobileMessagingNotificationExtension` or `inherit! :search_paths`), then run `pod deintegrate` followed by `pod install` to clean up stale build settings.

#### 4. Re-integrate the extension

Follow the [Delivery improvements and rich content notifications](Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS) guide to set up the new extension using `mmine integrate`.

### Custom NotificationService.swift

If you have customised your `NotificationService.swift` (e.g. modifying notification content, handling badge counts, or supporting multiple push providers), you will need to update your code after re-integration:

| Old (14.x) | New (15.x) |
| --- | --- |
| `import MobileMessaging` | `import MobileMessagingNotificationExtension` |
| `MM_MTMessage.isCorrectPayload(userInfo)` | `MobileMessagingNotificationServiceExtension.isCorrectPayload(userInfo as? [String: Any] ?? [:])` |

The `MobileMessagingNotificationServiceExtension.didReceive` and `serviceExtensionTimeWillExpire` APIs remain the same.

## Migration guide (from 14.3.x to 14.4.x)

From [version 14.4.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/14.4.0), values left as `nil` in `MMUserIdentity` are ignored in the `personalize` method. In order to nullify them, the method `saveUser` must now be used instead.

## Migration guide (from 14.1.x to 14.2.x)

At [version 14.2.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/14.2.0), the open class AnimatedImageView was renamed to MMAnimatedImageView to avoid collision with Kingfisher dependency on ObjC bridges.

## Migration guide (from 13.x to 14.x)

At [version 14.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/14.0.0), minimum deployment target changed to iOS 15.

## Migration guide (from 13.10.x to 13.11.x)

From this version, the SDK stores application code, used for API authorization, securely in the KeyChain. Because of this
`MobileMessaging.privacySettings.applicationCodePersistingDisabled` property has been removed from [`PrivacySettings`](Privacy-settings) and is not needed anymore.

## Migration guide (from 13.6.x to 13.7.x)

From this version, the JWT error codes are remapped to include `mm_code` and `mm_message`, the codes are `JWT_TOKEN_STRUCTURE_INVALID` and `JWT_TOKEN_EXPIRED`.

## Migration guide (from 12.x to 13.x)

At [version 13.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/13.0.0), minimum deployment target changed to iOS 13.

## Changes in documentation

`Basic In-App notifications` renamed to [Mirror Push notifications](Mirror-push-notifications), `Full featured in-app notifications` renamed to [In-App messages](In-App-messages).

## Migration guide (from 12.15.x to 12.16.x)
In version `12.16.0` of the SDK, the following API change was made to the `willPresentInForeground` method of the `MMMessageHandlingDelegate` protocol:
```diff
- @objc optional func willPresentInForeground(message: MM_MTMessage?, notification: UNNotification, withCompletionHandler completionHandler: @escaping (MMUserNotificationType) -> Void)
+ @objc optional func willPresentInForeground(message: MM_MTMessage?, notification: UNNotification, withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void)
```
This change allows the use of the `UNNotificationPresentationOptions.list` option introduced in iOS 14. For a detailed implementation example check [How to display messages when app is running in the foreground?](How-to-display-messages-when-app-is-running-in-the-foreground%3F)

## Migration guide (from 11.x to 12.x)

If you were using previous versions of WebRTCUI, you need to replace your setup with the new WebRTC Configuration and check the new identity modes for enabling calls. Please check the [dedicated WebRTC migration guide](WebRTC-Calls-and-UI#migration-guide) for more details.

## Migration guide (from 10.x to 11.x)

[In-App messages](In-app-messages) feature is supported since [11.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/11.0.0) version. 
This feature is disabled by default, in order to enable it check [how to enable In-App messages](In-app-messages#enabling-in-app-messages).

## Migration guide (from 9.x to 10.x)

At [version 10.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/10.0.0) minimum deployment target changed to iOS 12.


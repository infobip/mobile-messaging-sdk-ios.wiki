## Swift Package Manager
If you are using [Swift Package Manager](Integration-via-Swift-Package-Manager) to enable CocoaLumberjack logging add `MobileMessagingLogging` module.
Then, put this line before starting the Mobile Messaging SDK, specify `logOutput` and `logLevel` options:
```
MobileMessaging.logger = MMLumberjackLogger(logOutput: .Console, logLevel: .Debug)
```

To enable default logging add `MobileMessaging` module, put this line before starting Mobile Messaging SDK:
```swift
MobileMessaging.logger = MMDefaultLogger()
```

## Cocoapods
> ### Notice
> CocoaPods integration is **DEPRECATED** and not supported from SDK version [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) onwards. This section applies to earlier SDK versions only. For 16.0.0 and newer, see [Swift Package Manager](#swift-package-manager) below.

If you are using [Cocoapods](https://guides.cocoapods.org/using/getting-started.html#getting-started), by adding `pod 'MobileMessaging'` in your Podfile, CocoaLumberjack logging will be enabled automatically,
for debug builds it prints logs for the `level >= .Info` to the console, 
for release builds it saves logs for the `level >= .Warning` to the file.

If you don't want to use CocoaLumberjack logging, you can install a Core version of MobileMessaging SDK. In your `Podfile` use the following code:
```
pod 'MobileMessaging/Core'
```

Put this line before starting Mobile Messaging SDK:
```swift
MobileMessaging.logger = MMDefaultLogger()
```

## Carthage
> ### Notice
> Carthage integration is **DEPRECATED** and not supported from SDK version [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) onwards. This section applies to earlier SDK versions only. For 16.0.0 and newer, see [Swift Package Manager](#swift-package-manager) below.

If you are using [Carthage](Integration-via-Carthage), put this line before starting Mobile Messaging SDK, to enable default logger
```swift
MobileMessaging.logger = MMDefaultLogger()
```

or this, if you want to enable CocoaLumberjack logger:

```swift
MobileMessaging.logger = MMLumberjackLogger(logOutput: .Console, logLevel: .Debug)
```

## Customization

If you'd like to change logger options use [MMLogging API](https://github.com/infobip/mobile-messaging-sdk-ios/blob/68946c08a60ff0dee18676ad1cd2dace736fbbbc/Classes/Core/MMLoggingUtil.swift#L69)
```swift
MobileMessaging.logger?.logLevel = .Warning
MobileMessaging.logger?.logOutput = .File
```

Also, you can use your own logging tool by implementing the `MMLogging` protocol and setting your logger as a MobileMessaging default logger:
```swift
class CustomMagicLogger: MMLogging {
	var logOutput: MMLogOutput { ... }
	var logLevel: MMLogLevel { ... }
	var logFilePath: String? { ... }
	func sendLogs(fromViewController vc: UIViewController) { ... }
	func logDebug(message: String) { ... }
	func logInfo(message: String) { ... }
	func logError(message: String) { ... }
	func logWarn(message: String) { ... }
	func logVerbose(message: String) { ... }
}

...

MobileMessaging.logger = CustomMagicLogger()
```
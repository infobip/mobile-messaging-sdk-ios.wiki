Single user profile on Infobip Portal can have one or more mobile devices with the application installed. You might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.

Feature is provided since MM SDK version [3.8.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases).

### Setting device as primary
Set primary to **true** or **false** for the current device:
```swift
MobileMessaging.isPrimaryDevice = true
```

Or if you care about the result of operation, you can use a method with a callback:
```swift
MobileMessaging.setAsPrimaryDevice(true) { error in
    // this callback is called when the primary setting is finished synchronizing with the server
}
```

### Getting current setting
Retrieving current value of the primary setting is also possible through API:
```swift
Bool isPrimary = MobileMessaging.isPrimaryDevice
```
Single user profile on Infobip Portal can have one or more mobile devices with the application installed. You might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.

Feature is provided since MM SDK version [3.8.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases).

### Setting device as primary
Set primary to **true** or **false** for the current device:
```swift
MobileMessaging.isPrimaryDevice = true
```

Mobile Messaging SDK is responsible for syncing the primary setting with the server, that is the setting will be synchronized with the server eventually. However, if you want to track the result of the synchronization, you can use either of the following methods:
```swift
MobileMessaging.setAsPrimaryDevice(true) { error in
    // this callback is called when the primary setting is finished synchronizing with the server
}
```
or 
```swift
MobileMessaging.isPrimaryDevice = true
MobileMessaging.currentInstallation.syncPrimarySettingWithServer() { error in
    // this callback is called when the primary setting is finished synchronizing with the server
}
```

### Getting current setting
Retrieving current value of the primary setting is also possible through API:
```swift
Bool isPrimary = MobileMessaging.isPrimaryDevice
```
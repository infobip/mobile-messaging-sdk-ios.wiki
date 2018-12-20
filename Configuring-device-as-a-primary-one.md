Single user profile on Infobip Portal can have one or more mobile devices with the application installed. You might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.

### Setting device as primary
Set primary to **true** or **false** for the current device:
```swift
MobileMessaging.currentInstallation?.save(isPrimaryDevice: true) { error in
    // this callback is called upon completion
}
```
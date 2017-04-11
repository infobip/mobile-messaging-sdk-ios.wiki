MobileMessaging SDK has several options to provide different levels of users privacy for your application. The settings are represented by `PrivacySettings` class and may be accessed and modified as follows:
```swift
MobileMessaging.privacySettings.carrierInfoSendingDisabled = true
MobileMessaging.privacySettings.systemInfoSendingDisabled = true
MobileMessaging.privacySettings.applicationCodePersistingDisabled = true
MobileMessaging.privacySettings.userDataPersistingDisabled = true
```

### Descriptions
- `carrierInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the carrier information to the server. Default value is `false`.
- `systemInfoSendingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be sending the system information such as OS version, device model, application version to the server. Default value is `false`.
- `applicationCodePersistingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be persisting the application code locally. This feature is a convenience to maintain SDK viability during debugging and possible application code changes. Default value is `false`.
	> ### Notice 
	> there might be situation when you want to switch between different Application Codes during development/testing. If you disable the application code persisting (value `true`), the SDK won't detect the application code changes, thus won't cleanup the old application code related data. You should manually invoke `MobileMessaging.cleanUpAndStop()` prior to start otherwise the SDK would not detect the application code change.
- `userDataPersistingDisabled`: A boolean variable that indicates whether the MobileMessaging SDK will be persisting the [User Data](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/User-data) locally. Persisting user data locally gives you quick access to the data and eliminates a need to implement the persistent storage yourself. Default value is `false`.
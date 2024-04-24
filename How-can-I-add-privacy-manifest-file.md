Starting May 1, 2024, when you upload a new app or update the app in the App Store, you must add the app’s privacy manifest file, which should declare the types of data your application collects. 
For more details about this policy, including a list of required reason APIs and approved reasons for usage, visit [official documentation about Privacy Manifest Files](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files).

Since [12.6.2 version](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/12.6.2) MobileMessaging includes its own [privacy manifest file](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Classes/MobileMessaging/Resources/PrivacyInfo.xcprivacy).

Check the links to get detailed information of what do you need to describe additionally in your app's Privacy manifest files if you use the following features:

- [User profile](User-profile#privacy-manifest)
- [Geofencing service](Geofencing-service#privacy-manifest)
- [In-app chat](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#privacy-manifest)

> ### Notice:
> Don't forget to include the Privacy Manifest file to both targets (Main app target and Notification Service Extension target).

If you have any extra questions, you may check the Example application's Privacy manifests:

- [Example](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Example/PrivacyInfo.xcprivacy)
- [Chat Example](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExample/MobileChatExample/PrivacyInfo.xcprivacy)

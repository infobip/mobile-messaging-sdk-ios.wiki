[User Data](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/User-data) synced over MobileMessaging SDK is by default associated with a push registration stored on our server. The SDK gives you ability to log out your user with

```swift
MobileMessaging.logout(completion: { ... })
```

method, meaning that the push registration along with device specific data will remain, but user's data (such as MSISDN, first name, Custom Data, etc.) will be wiped out on both mobile device and server sides.

If you log out some user, there is no mechanism and no need to log him in again since he's already subscribed for broadcast notifications from your app, but you might want to sync new user's data that can be used for personalized targeting.

Feature is provided since MM SDK version [3.3.1](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/3.3.1).

Logout in offline mode is supported since MM SDK version [3.9.2](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/3.9.2)

## When should I log out my users?

Application users can (and probably should) be logged out if the app meets all the following conditions: 
* you leverage [User Data](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/User-data) functionality
* your application has "log out"/"sign out" feature
* you don't want a newly logged in user to be targeted by other user's data (such as MSISDN, first name, Custom Data, etc.) and receive personalized messages
* you want logged out user to still receive broadcast notifications (if not, you need to [disable push registration](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-completely-stop-or-start-receiving-push-messages))
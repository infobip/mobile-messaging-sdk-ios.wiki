[User Data](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/User-data) synced over MobileMessaging SDK is by default associated with a push registration stored on our server. The SDK gives you ability to log out your user with

```swift
MobileMessaging.currentUser?.logout(completion: { ... });
```

method, meaning that the push registration along with device specific data will remain, but user's data (such as MSISDN, first name, Custom Data, etc.) will be wiped out on both mobile device and server sides.

If you log out some user, there is no mechanism and no need to login him again since he's always subscribed for broadcast notifications from your app, but you might want to sync new user data to target messages for this user differently.

## When should I log out my users?

Application users can (and probably should) be logged out if the app meets all the foolowing conditions: 
* you leverage [User Data](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/User-data) functionality
* your application has "logout"/"signing off" feature
* you don't want a newly logged in user to be targeted by other user's data (such as MSISDN, first name, Custom Data, etc.) and receive personalized messages
* you want logged out user to still receive broadcast notifications (if not, you need to [disable push registration](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-completely-stop-or-start-receiving-push-messages))
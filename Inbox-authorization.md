This article introduces different types of authorization for Inbox functionality. Inbox persists push messages intended to be read by a particular end user. End users must be authorized, since messages won't be stored for non-authorized users. Authorized end user is an end user who has corresponding profile in Customer Profiles (formerly People) and has "external person id" assigned on that profile.

Mobile Messaging SDK provides 2 ways to request messages from the inbox:

- Without user authorization. Only for testing environment in sandbox applications
- With user authorization

## Without user authorization
This mode is supported only for "Sandbox" applications on [App Profile configuration page](https://portal.infobip.com/apps/mam/profiles) and should be used only for testing and demo purposes. It has no additional requirements and it is simple to use. Mobile Messaging SDK will provide messages to any supplied external person id. To enable this mode select the "Application code" radio button in "Inbox authorization type" section on App Profile configuration page

<center><img src="Images/InboxAuthorizationTypeApplicationCode.png" alt="Inbox authorization type - Application code"></center>

## With user authorization
This mode is more secure and should be used in production although it requires additional effort. In this mode the Mobile Messaging SDK will require a securely signed JSON Web Token (JWT) in order to pass authorization on server side. In order to enable this mode, select the "JSON Web Token (JWT)" radio button in "Inbox authorization type" section on [App Profile configuration page](https://portal.infobip.com/apps/mam/profiles)

### Expected flow
Your mobile application, using Mobile Messaging SDK, should perform the following flow during the end user login or before Inbox request:

<center><img src="Images/JwtAuthorizationFlowDiagram.png" alt="Jwt authorization flow diagram"></center>

The same JWT is used for fetching and deleting the user's Inbox messages. When the token expires, obtain a new one for the same user before calling the SDK again.

### Required structure of JWT
The required structure of the JWT and an example of how to generate it can be found in the [JSON Web Token (JWT) structure and generation example](JSON-Web-Token-(JWT)-structure-and-generation-example) article.

## Related Articles:
- [Implementation guide for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Inbox)
- [Implementation guide for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox)
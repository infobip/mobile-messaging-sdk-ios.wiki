Infobip platform creates an empty user profile as soon as device registers on the platform. You can enrich this user profile using the SDK APIs. Example below explains how to set `firstName`, `lastName`, `email` and `phoneNumber` using user personalization:

```swift
let userIdentity = UserIdentity(phones: ["79210000000"], emails: ["paolo.gavocanov@infobip.com"])
let userAttributes = UserAttributes(firstName: "Paolo", middleName: nil, lastName: "Gavocanov")
MobileMessaging.personalize(withUserIdentity: userIdentity, userAttributes: userAttributes, completion: { error in
    if let error = error {
        < handle error if not nil >
    }
})
```

> ### Notice
> Personalizing relates to user login functionality, while saving user data relates to user's app registration process as it requires non-assigned user identity. Read more [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id).

Afterwards, you should be able to find this user profile at [Infobip Portal](https://portal.infobip.com/people/people) using for example the `phones` provided via the SDK:

<center><img src="Images/SearchPerson.png" alt="Seaching for user profile"></center>

Then you can click on that user in order to see the user profile. You should see your `firstName` and `lastName` there as well as `phoneNumber` and `email` under destinations tab. Destinations should also contain the device which you were your application is installed to:

<center><img src="Images/UserProfile.png" alt="User profile"></center>

You can then click `CREATE COMMUNICATION` button in the user profile and start sending messages to this user.

You can find more details about further profiling and at [Users and installations](Users-and-installations).
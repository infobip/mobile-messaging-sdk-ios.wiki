Infobip platform creates an empty user profile as soon as device registers on the platform. You can enrich this user profile using the SDK APIs. Example below explains how to set `firstName`, `lastName`, `email` and `phoneNumber`:

```swift
if let user = MobileMessaging.getUser() {
    user.firstName = "Paolo"
    user.lastName = "Gavocanov"
    user.phones = ["79210000000"]
    user.emails = ["paolo.gavocanov@infobip.com"]

    MobileMessaging.saveUser(user, completion: { error in
        // handle error if not nil
    })
}
```

Afterwards, you should be able to find this user profile at [Infobip Portal](https://portal.infobip.com/people/people) using for example the `phones` provided via the SDK:

<center><img src="Images/SearchPerson.png" alt="Seaching for user profile"></center>

Then you can click on that user in order to see the user profile. You should see your `firstName` and `lastName` there as well as `phoneNumber` and `email` under destinations tab. Destinations should also contain the device which you were your application is installed to:

<center><img src="Images/UserProfile.png" alt="User profile"></center>

You can then click `CREATE COMMUNICATION` button in the user profile and start sending messages to this user.

You can find more details about further profiling and at [Users and installations](Users-and-installations).
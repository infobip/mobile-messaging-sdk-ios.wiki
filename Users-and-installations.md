## Table of contents
- [Terminology](#terminology)
- [Installation](#installation)
  * [Enabling/disabling push registration](#enabling-disabling-push-registration)
  * [Setting installation as primary](#setting-installation-as-primary)
  * [Custom attributes](#custom-attributes)
  * [Application User Id](#application-user-id)
- [User](#user)
  * [Personalization: phone numbers, emails and external user ID](#personalization-phone-numbers-emails-and-external-user-id)
    + [External User ID](#external-user-id)
    + [Depersonalization](#depersonalization)
    + [Personalize with force depersonalization](#personalize-with-force-depersonalization)
  * [Standard attributes](#standard-attributes)
  * [Custom attributes](#custom-attributes-1)
  * [Tags](#tags)
  * [User data storage](#user-data-storage)

## Terminology

Mobile Messaging SDK employs specific terms in order to address different type of information that you can synchronize towards Infobip Platform. You will see `User` and `Installation` terms in the SDK similarly to what you can see at [People section](https://portal.infobip.com/people/people) at Infobip Portal.

<center><img src="Images/UserAndInstallation.png" alt="Seaching for user profile"></center>

* `Installation` is a specific installation of your application. You can see it as a `Push` destination under "Destinations" tab of a user profile. A single user can have zero or more installations of different applications. You can change some specific settings of each installation of a user, add `Custom attributes` to it or do a remote `Logout` of a specific installation.
* `User` represents a single person profile with has `Standard attributes`, `Custom attributes` and `Tags` which you can set via the SDK.

Both user and installation objects being initialized once Mobile Messaging SDK successfuly started.

## Installation
`Installation` is a specific installation (or instance) of your application on a user's device. One user can have multiple installations.
You can get current installation details from server:
```swift
MobileMessaging.fetchInstallation(completion: { installation, error in
    if let error = error {
        < handle error if not nil >
    } else {
        print("installation updated: \(installation)")
    }
})
```

All the current users installations are also available under user profile:
```swift
let installations: [Installations]? = MobileMessaging.getUser()?.installations
```

### Enabling/disabling push registration
You can temporarily "disable" your installation if you don't want to receive push notifications:
```swift
if let installation = MobileMessaging.getInstallation() {
    installation.isPushRegistrationEnabled = false

    MobileMessaging.saveInstallation(installation, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

### Setting installation as primary
Since a single user profile on Infobip Portal can have one or more mobile devices with the application installed,y ou might want to mark one of such devices as a primary device and send push messages only to this device (i.e. receive bank authorization codes only on one device). For this particular use-case and other similar use-cases you can use APIs provided by Mobile Messaging SDK.
```swift
if let installation = MobileMessaging.getInstallation() {
    installation.isPrimaryDevice = true

    MobileMessaging.saveInstallation(installation, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

You can set/reset primary setting for any other installation of a current user:
```swift
let pushRegId = < Push Registration ID of another installation >
MobileMessaging.setInstallation(withPushRegistrationId: pushRegId, asPrimary: false, completion: { installations, error in
    if let error = error {
        < handle error if not nil >
    } else {
        print("installations updated: \(installations)")
    }
})
```

### Custom attributes
An `Installation` can have custom attributes in the same way as `User` does, so that you would be able to reach only a specific installation of a user.
```swift
if let installation = MobileMessaging.getInstallation() {
    installation.customAttributes = ["OneTimePasswords" : true as NSNumber]

    MobileMessaging.saveInstallation(installation, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

These custom attributes can be seen under push destination card on a portal:
<center><img src="Images/InstallationCustomAttributes.png" alt="Custom attributes of an installation"/></center>

### Application User Id
If you have a users database where every user has a unique identifier, you would leverage our External User Id API to gather and link all users devices where your application is installed. However if you have several different applications that share a common user data base you would need to separate one push message destination from another (applications may be considered as destinations here). In order to do such message destination separation, you would need to provide us with a unique Application User Id:
```swift
if let installation = MobileMessaging.getInstallation() {
    installation.applicationUserId = < your application user id >

    MobileMessaging.saveInstallation(installation, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

## User
You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and have other nice features. Library supports a set of predefined attributes as well as custom ones.

You can always get current user data from server via the SDK API. The request produce an HTTP call, so make sure to handle failures if any.
```swift
MobileMessaging.fetchUser(completion: { user, error in
    if let error = error {
        < handle error if not nil >
    } else {
        print("user updated: \(user)")
    }
})
```

### Personalization: phone numbers, emails and external user ID
Each user can have `Phone numbers`, `Emails` and `External user ID`. These fields are unique identifiers of a user profile on Infobip platform and provide capability to **personalize** any app installation with a user profile. The platform provides data grouping functions based on these parameters. For example, if two installations of a particular app will try to save the same `Phone number`, then both of them will be collected under a single user. `Phone number`, `Email` and `External user ID` are also widely used when targeting users with messages across different channels via Infobip platform.

Following restrictions apply:

* Phone number (string, https://en.wikipedia.org/wiki/E.164, i.e. `"79210000000"`)
* Email (string, format described in https://tools.ietf.org/html/rfc2822, i.e. `"user@mail.com"`)

```swift
if let user = MobileMessaging.getUser() {
    user.phones = ["79210000000"]
    user.emails = ["paolo.gavocanov@infobip.com"]
    user.externalUserId = "ExternalId"

    MobileMessaging.saveUser(user, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

Please note that `saveUser()` may return a `USER_MERGE_INTERRUPTED` error in case you provided already existing Phone number, Email or External User Id that are already taken by another existing user profile, in other words, installation with particular phone/email/externalUserId personalized with a user profile. If you really want to personalize the app installation with another existing user, i.e. merge current user with another one, please use our Personalize API:
```swift
let userIdentity = UserIdentity(phones: ["79210000000"], emails: ["paolo.gavocanov@infobip.com"], externalUserId: "ExternalId")
MobileMessaging.personalize(withUserIdentity: userIdentity, userAttributes: nil, completion: { error in
    if let error = error {
        < handle error if not nil >
    }
})
```

#### External User ID
You can use External User ID to uniquely target your user. External User ID is meant to be an ID of a user in an external (non-Infobip) service. It can be any string and can be shared across different instances of your app, so that a user with multiple devices can still be targeted as a single user of your app.

#### Depersonalization
You can `depersonalize` current installation to detach it from current user profile so that the user won't receive messages when targeted by any person attribute:
```swift
let pushRegId = < Push Registration ID of another installation >
MobileMessaging.depersonalize(completion: { status, error in
    if let error = error {
        < handle error if not nil >
    } else {
        print("installations depersonalized, status: \(status)")
    }
})
```

You also can depersonalize any installation that is personalized with the current user:
```swift
let currentUser = MobileMessaging.getUser()
let pushRegId = currentUser?.installations?.randomElement()?.pushRegistrationId
MobileMessaging.depersonalizeInstallation(withPushRegistrationId: pushRegId, completion: { installations, error in
    if let error = error {
        < handle error if not nil >
    } else {
        print("installations updated: \(installations)")
    }
})
```
**Q: When should I log out my users?**
**A: Application users can (and probably should) be logged out if the app meets all the following conditions:**
* you leverage user attributes functionality
* your application has "log out"/"sign out" feature
* you don't want a newly logged in (signed up) user to be targeted by other user's data (such as phone numbers, first name, custom attributes etc.) and receive personalized messages
* you want logged out (signed out) user to still receive broadcast notifications (if not, you need to [disable push registration](#enabling-disabling-push-registration))

#### Personalize with force depersonalization
If you want previous personalization to be reset, in other words, you want current users other installations to depersonalized, provide a special argument `forceDepersonalize`:
```swift
let userIdentity = UserIdentity(phones: ["79210000000"], emails: nil, externalUserId: nil)
let userAttributes = UserAttributes(firstName: "Paolo", middleName: nil, lastName: "Gavocanov", ...)
MobileMessaging.personalize(forceDepersonalize: true, userIdentity: userIdentity, userAttributes: userAttributes, completion: { error in
    if let error = error {
        < handle error if not nil >
    }
})
```

### Standard attributes
You can set different standard attributes of a user, such as `First name`, `Last name`, `Birthday` etc.:
```swift
if let user = MobileMessaging.getUser() {
    user.firstName = "Paolo"
    user.lastName = "Gavocanov"
    user.gender = .Male
    user.birthday = Date(fromString: "01.01.1970")

    MobileMessaging.saveUser(user, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

### Custom attributes
Apart from a list of standard attributes, each `User` can have a set of custom ones. These are commonly used to cover any use-cases about targeting and segmentation, which are not covered by the platform out of the box. Custom attributes are key (`string`) and value (`string`, `number`, `boolean` or `date`) pairs.

You can easily update custom attributes of a user with the same api:
```swift
if let user = MobileMessaging.getUser() {
    user.customAttributes = [
        "favoriteMeal"      : "pizza"   as NSString,
        "bootSize"          : 9.5       as NSNumber,
        "isSubscribed"      : true      as NSNumber
        "height"            : NSNull(), // this way data will be erased on server
        "installationDate"  : NSDate()
    ]

    MobileMessaging.saveUser(user, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

And you can get current values of the custom attributes as well:
```swift
let user = MobileMessaging.getUser()
let favoriteMeal = user?.customAttributes?["favoriteMeal"] as? NSString
let bootSize = (user?.customAttributes?["bootSize"] as? NSNumber)?.doubleValue
let isSubscribed = (user?.customAttributes?["isSubscribed"] as? NSNumber)?.boolValue
let installationDate = user?.customAttributes?["installationDate"] as? NSDate
``` 

With this data, you can segment users by using [Segments](https://portal.infobip.com/people/segments) and target them by their custom attribute values:
<center><img src="Images/TargetSubscriptions.png" alt="Create a Segment"/></center>

### Tags
You can add or remove `Tags` from users based on their preferences or interests. Using `Tags` you can easily segment users which are interested in any specific topic and send messages only to such users.
```swift
if let user = MobileMessaging.getUser() {
    user.tags = ["Promotions", "Transactions"]

    MobileMessaging.saveUser(user, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

Afterwards you will see these tags in a user profile and will be able to segment such users when sending targeted messages or campaigns.
<center><img src="Images/BroadcastByTag.png" alt="Broadcast by tag"/></center>

### User data storage
By default, user data is stored on a device, so it can be available even when the device is offline. Also, we store unreported user data, so we can automatically retry sending it to our server.
In order to change default behaviour and disable storing user data, do as follows:
```swift
MobileMessaging.privacySettings.userDataPersistingDisabled = true
```
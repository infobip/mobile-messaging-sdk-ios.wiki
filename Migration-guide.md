
# API changes
### Events API
| Old name | New name |
| --- | --- |
| MMNotificationUserDataSynced | MMNotificationUserSynced |

### Installation API
| Old API | New API |
| --- | --- |
| `MMInstallation` class | `Installation` class |
| `MMInstallation.deviceToken` | Access level changed to internal |
| `MobileMessaging.currentInstallation` (returns `MMInstallation` class) | `MobileMessaging.installation` (returns `Installation` class) |
| `MMInstallation.syncInstallationWithServer(...)` | Obsolete, see [Syncing Installation data with server](#syncing-installation-data-with-server) |
| `MMInstallation.syncPrimarySettingWithServer(...)` | Obsolete, see [Syncing Installation data with server](#syncing-installation-data-with-server) |
| `MMInstallation.syncSystemDataWithServer(...)` | Obsolete, see [Syncing Installation data with server](#syncing-installation-data-with-server) |

### User API
| Old API | New API |
| --- | --- |
| `MMUser` class | `User` class |
| `MobileMessaging.currentUser` (returns `MMUser`) | `MobileMessaging.user` (returns `User`) |
| `MMUser.msisdn` (returns `String`) | `User.phones` (returns `[String]`) |
| `MMUser.email` (returns `String`) | `User.emails` (returns `[String]`) |
| `MMUser.externalId` | Moved to `User.externalUserId` |
| `MMUser.birthdate` | Moved to `User.birthday` |
| `MMUser.predefinedData` | Obsolete, use `User` properties |
| `MMUserPredefinedDataKeys` | Obsolete, use `User` properties |
| `MMUser.customData` (returns `[String: CustomUserDataValue]`) | This functionality is now covered by `Installation.customAttributes`(sic!) (returns `[String: AttributeType]`). Historically the `MMUser.customData` was stored on the server within Destination model which is not the case now that soring custom attributes is available on Person level as well. |
| `MMUser.set(customData:forKey:)` | Obsolete, use `User.customAttributes`, see [Working with User custom attributes](#working-with-user-custom-attributes) |
| `MMUser.save(...)` | Moved to `MobileMessaging.saveUser(...)`, see [Saving new User data to the Infobip server](#saving-new-user-data-to-the-infobip-server) |
| `MMUser.fetchFromServer()` | Moved to `MobileMessaging.fetchUser(...)`, see [Fetching User data from the Infobip server](#fetching-user-data-from-the-infobip-server) |

### MobileMessaging API
| Old API | New API |
| --- | --- |
| `MobileMessaging.setAsPrimaryDevice(<value>)` | get current Installation (`MobileMessaging.Installation`), set new value to `Installation.isPrimaryDevice` property and save isntallation as described in [Saving new Installation data to the Infobip server](#saving-new-installation-data-to-the-infobip-server) |
| `MobileMessaging.disablePushRegistration` | get current Installation (`MobileMessaging.Installation`), set new value to `Installation.isPushRegistrationEnabled` property and save isntallation as described in [Saving new Installation data to the Infobip server](#saving-new-installation-data-to-the-infobip-server) |
| `MobileMessaging.isPushRegistrationEnabled` | get current Installation (`MobileMessaging.Installation`) and get `Installation.isPushRegistrationEnabled` property value |
| `MobileMessaging.isPrimaryDevice` | get current Installation (`MobileMessaging.Installation`), set/get `Installation.isPrimaryDevice` property value |


# Working with Installation data
### Retrieving locally stored values
Any property value is stored locally and can be retrieved as follows:
```swift
let pushReginstrationId = MobileMessaging.installation?.pushReginstrationId
let isPrimaryDevice = MobileMessaging.installation?.isPrimaryDevice
```

### Persisting Installation data
In order to persist user data, do as follows:
```swift
if let installation = MobileMessaging.installation {
    installation.phones = ["79210000000"]
    MobileMessaging.persistInstallation(installation)
}
```

### Fetching Installation data from the Infobip server
```swift
MobileMessaging.fetchInstallation(completion: { installation, error in
    let pushReginstrationId = installation?.pushReginstrationId
    let isPrimaryDevice = installation?.isPrimaryDevice
    < handle error if needed >
})
```
Once successfuly fetched, installation data is persisted locally by MobileMessaging SDK. If server request has been failed, locally stored installation object will be returned in the callback.

### Working with Installation custom attributes
In order to get Instllations custom attributes, read `Installation.customAttributes` property:
```swift
let customAttributes: [String: AttributeType]? = MobileMessaging.installation?.customAttributes
print(customAttrinbutes) // for example, ["DeviceMemory": 32]
```
`AttributeType` is a protocol constraint that allows using only `NSData`, `NSNumber`, `NSString` and `NSNull` types.
In order to update and save a custom attribute to the server, do as follows:
```swift
if let installation = MobileMessaging.installation {
    installation.customAttributes["DeviceMemory"] = 64 as NSNumber

    MobileMessaging.saveInstallation(installation, completion: { error in
        if let error = error {
            < handle error if not nil >
        }
    })
}
```

### Saving new Installation data to the Infobip server
First, retrieve locally stored Installation object, modify any value and save it:
```swift
if let installation = MobileMessaging.installation {
    installation.isPrimaryDevice = <value>;
    MobileMessaging.saveInstallation(installation, completion: { ... })
}
``` 
`saveInstallation` automatically persists Installation data before sending to the server.

### Syncing Installation data with server
Sync can be done either by pulling data from server with `fetchInstallation` (as described above) or by pushing it to the server with `saveInstallation` (as described above).



# Working with User data
### Retrieving locally stored values
Any property value is stored locally and can be retrieved as follows:
```swift
let phones = MobileMessaging.user?.phones
let firstName = MobileMessaging.user?.firstName
```

### Persisting User data
In order to persist user data, do as follows:
```swift
if let user = MobileMessaging.user {
    user.phones = ["79210000000"]
    MobileMessaging.persistUser(user)
}
```

### Fetching User data from the Infobip server
```swift
MobileMessaging.fetchUser(completion: { user, error in
    let phones = user?.phones
    let firstName = user?.firstName
    < handle error if needed >
})
```
Once successfuly fetched, user data is persisted locally by MobileMessaging SDK. If server request has been failed, locally stored user object will be returned in the callback.

### Working with User custom attributes
In order to get Instllations custom attributes, read `User.customAttributes` property:
```swift
let customAttributes: [String: AttributeType]? = MobileMessaging.user?.customAttributes
print(customAttrinbutes) // for example, ["favoriteMeal": "pizza"]
```
`AttributeType` is a protocol constraint that allows using only `NSData`, `NSNumber`, `NSString` and `NSNull` types.
In order to update and save a custom attribute to the server, do as follows:
```swift
MobileMessaging.user?.customAttributes["favoriteMeal"] = "hamburger" as NSString
MobileMessaging.persistUser(user)
```

### Saving new User data to the Infobip server
First, retrieve locally stored User object, modify any value and save it:
```swift
if let user = MobileMessaging.user {
    user.firstName = <value>;
    MobileMessaging.saveUser(user, completion: { ... })
}
``` 
`saveUser` automatically persists User data before sending to the server.

### Syncing User data with server
Sync can be done either by pulling data from server with `fetchUser` (as described above) or by pushing it to the server with `saveUser` (as described above).
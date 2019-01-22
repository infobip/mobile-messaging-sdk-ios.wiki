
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
| `MMInstallation.syncInstallationWithServer(...)` | Obsolete* |
| `MMInstallation.syncPrimarySettingWithServer(...)` | Obsolete* |
| `MMInstallation.syncSystemDataWithServer(...)` | Obsolete* |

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
| `CustomUserDataValue` class | ObsoleteCustomUserDataValue
| `MMUser.customData`, `MMUser.set(customData:forKey:)` | This functionality is now covered by `Installation.customAttributes`(sic!). Historically, the `MMUser.customData` was stored on the server within Destination model which is not the case now that custom attributes available on Person level as well. |
| `MMUser.save(...)` | Moved to `MobileMessaging.saveUser(...)`, for more detalis see [here](Users-and-installations.md) |
| `MMUser.fetchFromServer()` | Moved to `MobileMessaging.fetchUser(...)`, for more detalis see [here](Users-and-installations.md) |

### MobileMessaging API
| Old API | New API |
| --- | --- |
| `MobileMessaging.setAsPrimaryDevice(<value>)` | get current Installation (`MobileMessaging.Installation`), set new value to `Installation.isPrimaryDevice` property and save isntallation as described in [Saving new Installation data to the Infobip server](#saving-new-installation-data-to-the-infobip-server) |
| `MobileMessaging.disablePushRegistration` | get current Installation (`MobileMessaging.Installation`), set new value to `Installation.isPushRegistrationEnabled` property and save isntallation as described in [Saving new Installation data to the Infobip server](#saving-new-installation-data-to-the-infobip-server) |
| `MobileMessaging.isPushRegistrationEnabled` | get current Installation (`MobileMessaging.Installation`) and get `Installation.isPushRegistrationEnabled` property value |
| `MobileMessaging.isPrimaryDevice` | get current Installation (`MobileMessaging.Installation`), set/get `Installation.isPrimaryDevice` property value |

*
Sync can be done either by pulling data from server with `fetchInstallation` or by pushing it to the server with `saveInstallation`, for more detalis see [here](Users-and-installations.md)
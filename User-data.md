You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and other nice features.
Library supports set of predefined attributes as well as custom ones.

### Predefined user data
It is possible to set following user details:
* First name (String)
* Last name (String)
* Gender (String, either "M" or "F")
* Birth date (String in YYYY-MM-DD format, i.e. "user@mail.com")
* MSISDN (String, https://en.wikipedia.org/wiki/E.164, i.e. "79876543210")
* Email (String, format described in https://tools.ietf.org/html/rfc2822, i.e. "user@mail.com")
 
In order to set a value to multiple user's attributes use following example:
```swift
MobileMessaging.currentUser?.msisdn = "79091234567"
MobileMessaging.currentUser?.email = "user@mail.com"
MobileMessaging.currentUser?.save()
```
For a single attribute, use either the existing API:
```swift
MobileMessaging.currentUser?.saveMSISDN("79091234567", completion:
	{ error in
		// handle error if needed
	}
)
```
or the key-value-style API:
```swift
MobileMessaging.currentUser?.savePredefinedDataForKey(MMUserPredefinedDataKeys.Birthdate,
													  object: "79091234567",
													  completion:
	{ error in
		// handle error if needed
	}
)
```

> # Notice
> The User Data API is strict about data types and fromatting. It is not allowed to change the type of an existing custom user data attribute. It is not allowed to provide invalide value format for some predefined attributes (i.e. email, birthdate and MSISDN). Be ready to gracefully handle any error that has `messageId` attribute of value 9.

### Custom user data
It is possible to set custom attributes as part of user data. For example, multiple attributes:
```swift
MobileMessaging.currentUser?.setCustomDataForKey("favoriteMeal", object: "pizza")
MobileMessaging.currentUser?.setCustomDataForKey("bootSize", object: 9)
MobileMessaging.currentUser?.save()
```
and for a single attribute:
```swift
MobileMessaging.currentUser?.saveCustomDataForKey("favoriteMeal", object: "pizza", completion:
	{ error in
		// handle error if needed
	}
)
```
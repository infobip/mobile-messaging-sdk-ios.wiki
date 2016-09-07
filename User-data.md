You can provide additional user's data to the server, so that you will be able to send personalised targeted messages to exact user and other nice features.
Library supports a set of predefined attributes as well as custom ones.

## Predefined user data
It is possible to set following user details:
* First name (String)
* Last name (String)
* Gender (String, either `"M"` or `"F"`)
* Birth date (String in `"YYYY-MM-DD"` format, i.e. `"1985-12-31"`)
* MSISDN (String, https://en.wikipedia.org/wiki/E.164, i.e. `"79876543210"`)
* Email (String, format described in https://tools.ietf.org/html/rfc2822, i.e. `"user@mail.com"`)

> ## Notice
> The User Data API is strict about data types and formatting. It is not allowed to change the type of an existing custom user data attribute. It is not allowed to provide invalid value format for some predefined attributes (i.e. email, birthdate and MSISDN). Be ready to gracefully handle any argument error (the ones that have `messageId` attribute of value 9). However, the Mobile Messaging SDK is responsible for saving your user's data to the server and you don't have to worry about retrying in case of network connectivity issues (i.e. connection problems, server errors etc.).

## Fetching user data from the server
In order to fetch user data from the server you use the `fetchFromServer(completion:)` method. It fetches the data asynchronously and performs the `completion` block after finished. For example:
```swift
MobileMessaging.currentUser?.fetchFromServer(
	{ error in
		// handle the error if needed
		// if no error uccured, the MobileMessaging.currentUser object has been fetched/updated at this point
	}
)
```

## Updating predefined user data
In order to set values to multiple user's attributes you set the values and call the `save()` method:
```swift
MobileMessaging.currentUser?.msisdn = <# for example "79091234567" #>
MobileMessaging.currentUser?.email = <# for example "user@mail.com" #>
MobileMessaging.currentUser?.save()
```
For a single attribute, use either the existing API:
```swift
MobileMessaging.currentUser?.save(msisdn: <# for example "79091234567" #>, completion:
	{ error in
		// handle the error if needed
	}
)
```
or the key-value-style API:
```swift
MobileMessaging.currentUser?.savePredefinedData(forKey: MMUserPredefinedDataKeys.Birthdate, 
                                                object: <# for example "1985-12-31" #>,
                                            completion:
	{ error in
		// handle the error if needed
	}
)
```

## Updating custom user data
It is possible to set custom attributes as part of user data. For example, multiple attributes:
```swift
MobileMessaging.currentUser?.setCustomData(forKey: "favouriteMeal", object: "pizza")
MobileMessaging.currentUser?.setCustomData(forKey: "bootSize", object: 9)
MobileMessaging.currentUser?.save()
```
and for a single attribute:
```swift
MobileMessaging.currentUser?.saveCustomData(forKey: "favouriteMeal", object: "pizza", completion:
	{ error in
		// handle the error if needed
	}
)
```
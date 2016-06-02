## Events

Library informs you about following events using NSNotificationCenter:

* __Message received__ - is triggered when message is received.
* __Device token updated__ - is triggered when device token is updated.
* __Registration updated__ - is triggered when APNS registration token successfully stored on the registration server.
* __API error__ - is triggered on every error returned by API.
* __Delivery reports sent__ - is triggered when message delivery is reported.


## Linking MSISDN

It is recommended that you link the Telephone number (in [MSISDN](https://en.wikipedia.org/wiki/MSISDN) format).
It will give an additional opportunity to target your application users and orchestrate your campaigns with [OMNI Messaging service](https://dev.infobip.com/docs/omni-introduction) including SMS fallback feature.

```swift
// Swift
MobileMessaging.currentInstallation?.saveMSISDN("385911234567", completion: { error in
	// if an error occurs, handle it
})
```

```objective-c
// Objective-C
[[MobileMessaging currentInstallation] saveMSISDN:@"385911234567" completion:^(NSError * _Nullable error) {
	// if an error occurs, handle it
}];
```
With Mobile Messaging library you can send messages to arbitrary destinations from mobile device. This messages also known as Mobile Originated messages or MO messages.

###Sending messages with custom data

Use following example code shows how you can send MO message using Mobile Messaging library API:

```swift
//Swift
let customPayload = ["customPayloadKey": "customPayloadValue"]
let moMessage = MOMessage(destination: "destination_identifier",
                          text: "This is a mobile-originated message!",
                          customPayload: customPayload)

MobileMessaging.sendMessages([moMessage]) { (messages, error) in
	// handle the error if one occurs
	
	if let messages = messages {
		for message in messages {
			if message.status == MOMessageStatus.SentSuccessfully {
				//message sent successfully
			} else {
				//message sent with failure
			}
		}
	}
}
```

```objective-c
//Objective-C
NSDictionary *customPayload = @{@"customPayloadKey": @"customPayloadValue"};

MOMessage *moMessage = [[MOMessage alloc] initWithDestination: @"destination_identifier"
														 text: @"This is a mobile-originated message!"
												customPayload: customPayload];
[MobileMessaging sendMessages:@[moMessage] completion:^(NSArray<MOMessage *> * messages, NSError * error) {
	// handle the error if one occurs

	for (MOMessage *moMessage in messages) {
		if (moMessage.status == MOMessageStatusSentSuccessfully) {
			//message sent successfully
		} else {
			//message sent with failure
		}
	}
}];
```

###Message sending events

Mobile Messaging SDK supports following notifications `MMNotificationMessagesWillSend` and `MMNotificationMessagesDidSend` that posted through the `NSNotificationCenter`.
More information about these and other notifications here: [Library events](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events).
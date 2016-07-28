Mobile Messaging library provides an ability to send messages from mobile device, also known as Mobile Originated messages or MO messages.

###Sending messages with custom data

Use following example code shows how you can send MO message using Mobile Messaging library API:

```swift
//Swift
let customPayload = ["custom_key_1_string": "string_value"]
let moMessage = MOMessage(destination: "destination_identifier",
                          text: "This is my mobile-originated message!",
                          customPayload: customPayload)

MobileMessaging.sendMessages([moMessage]) { (messageSendResult) in
	
	if messageSendResult.error != nil {
		//error handling
	}
	
	messageSendResult.resultMessages?.forEach({ (message) in
		if message.status == MOMessageStatus.SentSuccessfully {
			//message sent successfully
		} else {
			//message sent with failure
		}
	})
}
```

```objective-c
//Objective-C
NSDictionary *customPayload = @{@"custom_key_1_string": @"string_value"};

MOMessage *moMessage = [[MOMessage alloc] initWithDestination:@"destination_identifier"
														 text:@"This is my mobile-originated message!"
												customPayload:customPayload];

[MobileMessaging sendMessages:@[moMessage]
				   completion:^(MMOMessageSendResult * result) {
	if (result.error != nil) {
		//error handling
	}
	
	for (MOMessage *moMessage in result.resultMessages) {
		if (moMessage.status == MOMessageStatusSentSuccessfully) {
			//message sent successfully
		} else {
			//message sent with failure
		}
	}
}];
```

###Message sending events

Also library informs you about `MMNotificationMessagesWillSend` and `MMNotificationMessagesDidSend` events using NSNotificationCenter.
Add observers for this events in order to receive information about messages sending as described in [Library_events](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events)

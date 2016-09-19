With Mobile Messaging library you can send messages to arbitrary destinations from mobile device. These messages are also known as [Mobile Originated (MO) messages](http://www.infobip.com/en/glossary/mo-mobile-originated).


MO messages sent from users' smartphone can be:
* [forwarded by](https://dev.infobip.com/) our system to your own server or
* [pulled from](https://dev.infobip.com/) our system by your own server

Once your server receives an MO message, it’s up to its' logic to identify the message recipient (destination identifier) and what to do with data received from mobile devices. Destination identifier might be any string you choose to define as the wanted destination of your MO message.
> NOTE: Please, follow the instructions linked above for configuring MO forward or pull action. Without this configuration you won't be able to receive MO messages on your server

##Sending messages - mobile implementation

###Sending messages with custom payload

Use following example code shows how you can send MO message using Mobile Messaging library API:

```swift
//Swift
let customPayload = <# for example ["order_name": "pizza_capriciossa", 
                               "rushed_delivery": true, 
                                 "coupon_number": 44869320] #>
let moMessage = MOMessage(destination: <# destination identifier #>,
                          text: <# message text you want to send #>,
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
NSDictionary *customPayload = <# for example @{@"order_name": @"pizza_capriciossa", 
                                          @"rushed_delivery": @1, 
                                            @"coupon_number": @44869320} #>;

MOMessage *moMessage = [[MOMessage alloc] initWithDestination: <# destination identifier #>
														 text: <# message text you want to send #>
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

##Receiving messages - server implementation

After you've configured desired MO actions your server is able to receive sent inbound messages. Complete payload received from mobile devices is described on [forward method](https://dev.infobip.com/) and [pull method](https://dev.infobip.com/) pages.

Here's an example of the received MO message (partial payload):
```java
{  
   "data":{  
      "record":[  
         {  
            "sender": "gbh-rerw4UHyx5my3KNKLd-JJLKdsLndso",
            "receiver": "jgbh-r#HJbtyx7ny3ugd-34fhj3LKjl",
            "text": "This is my mobile-originated message!",
            "payload": {
               "order_name": "pizza_capriciossa",
               "rushed_delivery": true,
               "coupon_number": 44869320
            },
            ...
         }
      ]
   }
}
```

These four properties taken out of the complete payload are important for our example of dispatching push messages to the desired receiver/destination.

You can dispatch received data to your receiver/destination using Infobips' [Push API](https://dev.infobip.com/docs/send-single-push) where:
- "from" relates to "sender", 
- "to" relates to "receiver", 
- "text" to "text" and 
- "customPayload" to "payload" attribute.
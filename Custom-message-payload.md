By using Custom Payload you can send custom data together with broadcast push messages from [New Broadcast campaign page](https://portal.infobip.com/communications/broadcast/create). The custom payload can be made of key-value pairs:

<center><img src="Images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/></center>

or plain JSON:

<center><img src="Images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/></center>

It is also possible to send Custom Payload using [Single PUSH message](https://dev.infobip.com/docs/send-push-notifications) and [Multiple PUSH messages](https://dev.infobip.com/docs/send-bulk-push-notifications) APIs.

The following example code shows how you can retrieve the custom payload from within your application by subscribing to `MMNotificationMessageReceived` notification. The `MMNotificationMessageReceived` notification is posted whenever a **new** message received by the application:
```objective-c
//Objective-C
// 1. Subscribe for MMNotificationsMessageReceived notification:
[[NSNotificationCenter defaultCenter] addObserver: self
                                         selector: @selector(handleNewMessageReceivedNotification:)
                                             name: MMNotificationMessageReceived
                                           object: nil];

// 2. Handle the notification:
-(void)handleNewMessageReceivedNotification:(NSNotification *)notification {
    id object = notification.userInfo[MMNotificationKeyMessage];
    if ([object isKindOfClass:[MTMessage class]]) {
        MTMessage * message = object;
        NSLog(@"Dish is %@", message.customPayload[@"dish"]);
        NSLog(@"URL is %@", message.customPayload[@"url"]);
    }
}
```

```swift
//Swift
// 1. Subscribe for MMNotificationsMessageReceived notification:
NotificationCenter.default.addObserver(self,
                                        selector: #selector(self.handleNewMessageReceivedNotification(_:)),
                                        name: NSNotification.Name(rawValue:  MMNotificationMessageReceived),
                                        object: nil)
...
// 2. Handle the notification:
@objc func handleNewMessageReceivedNotification(notification: Notification) {
    if let message = notification.userInfo?[MMNotificationKeyMessage] as? MTMessage {
        print("Dish is \(message.customPayload?["dish"] as? String)")
        print("URL is \(message.customPayload?["url"] as? String)")
    }
}
```

You can also retrieve the message details in such special scenario as user tapping on the notification alert/banner. To do this, you use `MobileMessaging.notificationTapHandler ` block(closure) property:
```objective-c
//Objective-C
[MobileMessaging setNotificationTapHandler:^(MTMessage * _Nonnull message) {
	NSLog(@"Dish is %@", message.customPayload[@"dish"]);
	NSLog(@"URL is %@", message.customPayload[@"url"]);
}];
```
```swift
//Swift
MobileMessaging.notificationTapHandler = { message in
    print("Dish is \(message.customPayload?["dish"] as? String)")
    print("URL is \(message.customPayload?["url"] as? String)")
}
```
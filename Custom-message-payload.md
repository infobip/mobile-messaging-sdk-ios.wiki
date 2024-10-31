By using Custom Payload you can send custom data together with broadcast push messages from [New Broadcast campaign page](https://portal.infobip.com/communications/broadcast/create). The custom payload can be made of key-value pairs or plain JSON:

| Key-value pairs | Plain JSON |
| --------------- | --------------- |
| <img src="Images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/> | <img src="Images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/> |

It is also possible to send Custom Payload using [Single PUSH message](https://www.infobip.com/docs/api/channels/mobile-app-messaging) and [Multiple PUSH messages](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-multiple-push-notifications) APIs.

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
    if ([object isKindOfClass:[MM_MTMessage class]]) {
        MM_MTMessage * message = object;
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
    if let message = notification.userInfo?[MMNotificationKeyMessage] as? MM_MTMessage {
        print("Dish is \(message.customPayload?["dish"] as? String)")
        print("URL is \(message.customPayload?["url"] as? String)")
    }
}
```

---
You can also retrieve the message details in such special scenario as user tapping on the notification alert/banner:
1. Implement `MMMessageHandlingDelegate` protocol and it's method `didPerform(action:forMessage:completion:)`:
```swift
class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
    func didPerform(action: MMNotificationAction, forMessage message: MM_MTMessage?, notificationUserInfo: [String: Any]?, completion: @escaping () -> Void) {
        if action.isTapOnNotificationAlert { // here you check if the action is indeed a tap on alert
            print("Dish is \(message.customPayload?["dish"] as? String)")
            print("URL is \(message.customPayload?["url"] as? String)")
        }
        // don't forget to call `completion`, it's very important to tell the system that action handling is finished
        completion()
    }
}
```

2. Pass the delegate object to MobileMessaging SDK:
```swift
MobileMessaging.messageHandlindDelegate = MyMessageHandlingDelegate()
```

Any message that you send to the end user, have a seen status. You can change the status in order to collect additional analytics for your campaigns. A message can be either seen or not seen (default). To mark a particular message as seen, you call `setSeen:` function of `MobileMessaging` with an array parameter containing IDs of messages that you want to mark as seen:

```objective-c
//Objective-C
[MobileMessaging setSeen:@[@"some_message_id"]];
```

```swift
//Swift
MobileMessaging.setSeen(["some_message_id"])
```
Mobile Messaging SDK will automatically deliver the status change to the server.
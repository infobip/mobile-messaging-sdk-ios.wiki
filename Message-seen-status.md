Any message sent to the end user has a seen status. Message can be either seen or not seen. You can gain more detailed analytics and statistics of sent messages by enabling Seen status in your application.
To mark a particular message as seen, you call `setSeen:` function of `MobileMessaging` with an array parameter containing IDs of messages that you want to mark as seen:

```objective-c
//Objective-C
[MobileMessaging setSeen:@[@"some_message_id"]];
```

```swift
//Swift
MobileMessaging.setSeen(["some_message_id"])
```
Mobile Messaging SDK will automatically deliver the status change to the server.
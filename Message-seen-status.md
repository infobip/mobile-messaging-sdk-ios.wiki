Any message sent to the end user has a seen status. Message can be either seen or not seen. You can gain more detailed analytics and statistics of sent messages by using Seen status in your application.
To mark messages as seen, you call `setSeen:` function of `MobileMessaging` with an array parameter containing IDs of the messages:

```objective-c
//Objective-C
[MobileMessaging setSeen: <# an array of message identifiers #>];
```

```swift
//Swift
MobileMessaging.setSeen(<# an array of message identifiers #>)
```
Mobile Messaging SDK will automatically deliver the status change to the server.
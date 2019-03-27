Any message sent to the end user has a seen status. Message can be either seen or not seen. You can gain more detailed analytics and statistics of sent messages by using Seen status in your application. To mark messages as seen, you call `setSeen:` function of `MobileMessaging` with an array parameter containing IDs of the messages:

```swift
//Swift
MobileMessaging.setSeen(<# an array of message identifiers #>, callback: {
    // at this moment the seen status updates are persisted, will be sent to the server eventually
})
```
Mobile Messaging SDK will automatically deliver the status change to the server.

By default a message is being marked as seen automatically after user tapped on the standard iOS push notification alert. You can change this default behaviour by setting your own tap handler:
```swift
//Swift
MobileMessaging.notificationTapHandler = { message in
	// user tapped on push notification alert
	// put your custom handling here
}
```
or by setting nil:
```swift
//Swift
MobileMessaging.notificationTapHandler = nil
```
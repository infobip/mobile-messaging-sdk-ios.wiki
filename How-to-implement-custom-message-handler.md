1. Create custom message handler class, it should implement `MessageHandling` protocol.
Handler in example below will show local notification when it received message.

```swift
//Swift
class CustomMessageHandler: MessageHandling {
	func didReceiveNewMessage(message: MTMessage) {
		UIApplication.shared.presentLocalNotificationNow(localNotification(with: message))
	}
		
	func localNotification(with message: MTMessage) -> UILocalNotification {
		let localNotification = UILocalNotification()
		localNotification.alertBody = message.text
		localNotification.soundName = message.sound
		return localNotification
	}
}
```

```objective-c
//Objective-C
@interface CustomMessageHandler : NSObject<MessageHandling>
@end

@implementation CustomMessageHandler
- (void)didReceiveNewMessageWithMessage:(MTMessage *)message {
	[[UIApplication sharedApplication] presentLocalNotificationNow:[self localNotificationWithMesage:message]];
}

- (UILocalNotification*)localNotificationWithMesage:(MTMessage *)message {
	UILocalNotification* notification = [UILocalNotification new];
	notification.alertBody = message.text;
	notification.soundName = message.sound;
	return notification;
}
@end
```
2. Set your message handler to MobileMessaging property

```swift
//Swift
MobileMessaging.messageHandling = CustomMessageHandler()
```
```objective-c
//Objective-C
[MobileMessaging setMessageHandling:[CustomMessageHandler new]];
```
1. Create custom message handler class, it should implement `MessageHandling` protocol.
Handler in example below will show local notification when it received message.

```swift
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
2. Set your message handler to MobileMessaging property

```swift
    MobileMessaging.messageHandling = CustomMessageHandler()
```
## Message fetching
Apple Push Notification Service doesn't give any guarantee on successful remote notifications delivery, that's why Mobile Messaging SDK has fetching mechanism to deliver messages that weren't delivered by Cloud. If new messages fetched from server, Mobile Messaging SDK displays local notification, this logic is implemented in MMDefaultMessageHandling class.

> NOTE: You can implement custom handler as follows:
[How to implement custom message handler?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-implement-custom-message-handler)

To check was message fetched from server or received via cloud, use deliveryMethod parameter of MTMessage object as follows:
 ```swift
func didReceiveNewMessage(message: MTMessage) {
	switch message.deliveryMethod {
	case .push:
		//message received from cloud
		break;
	case .pull:
		//message fetched from server
		break;
	case .generatedLocally:
		//message that was generated locally (geo message for example)
		break;
	default:
		break;
	}
}
```


> NOTE: Push notification that arrives to the device, when application was killed by user, can't be handled by the Mobile Messaging SDK, because of iOS restrictions, even though it will be displayed. So Mobile Messaging SDK considers such push notification as not delivered, receives it via fetching from server and handles as new. That's why if user often kills the application, duplicate messages can be displayed in Notification Center.


To prevent displaying of local notification for new messages delivered via fetching, you can implement your custom message handler like this:

```swift
//Swift
class CustomMessageHandler: MessageHandling {
	func didReceiveNewMessage(message: MTMessage) {
	    switch message.deliveryMethod {
	    case .generatedLocally:
		if !message.isSilent {
		    UIApplication.shared.presentLocalNotificationNow(localNotification(with: message))
		}
	    case .pull, .push, .undefined:
		    break
	    }
	}
	
	func localNotification(with message: MTMessage) -> UILocalNotification {
	    let localNotification = UILocalNotification()
	    localNotification.alertBody = message.text
	    localNotification.soundName = message.sound
	    return localNotification
	}
}
```
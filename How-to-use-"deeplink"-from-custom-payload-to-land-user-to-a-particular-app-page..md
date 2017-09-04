Let's say we want to open viewControllers `RedViewController`, `GreenViewController`, `BlueViewController` on message tap, if the message contains specifiс `customPayload`:
```swift
    "customPayload": {
        "deeplink": "com.infobip.mobilemessaging://deeplink/redScreen/greenScreen/blueScreen"
    }
```
`com.infobip.mobilemessaging` - custom URL scheme, usually reverse-DNS notation and ideally unique.
`redScreen`, `greenScreen`, `blueScreen` - screen identifiers.

**1. To be sure that screen identifier for deeplink provided let's define protocol `DeeplinkLandingViewController`, it should be implemented by all viewControllers, which can be opened through deeplink**
```swift
protocol DeeplinkLandingViewController {
        //identifier by which viewController can be defined in deeplink path component
	static var deeplinkIdentifier: String { get }
        ...
}
```

[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/ViewControllers/DeeplinkViewControllers.swift#L11)

**2. `RedViewController`, `GreenViewController`, `BlueViewController` implement `DeeplinkLandingViewController` protocol**
```swift
class RedViewController: DeeplinkLandingViewController {
	static let deeplinkIdentifier = "redScreen"
	...
}
class GreenViewController: DeeplinkLandingViewController {
	static let deeplinkIdentifier = "greenScreen"
	...
}
class BlueViewController: DeeplinkLandingViewController {
	static let deeplinkIdentifier = "blueScreen"
	...
}
```
[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/ViewControllers/DeeplinkViewControllers.swift#L16)

**3. Let's provide list of viewController types which can be opened through deeplink, to find viewController with specific `deeplinkIdentifier`**
```swift
var supportedViewControllers: [DeeplinkLandingViewController.Type] = [RedViewController.self, GreenViewController.self, BlueViewController.self]
```

**4. Check do we have "deeplink" key in `customPayload`**
```swift
class func handleLinks(fromMessage message: MTMessage) {
	
	//checking do we have "deeplink" in custom payload
	if let deeplink = message.customPayload?["deeplink"] as? String,
		let deeplinkUrl = URL(string: deeplink) {
		
		_ = openDeeplink(url: deeplinkUrl, withMessage: message)

	} 
        ...
}
```
**5. Open view controllers**

> Note: The navigation process in highly dependent on a particular design of your application. In this example we > will use modal style of presenting view controllers.

```swift
class func openViewControllers(fromPathComponents pathComponents: [String], message: MTMessage?) {
	guard pathComponents.count > 0 else {
		return
	}
	
	let openNext: ([String]) -> Void = { pathComponents in
		var nextPathComponents = pathComponents
		nextPathComponents.removeFirst()
		self.openViewControllers(fromPathComponents: nextPathComponents, message: message)
	}
	
	//check do we have viewController with `deeplinkIdentifier`, provided as URL pathComponent
	guard let viewControllerType = supportedViewControllers.first(where: {pathComponents.first == $0.deeplinkIdentifier}) as? UIViewController.Type else {
		openNext(pathComponents)
		return
	}
	
	//create viewController from type`
	let viewController = viewControllerType.init()
	
	//present viewController modally
	UIApplication.shared.keyWindow?.visibleViewController?.present(viewController, animated: true, completion: {
		openNext(pathComponents)
	})
}

```
[LinksHandler.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/LinksHandler.swift#L13)

**6. Initialize tap handler when user taps on the received notification**
```swift
NotificationCenter.default.addObserver(self,
                                       selector: #selector(MessagesManager.handleTapNotification),
                                       name: NSNotification.Name(rawValue: MMNotificationMessageTapped),
                                       object: nil)
```
[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/d7a2bc67ef0e678b931df1042f9c133e6759ccea/Example/MobileMessagingExample/Models/MessagesManager.swift#L98)

**7. Handle tap event and call `LinksHandler.handleLinks(fromMessage: MTMessage)` method**
```swift
    func handleTapNotification(_ notification: Notification) {
        guard let userInfo = notification.userInfo,
        let message = userInfo[MMNotificationKeyMessage] as? MTMessage else {
            return
        }
 
        LinksHandler.handleLinks(fromMessage: message)
    }
```

[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/Models/MessagesManager.swift#L153)
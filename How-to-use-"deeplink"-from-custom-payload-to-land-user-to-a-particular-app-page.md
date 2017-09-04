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

> The navigation process in highly dependent on a particular design of your application. In this example we will use modal style of presenting view controllers.

```swift
class func openDeeplink(url: URL, withMessage message: MTMessage?) -> Bool {
	let supportedSchemes = ["com.infobip.mobilemessaging"]
	
	//check do we support scheme in the URL
	guard let scheme = url.scheme,
		supportedSchemes.contains(scheme) else {
			print("Scheme \(String(describing: url.scheme)) not supported")
			return false
	}
	
	openViewControllers(fromPathComponents: url.pathComponents, message: message)
	
	return true
}

class func openViewControllers(fromPathComponents pathComponents: [String], message: MTMessage?) {
	guard !pathComponents.isEmpty else {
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
		if let viewController = viewController as? DeeplinkLandingViewController,
			let message = message {
			viewController.handle(message: message)
		}
		openNext(pathComponents)
	})
}

```
[LinksHandler.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Example/MobileMessagingExample/LinksHandler.swift)

**6. To start deeplink handling on message tap let's handle tap event by calling `LinksHandler.handleLinks(fromMessage:)` method**
```swift
NotificationCenter.default.addObserver(self,
                                       selector: #selector(MessagesManager.handleTapNotification),
                                       name: NSNotification.Name(rawValue: MMNotificationMessageTapped),
                                       object: nil)
```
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

**7. Let's register custom URL scheme `com.infobip.mobilemessaging` in `Info.plist` in the URL Types section, so that application can respond to requests to open URLs with such scheme.** 
> You can register as many custom URL schemes as you want, just don't forget that they ideally should be unique and usually reverse-DNS notation is used.
 
> Unique identifier for the scheme is usually bundle identifier of the app.

<center><img src="Images/RegisterCustomURLScheme.png?raw=true" alt="Register custom URL Scheme"/></center>

**8. Let's implement `application:openURL:options:` in the application `AppDelegate` and call `openDeeplink(url: withMessage:)` method.**
```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool {
	return LinksHandler.openDeeplink(url: url, withMessage: nil)
}
```
[Link to example code] (https://github.com/infobip/mobile-messaging-sdk-ios/blob/96eec599182f7a53cdb1844186af0d28fa6c08be/Example/MobileMessagingExample/AppDelegate.swift#L37)
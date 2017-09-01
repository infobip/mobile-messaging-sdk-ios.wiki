Let's say we want to open viewController `RedViewController` on message tap, when the message contains following `customPayload`:
```swift
    "customPayload": {
        "deeplink": "com.infobip.mobilemessaging://deeplink/redScreen"
    }
```
`com.infobip.mobilemessaging` - custom URL scheme, usually reverse-DNS notation and ideally unique.
`redScreen` - screen identifier.

**1. Protocol `DeeplinkLandingViewController` declared and should be implemented by all viewControllers, which can be opened through deeplink**
```swift
protocol DeeplinkLandingViewController {
        //identifier by which viewController can be defined in deeplink path component
	static var deeplinkIdentifier: String { get }

        //viewController will handle message, for example display message text
	func handle(message: MTMessage)
}
```

[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/ViewControllers/DeeplinkViewControllers.swift#L11)

**2. `RedViewController` implements `DeeplinkLandingViewController` protocol**
```swift
class RedViewController: DeeplinkLandingViewController {
	static let deeplinkIdentifier = "redScreen"
	
	var message: MTMessage?
	
	func handle(message: MTMessage) {
		self.message = message
	}

	override func viewDidLoad() {
		super.viewDidLoad()
		self.view.backgroundColor = UIColor.red
		
		//show label with message text
		showLabel(withText: message?.text)
	}
}
```
[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/ViewControllers/DeeplinkViewControllers.swift#L16)

**3. Provide list of viewControllers which are can be opened through deeplink**
```swift
var supportedViewControllers: [DeeplinkLandingViewController.Type] = [RedViewController.self, GreenViewController.self, BlueViewController.self]
```

**4. Implement deeplinks handling in `LinksHandler` class**
```swift
class func handleLinks(fromMessage message: MTMessage) {
	
	//checking do we have "deeplink" in custom payload
	if let deeplink = message.customPayload?["deeplink"] as? String,
		let deeplinkUrl = URL(string: deeplink) {
		
		_ = openDeeplink(url: deeplinkUrl, withMessage: message)

	} 
        ...
}

class func openDeeplink(url: URL, withMessage message: MTMessage?) -> Bool {
	let supportedSchemes = ["com.infobip.mobilemessaging"]
	
	//check do we support scheme in the URL
	guard let scheme = url.scheme,
		supportedSchemes.contains(scheme) else {
			print("Scheme \(String(describing: url.scheme)) not supported")
			return false
	}
	
	//check do we have viewController with `deeplinkIdentifier`, provided as URL pathComponent
	guard let viewControllerType = supportedViewControllers.first(where: {url.pathComponents.contains($0.deeplinkIdentifier)}) as? UIViewController.Type else {
		print("Unable to find deeplink-compatible view controller for deeplink: \(url.path)")
		return false
	}
	
	//create viewController from type and call method `handle(message:MTMessage)`
	let viewController = viewControllerType.init()
	if let viewController = viewController as? DeeplinkLandingViewController,
		let message = message {
		viewController.handle(message: message)
	}
	
	//present viewCotroller modally
	UIApplication.shared.keyWindow?.visibleViewController?.present(viewController, animated: false)
	
	return true
}
```
[LinksHandler.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/3e9c8e5006adf1baef8f4df855d2aec97d0aea8e/Example/MobileMessagingExample/LinksHandler.swift#L13)

**5. Initialize tap handler when user taps on the received notification**
```swift
NotificationCenter.default.addObserver(self,
                                       selector: #selector(MessagesManager.handleTapNotification),
                                       name: NSNotification.Name(rawValue: MMNotificationMessageTapped),
                                       object: nil)
```
[Link to example code](https://github.com/infobip/mobile-messaging-sdk-ios/blob/d7a2bc67ef0e678b931df1042f9c133e6759ccea/Example/MobileMessagingExample/Models/MessagesManager.swift#L98)

**6. Handle tap event and call `LinksHandler.handleLinks(fromMessage: MTMessage)` method**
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
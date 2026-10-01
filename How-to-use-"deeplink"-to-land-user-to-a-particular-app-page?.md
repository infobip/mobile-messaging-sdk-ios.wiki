This page describes one of the approaches of handling deep links in your app when user taps on a notification.

- [How to send deep link within the message](#How-to-send-deep-link-within-the-message)
- [Example of the code implementation](#Example-of-the-code-implementation)
- [Registering of the custom URL scheme](#Registering-of-the-custom-URL-scheme)

# How to send deep link within the message

First you will need to identify the schema for your deep link, usually it is reverse DNS notation and ideally unique: `com.infobip.mobilemessaging://deeplink/`. And also define screens that you want to open as part of deep link such as `redScreen`, `greenScreen`, `blueScreen`. And then it will be possible to send deep link with message and to handle `MMNotificationMessageTapped` or `MMNotificationActionTapped` event.

To send message with `deeplink` parameter via [Broadcast](https://portal.infobip.com/broadcast) or [Journeys (formerly Flow)](https://portal.infobip.com/journeys) choose "Mobile Push" channel and specify action button properties:
- Action: Open Page in Mobile App
- Deep Link: com.infobip.mobilemessaging://deeplink/redScreen/greenScreen/blueScreen

Also, you can provide `deeplink` for push or [Mirror In-App message](Mirror-push-notifications) using [API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) by specifying `notificationOptions.primaryButtonAction` as follows:
```json
"notificationOptions": {
    "primaryButtonAction": {
        "resource": "com.infobip.mobilemessaging://deeplink/redScreen/greenScreen/blueScreen",
        "type": "DEEP_LINK"
    }
}
```

# Example of the code implementation

1. To be sure that screen identifier for deep link provided let's define protocol `DeeplinkLandingViewController`, it should be implemented by all viewControllers, which can be opened through deep link
```swift
protocol DeeplinkLandingViewController {
        //identifier by which viewController can be defined in deep link path component
	static var deeplinkIdentifier: String { get }
        ...
}
```

2. `RedViewController`, `GreenViewController`, `BlueViewController` are simple view controllers that vary only by background color, they implement `DeeplinkLandingViewController` protocol.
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
[DeeplinkViewControllers.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Example/MobileMessagingExample/ViewControllers/DeeplinkViewControllers.swift)

3. Let's provide list of viewController types which can be opened through deep link, to find viewController with specific `deeplinkIdentifier`
```swift
var supportedViewControllers: [DeeplinkLandingViewController.Type] = [RedViewController.self, GreenViewController.self, BlueViewController.self]
```

4. Open view controllers

> The navigation process in highly dependent on a particular design of your application. In this example we will use modal style of presenting view controllers.

```swift
class func openDeeplink(url: URL, withMessage message: MM_MTMessage?) -> Bool {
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

class func openViewControllers(fromPathComponents pathComponents: [String], message: MM_MTMessage?) {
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

5. Check do we have `deeplink` parameter in `MM_MTMessage` object
```swift
class func handleLinks(fromMessage message: MM_MTMessage) {
	
	//checking do we have "deeplink" in message object
        if let deeplink = message.deeplink {
		_ = openDeeplink(url: deeplink, withMessage: message)
	}
        ...
}
```
[LinksHandler.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Example/MobileMessagingExample/LinksHandler.swift)

6. To start deep link handling you need to subscribe to **two** events:

   - **`MMNotificationMessageTapped`** — fired when the user taps a **push notification banner** or **alert**.
   - **`MMNotificationActionTapped`** — fired when the user taps an **in-app message primary button** or an **interactive notification action button** that carries a deeplink.

> ⚠️ Subscribing only to `MMNotificationMessageTapped` will cause deeplinks set on in-app message buttons to be silently ignored, because those taps go through `MMNotificationActionTapped` instead.

```swift
// Plain push/notification tap
NotificationCenter.default.addObserver(self,
                                       selector: #selector(MessagesManager.handleTapNotification),
                                       name: NSNotification.Name(rawValue: MMNotificationMessageTapped),
                                       object: nil)

// In-app message primary button tap or interactive notification action button tap
NotificationCenter.default.addObserver(self,
                                       selector: #selector(MessagesManager.handleActionTapNotification(_:)),
                                       name: NSNotification.Name(rawValue: MMNotificationActionTapped),
                                       object: nil)
```
```swift
    // Handles plain notification/push tap
    func handleTapNotification(_ notification: Notification) {
        guard let userInfo = notification.userInfo,
              let message = userInfo[MMNotificationKeyMessage] as? MM_MTMessage else {
            return
        }
        LinksHandler.handleLinks(fromMessage: message)
    }

    // Handles in-app message primary button tap and interactive notification action button tap
    func handleActionTapNotification(_ notification: Notification) {
        guard let userInfo = notification.userInfo,
              let message = userInfo[MMNotificationKeyMessage] as? MM_MTMessage else {
            return
        }
        LinksHandler.handleLinks(fromMessage: message)
    }
```

[MessagesManager.swift](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Example/MobileMessagingExample/Models/MessagesManager.swift)

Full source code can be found in [example application](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/Example).

# Registering of the custom URL scheme
 
If you register your URL scheme as described, your application could be launched by linking to it from a website:
```html
<a href="com.infobip.mobilemessaging://deeplink/redScreen/greenScreen/blueScreen">Open my app</a>
```

1. Let's register custom URL scheme `com.infobip.mobilemessaging` in `Info.plist` in the URL Types section, so that application can respond to requests to open URLs with such scheme. 
> You can register as many custom URL schemes as you want, just don't forget that they ideally should be unique and usually reverse-DNS notation is used.
 
> Unique identifier for the scheme is usually bundle identifier of the app.

<center><img src="Images/RegisterCustomURLScheme.png?raw=true" alt="Register custom URL Scheme"/></center>

2. Let's implement `application:openURL:options:` in the application `AppDelegate` and call `openDeeplink(url: withMessage:)` method.
```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool {
	return LinksHandler.openDeeplink(url: url, withMessage: nil)
}
```

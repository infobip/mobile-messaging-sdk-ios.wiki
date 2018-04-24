- [Intro](#intro)
- [Built-in Chat UI](#built-in-chat-ui)
  * [Customizing chat view](#customizing-chat-view)
  * [Using actionable chat messages](#using-actionable-chat-messages)
    + [Registering categories for chat](#registering-categories-for-chat)
    + [Sending messages with categories from your server](#sending-messages-with-categories-from-your-server)
    + [Handling message actions](#handling-message-actions)
- [Mobile Chat iOS APIs](#mobile-chat-ios-apis)
  * [Sending messages](#sending-messages)
  * [Displaying messages](#displaying-messages)
  * [Changing user profile](#changing-user-profile)
  * [Handling notification taps](#handling-notification-taps)
  * [Message storage](#message-storage)
    + [Custom message storage](#custom-message-storage)

# Intro

Mobile Chat SDK is built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-ios) and that's why Mobile Messaging should be included into your application and properly configured. If you haven't used Mobile Messaging SDK in you application yet, then please follow [Quick start guide](https://github.com/infobip/mobile-messaging-sdk-android#quick-start-guide) to enable it. 

Then you will need to add MobileChat SDK as a dependency into your iOS app by adding the following line in you `Podfile`:

```
pod 'MobileMessaging/MobileChat'
```

And start Mobile Chat component by adding `withMobileChat()` to the MobileMessaging initialization chain:

```swift
MobileMessaging
	.withApplicationCode(<# your application code #>, notificationType: <# your notifications types preferences #>)?
	.withMobileChat() // this line prepares mobile chat service to start
	.start()
```

Afterwards you will be able to send chat messages:

```swift
MobileMessaging.mobileChat?.send(text: "Hello there!", nil)
```

# Built-in Chat UI

You can save a lot of time by leveraging predefined Chat UI components. Key component to use is either ChatVC or ChatNavigationVC. We support two ways of using these UI components:
- via interface builder: by setting the appropriate class name ("ChatVC" or "ChatNavigationVC") as `Custom Class` for your view controller object.
- programmatically: by presenting the appropriate chat view controller instance from an arbitrary parent view controller, for example:
```swift
if let rootVC = UIApplication.shared.keyWindow?.rootViewController, let chatVc = MobileMessaging.mobileChat?.chatViewController {
	rootVC.present(chatVc, animated: true)
}
```
or
```swift
if let rootVC = UIApplication.shared.keyWindow?.rootViewController, let chatVc = MobileMessaging.mobileChat?.chatNavigationViewController {
	rootVC.present(chatVc, animated: true)
}
```

The latter code sample will immediately present chat view on top of `rootVC`:

<img src="Images/ChatView.png?raw=true" alt="Chat View" width="300px"/>

## Customizing chat view

You can define your own custom appearance for chat view by accessing a chat settings object: `MobileMessaging.mobileChat.settings`. The following settings are available for customizations:
* `title` (String) - title for navigation bar when using ChatNavigationVC
* `tintColor` (UIColor) - main tint color for actionable controls such as Send button
* `navBarItemsTintColor` (UIColor) - tint color of navigation bar items when using ChatNavigationVC
* `navBarColor` (UIColor) - color of navigation bar when using ChatNavigationVC
* `navBarTitleColor` (UIColor) - color of title of navigation bar when using ChatNavigationVC

## Using actionable chat messages

In order to be able to use messages with action buttons, you need to register custom category which define the type of notification that your app supports.

### Registering categories for chat

You register [custom notification categories](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Interactive-Notifications#custom-categories) with associated actions for incoming chat messages:

```swift
let actionTry = NotificationAction(identifier: "action_try_for_free", title: "Try for free", options: [.chatCompatible])
let categoryOfferMessage = NotificationCategory(identifier: "category_offer", actions: [actionTry!], options: nil, intentIdentifiers: nil)
MobileMessaging
	.withApplicationCode(<# your application code #>, notificationType: <# your notifications types preferences #>)?
	.withMobileChat()
	.withInteractiveNotificationCategories([categoryOfferMessage!]) // this line registers catrgories for actionable notifications
	.start()
```

Message that contains any of categories will be rendered into message with buttons in chat view with maximum of 2 buttons. Below is the example for custom category to offer your product to a user:

<img src="Images/MessageWithAction.png?raw=true" alt="Chat View" width="300px"/>

### Sending messages with categories from your server

You can then send messages with categories using [Chat HTTP API](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Send-chat-message). You will have to provide `notificationOptions` inside request body with `category` set to the one you've registered in SDK:

``` json
POST /push/1/applications/{applicationCode}/chat/message HTTP/1.1
Host: api.infobip.com
Authorization: Basic your-base64-creds
Content-Type: application/json
{
    "to": {
        "pushRegistrationId": "a6f57e55-dcc6-4e94-a4c2-28252d173f31"
    },
    "text": "Would you like to try our new product?",
    "notificationOptions": {
        "category": "category_offer"
    },
    "author": {
        "firstName": "FooBar"
    }
}
```

### Handling message actions

In order to handle button taps for chat messages, you should create a class that implements `NotificationActionHandling` protocol and set this class as `notificationActionHandler`:

```swift
class CustomActionHandler : NotificationActionHandling {
	func handle(action: NotificationAction, forMessage message: MTMessage, withCompletionHandler completionHandler: @escaping () -> Void) {
		switch action.identifier {
			case "action_try_for_free":
				// perform some custom actions to let user try the offer
				completionHandler()
			default:
				// do nothing
				completionHandler()
			}
	}
}

MobileMessaging.notificationActionHandler = CustomActionHandler()
```

And don't forget to call `completionHandler()` within your implementation of `handle(action: forMessage: withCompletionHandler)`after the action handling is finished.

# Mobile Chat iOS APIs

Mobile Chat library provides set of APIs to send and receive messages and manage user profile.

## Sending messages

In order to send a chat message, use the following asynchronous method:

```swift
MobileMessaging.mobileChat?.send(text: "Hello, World!", completion: {
	chatMessage, error in
	// handle result if needed
})
```

you can also add custom data to a message (`customPayload` map):

```swift
MobileMessaging.mobileChat?.send(text: "Hello, World!", customPayload: ["key": "value"], completion: {
	chatMessage, error in
	// handle result if needed
})
```

## Displaying messages

In order to display messages in your custom UITableView/UICollectionView/other component, you can use `ChatMessagesController` which is buit on top of `NSFetchedResultsController`. All you need to do is to create a delegate class conforming to `ChatMessagesControllerDelegate` protocol. For example, the simplest implementation for UITableViewController would be:

```swift
class MyChatViewController: UITableViewController, ChatMessagesControllerDelegate {

	static let reuseIdentifierToDoCell = "messageCell"
	var chatMessagesController: ChatMessagesController!

	override func viewDidLoad() {
		super.viewDidLoad()
		// chatMessagesController setup
		chatMessagesController = MobileMessaging.mobileChat?.chatMessagesController
		chatMessagesController.delegate = self
		chatMessagesController.performFetch()
	}

//MARK: - ChatMessagesControllerDelegate implementation
	func controllerWillChangeContent(_ controller: ChatMessagesController) { }
	
	func controller(_ controller: ChatMessagesController, didChange message: ChatMessage, at indexPath: IndexPath?, for type: ChatMessagesChangeType, newIndexPath: IndexPath?) {
		switch (type) {
		case .insert:
			if let indexPath = newIndexPath {
				self.tableView.insertRows(at: [indexPath], with: .none)
				self.tableView.scrollToRow(at: indexPath, at: .bottom, animated: true)
			}
		case .delete:
			if let indexPath = indexPath {
				self.tableView.deleteRows(at: [indexPath], with: .automatic)
			}
		case .update:
			if let indexPath = indexPath {
				if let cell = self.tableView.cellForRow(at: indexPath) {
					configureCell(cell, atIndexPath: indexPath)
				}
			}
		case .move:
			if let indexPath = indexPath {
				self.tableView.deleteRows(at: [indexPath], with: .automatic)
			}
			
			if let newIndexPath = newIndexPath {
				self.tableView.insertRows(at: [newIndexPath], with: .automatic)
			}
		}
	}
	
	func controllerDidChangeContent(_ controller: ChatMessagesController) { }

//MARK: - UITableViewDataSource
	override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
		return chatMessagesController.fetchedMessagesCount
	}
	
	override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
		let cell = tableView.dequeueReusableCell(withIdentifier: ViewController.reuseIdentifierToDoCell, for: indexPath)
		configureCell(cell, atIndexPath: indexPath)
		return cell
	}

//MARK: - Helpers
	private func configureCell(_ cell: UITableViewCell, atIndexPath indexPath: IndexPath) {
		guard let chatMessage = chatMessagesController.chatMessage(at: indexPath) else {
			return
		}
		if chatMessage.isYours {
			cell.textLabel?.textAlignment = .right
		} else {
			cell.textLabel?.textAlignment = .left
		}
		cell.textLabel?.attributedText = NSAttributedString.makeChatMessageText(with: chatMessage)
	}
}
```

## Changing user profile

Each chat message has an author, and each author has following properties:
- id
- first name
- last name
- middle name
- email
- gsm
- custom data

You are able to get details about the author of each incoming message by getting `ChatMessage.author` property. In order for other users to receive your details along with your messages, you should fill your user profile:

```swift
if let me = ChatParticipant.current {
	me.firstName = "Boris" // here you set user attributes
	me.lastName = "Yurinov"
	me.gsm = "385989000000"
	MobileMessaging.mobileChat?.setUserInfo(info: me, completion: nil) // save changes asynchronously
}
```

Note that you can also provide your own `id` of a user which will identify same user across different devices:

```swift
if let me = ChatParticipant.current {
	me.id = "my-own-unique-user-id"
	MobileMessaging.mobileChat?.setUserInfo(info: me, completion: nil) // save changes asynchronously
}
```

## Handling notification taps

Mobile Messaging SDK has `notificationTapHandler` closure that takes as parameter `MTMessage` object. 
This closure will be executed when user opens the app by tapping on the notification alert. Default implementation marks the corresponding message as seen.

Default implementation can be substituted with custom implementation. Note that chat messages may be recognized by `MTMessage.isChatMessage` attribute:

```swift
MobileMessaging.notificationTapHandler = { message in
	if message.isChatMessage {
		print("Chat message with text: \(message.text) was tapped")
		<# your custom handling here #>
	}
}
```

## Message storage

Mobile Chat SDK provides a built-in Core Data message storage which will store all incoming and outgoing messages. This storage is used by built-in chat view and it also has a set of comprehensive APIs which you can use in your custom message views.

```swift
MobileMessaging.mobileChat?.defaultChatStorage
```


You can access messages data:

```swift
var messagesCountersUpdateHandler: ((Int, Int) -> Void)?
func countAllMessages(completion: @escaping (Int) -> Void)
func findAllMessages(completion: FetchResultBlock)
func findMessages(withIds messageIds: [MessageId], completion: FetchResultBlock)
func findMessages(withQuery query: Query, completion: FetchResultBlock)
```

and remove messages:

```swift
func removeAllMessages()
func remove(withIds messageIds: [MessageId])
func remove(withQuery query: Query)
```

### Custom message storage

It is also possible to use your own implementation of message storage. In order to do that, you need to implement a protocol `MessageStorage` and use a different Mobile Messaging initialization chatin:

```swift
MobileMessaging
	.withApplicationCode(<# your application code #>, notificationType: <# your notifications types preferences #>)?
	.withMobileChat(storage: <# your custom MessageStorage implementation #>) // this line prepares mobile chat service and sets your custom storage as backing message storage for the chat
	.start()
```

For more information about the Message Storage see the in-code documentation for `MessageStorage` protocol, `Query` class, `MessageStorageDelegate` protocol, `MessageStorageFinders` protocol, `MessageStorageRemovers` protocol. Default Core Data message storage implementation `MMDefaultMessageStorage`.
- [Setting up the message storage](#setting-up-the-message-storage)
- [Using the default message storage](#using-the-default-message-storage)
- [Using queries for filtering and sorting](#using-queries-for-filtering-and-sorting)

Mobile Messaging SDK can utilize the Message Storage to store incoming (mobile terminated) or outgoing (mobile originated) messages. Although the default message storage (`MMDefaultMessageStorage` class) is implemented within the SDK, it is also possible for you to provide your own custom message storage. The custom implementation requires the conformance with the `MessageStorage` protocol:
```swift
/// The protocol describes implementation of the Message Storage. The Message Storage persists all the messages (both mobile originated and mobile terminated).
@objc public protocol MMMessageStorage {
	/// The queue in which all the hooks(inserts, updates) are dispatched.
	/// The queue must be provided by the particular implementation of this protocol in order to provide thread safety and performance aspects.
	var queue: dispatch_queue_t {get}
	
	/// This method is called by the Mobile Messaging SDK during the initialization process. You implement your custom preparation routine here if needed.
	func start()
	
	/// This method is called by the Mobile Messaging SDK while stopping the currently running session (see also `MobileMessaging.stop()` method). You implement your custom deinitialization routine here if needed.
	func stop()
	
	/// This method is called whenever a new mobile originated message is about to be sent to the server.
	func insert(outgoing messages: [MM_MOMessage])
	
	/// This method is called whenever a new mobile terminated message (either push/remote notifictaion or fetched message) is received by the Mobile Messaging SDK.
	func insert(incoming messages: [MM_MTMessage])
	
	/// This method is used by the Mobile Messaging SDK in order to detect duplicated messages persisted in the Message Storage. It is strongly recommended to implement this method in your custom Message Storage.
	/// - parameter messageId: unique identifier of a MT message. Consider this identifier as a primary key.
	func findMessage(withId messageId: MessageId) -> MMBaseMessage?
	
	/// This method is called whenever the seen status is updated for a particular mobile terminated (MT) message.
	/// - parameter status: actual seen status for a message
	/// - parameter messageId: unique identifier of a MT message
	func update(messageSeenStatus status: MMSeenStatus, for messageId: MessageId)
	
	/// This method is called whenever the delivery report is updated for a particular mobile terminated (MT) message.
	/// - parameter isDelivered: boolean flag which defines whether the delivery report for a message was successfully sent
	/// - parameter messageId: unique identifier of a MT message
	func update(deliveryReportStatus isDelivered: Bool, for messageId: MessageId)
	
	/// This method is called whenever the sending status is updated for a particular mobile originated (MO) message.
	/// - parameter status: actual sending status for a MO message
	/// - parameter messageId: unique identifier of a MO message
	func update(messageSentStatus status: MM_MOMessageSentStatus, for messageId: MessageId)
}
```

### Setting up the message storage
By default, Mobile Messaging SDK doesn't utilize any message storage. In order to set up the SDK to use the default message storage, call the `withDefaultMessageStorage()` method within the constructor chain while starting the Mobile Messaging session, for example:
```swift
// Swift
MobileMessaging.withApplicationCode(<# application code #>, notificationType: <# notification type #>).withDefaultMessageStorage().start()
```
```objective-c
// Objective-C
[[[MobileMessaging withApplicationCode: <# application code #> notificationType: <# notification type #>] withDefaultMessageStorage] start: nil];
```

In order to provide the Mobile Messaging SDK with your own custom implementation of the message storage, use following method:

```swift
// Swift
MobileMessaging.withApplicationCode(<# application code #>, notificationType: <# notification type #>).withMessageStorage(<# your custom message storage #>).start()
```

```objective-c
// Objective-C
[[[MobileMessaging withApplicationCode: <# application code #> notificationType: <# notification type #>] withMessageStorage: <# your custom message storage #>] start: nil];
```

### Using the default message storage
The default message storage has a set of convenient methods for accessing messages data:
```swift
var messagesCountersUpdateHandler: ((Int, Int) -> Void)?
func countAllMessages(completion: @escaping (Int) -> Void)
func findAllMessages(completion: FetchResultBlock)
func findMessages(withIds messageIds: [MessageId], completion: FetchResultBlock)
func findMessages(withQuery query: MMQuery, completion: FetchResultBlock)
```
and for removing messages:
```swift
func removeAllMessages()
func remove(withIds messageIds: [MessageId])
func remove(withQuery query: MMQuery)
```
For more information about the Message Storage see the in-code documentation for `MMMessageStorage` protocol, [`MMQuery`](https://github.com/infobip/mobile-messaging-sdk-ios/blob/c463fac6c9b4c6303f7b50bf3c4ebc847d6683c8/Classes/MessageStorage/StorageProtocols.swift#L14) class, `MMMessageStorageDelegate` protocol, `MMMessageStorageFinders` protocol, `MMMessageStorageRemovers` protocol. Default Core Data message storage implementation `MMDefaultMessageStorage`.

### Using queries for filtering and sorting

[Query object](https://github.com/infobip/mobile-messaging-sdk-ios/blob/c463fac6c9b4c6303f7b50bf3c4ebc847d6683c8/Classes/MessageStorage/StorageProtocols.swift#L14) is used to set up filtering, pagination and sorting for fetched messages data.

Sorting messages by timestamp:
```swift
let q = MMQuery()
q.sortDescriptors = [NSSortDescriptor(key: "createdDate", ascending: false)]
MobileMessaging.defaultMessageStorage?.findMessages(withQuery: q) { results in
    // handle fetched messages
}
```

Filtering out messages that were seen:
```swift
let q = MMQuery()
q.predicate = NSPredicate(format: "seenStatusValue == \(MMSeenStatus.NotSeen.rawValue)")
MobileMessaging.defaultMessageStorage?.findMessages(withQuery: q) { results in
    // handle fetched messages
}
```

### Security Considerations

**Database Encryption**

Since stored messages may contain sensitive user data, encrypt the database at rest using established SQLite encryption solutions.

**iOS Data Protection**

Apply iOS Data Protection file classes to the message database and related files:
- Use `NSFileProtectionCompleteUntilFirstUserAuthentication` for cases where background processing is needed while the device is locked
- Use `NSFileProtectionComplete` for stricter security, though this may limit SDK operations when the device is locked, so avoid it for message database

For more details, see [Apple's Data Protection classes](https://support.apple.com/en-om/guide/security/secb010e978a/web).

**Custom Storage for Sensitive Data**

For messages that shouldn't be persisted on disk or require short time-to-live policies, implement a custom message storage solution. This allows you to support ephemeral or selective storage based on your security and compliance requirements.


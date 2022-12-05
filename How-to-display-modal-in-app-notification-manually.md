Supported on iOS since version [9.1.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/9.1.0)

1. Disable automatic modal in-app displaying:
    1. Implement `MMMessageHandlingDelegate` protocol and return `false` from it's method `shouldShowModalInAppNotification(for message: MM_MTMessage)`:

    ```swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func shouldShowModalInAppNotification(for message: MM_MTMessage) -> Bool {
            return false
        }
    }
    ```

    2. Pass the delegate object to MobileMessaging SDK:

    ```swift
    let messageHandler = MyMessageHandlingDelegate()
    MobileMessaging.messageHandlindDelegate = messageHandler
    ```

2. At the moment `MM_MTMessage` is recieved by your app, retrieve it either of the following ways:
    - by implementing `MMMessageHandlingDelegate` protocol method `didReceiveNewMessage(message: MM_MTMessage)`
    ```swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func didReceiveNewMessage(message: MM_MTMessage) {
            // save `message` into your variable
        }
    }
    ```
    - by subscribing to `MMNotificationMessageReceived` notification ([learn more about iOS NotificationCenter](https://developer.apple.com/documentation/foundation/notificationcenter)) and retrieving the message from the notification user data ([example](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events#mmnotificationmessagereceived))

3. Display modal in-app notification for message you retrieved on the previous step:
    
    ```swift
    MobileMessaging.showModalInAppNotification(forMessage: message)
    ```
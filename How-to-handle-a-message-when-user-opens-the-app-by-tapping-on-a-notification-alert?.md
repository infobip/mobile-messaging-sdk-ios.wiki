In order to handle user tap on notification alert:

1. Implement `MessageHandlingDelegate` protocol and it's method `didPerform(action:forMessage:)`, i.e.:

    ```swift
    class MyMessageHandlingDelegate : MessageHandlingDelegate {
        func didPerform(action: NotificationAction, forMessage message: MTMessage) {
            if action.isTapOnNotificationAlert { // here you check if the action is indeed a tap on alert
                print("Message with text: \(message.text) was tapped")       
            }
        }
    }
    ```

2. Pass the delegate object to MobileMessaging SDK at the start:

    ```swift
    MobileMessaging.messageHandlindDelegate = MyMessageHandlingDelegate()
    ```
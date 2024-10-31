## Using built-in Mirror push notification feature
Mobile Messaging SDK has a built-in logic to display Mirror push notifications with a minimum development effort, more details here: [Mirror push notifications](Mirror-push-notifications)

## Writing custom handler
In order to display incoming messages (both pushed by APNs and pulled from the server) while your application is running in the foreground, you have to:

1. Implement `MMMessageHandlingDelegate` protocol and it's method `willPresentInForeground(message:withCompletionHandler:)`, i.e.:

    ```swift
    class MyMessageHandlingDelegate : MMMessageHandlingDelegate {
        func willPresentInForeground(message: MM_MTMessage?, notification: UNNotification, withCompletionHandler completionHandler: @escaping (MMUserNotificationType) -> Void) {
            completionHandler([.alert, .sound]) // the foreground notification will be displayed on top of the screen with sound
        }
    }
    ```

2. Pass the delegate object to MobileMessaging SDK:

    ```swift
    MobileMessaging.messageHandlingDelegate = MyMessageHandlingDelegate()
    ```

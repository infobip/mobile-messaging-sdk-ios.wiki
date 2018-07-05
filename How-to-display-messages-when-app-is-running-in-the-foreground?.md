## How to display messages when app is running in the foreground?

### Using built-in in-app feature
Mobile Messaging SDK has a built-in logic to display in-app messages with a minimum development effort, more details here: [In-app notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-notifications)

### Writing custom handler
In order to display incoming messages (both pushed by APNs and pulled from the server) while your application is running in the foreground, you have to:

1. Implement `MessageHandlingDelegate` protocol and it's method `willPresentInForeground(message:withCompletionHandler:)`, i.e.:

    ```swift
    class MyMessageHandlingDelegate : MessageHandlingDelegate {
        // for iOS 10.0+ the system can display notification alert for you, you only need to provide preferred options
        func willPresentInForeground(message: MTMessage, withCompletionHandler completionHandler: @escaping (UserNotificationType) -> Void) {
            completionHandler([.alert, .sound]) // the foreground notification will be displayed on top of the screen with sound
        }
        
        // for iOS before 10.0 you have to implement and present your own UI element to display the notification alert, i.e. UIAlertController:
        func didReceiveNewMessageInForeground(message: MTMessage) {
            let alertController = UIAlertController(title: "New message", message: message.text, preferredStyle: .alert)
            alertController.addAction(UIAlertAction(title: "Dismiss", style: .cancel, handler: nil))
            if let presentingVC = UIApplication.shared.keyWindow?.rootViewController {
                presentingVC.present(alertController, animated: true, completion: nil)
            }
        }
    }
    ```

2. Pass the delegate object to MobileMessaging SDK:

    ```swift
    MobileMessaging.messageHandlindDelegate = MyMessageHandlingDelegate()
    ```
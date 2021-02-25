To provide url, which should be opened on notification tap or on in-app notification primary button tap, you can use [API](https://www.infobip.com/docs/api#programmable-communications/mobile-app-messaging/send-single-push-notification) (notificationOptions.primaryButtonAction parameter, action type will be "WEB_VIEW_URL") or [Infobip portal](https://portal.infobip.com/broadcast).

No additional coding is needed, but you could [customize web view appearance](#customize-web-view-appearance) or [setup custom view controller for presenting web view](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-notifications#setup-custom-view-controller-for-presenting-in-app)

## Customize web view appearance
If you need to customize the title, toolbar appearance or activity indicator, implement the following callback function:

```swift
    class MyMessageHandlingDelegate : MessageHandlingDelegate {
        func inAppWebViewWillShowUp(_ webViewController: WebViewController, for message: MTMessage) {
            webViewController.title = "Breaking news!" // to specify a custom title
            webViewController.barTintColor = UIColor.blue // to change the toolbar color
            webViewController.titleColor = UIColor.white // to change the toolbar title color
            webViewController.tintColor = UIColor.red // to change the toolbar button color 
            webViewController.activityIndicator = YourCustomActivityIndicator() // implement your own UIView subclass that conforms to ActivityIndicatorProtocol protocol to replace the standard activity indicator
        }
    }
```
Supported on iOS since version [8.2.1](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/8.2.1).

Available actions:
*  Opening of the external web content in webView
*  Opening of the external web content in device browser
*  Opening of particular mobile app screen over deeplink

To set up action via [Broadcast](https://portal.infobip.com/broadcast) or [Journeys (formerly Flow)](https://portal.infobip.com/journeys) choose "Mobile Push" channel and specify action button properties:
- Action: Choose from the list
- URL: Provide required URL or deeplink

Also, you can set up action for push or [Mirror push notification](Mirror-push-notifications) using [API](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) by specifying `notificationOptions.primaryButtonAction`

## Implementation of action handling within the application

### Opening of the external web content in webView

Instructions can be found by the link - [How to open application WebView on message tap](How-to-open-application-webView-on-message-tap)

### Opening of the external web content in device browser

Will be opened automatically without additional coding.

### Opening of particular mobile app screen over deeplink

Example can be found by the link - [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

## Security

For enhanced security when opening URLs, you can configure trusted domains to restrict which URLs the SDK is allowed to open. See [Trusted Domains Security](Trusted-Domains-Security) for more information.

## `MM_MTMessage` object

`MM_MTMessage` object will contain following fields, depending on action, which is used.
```swift
let webViewUrl = message.webViewUrl // URL, url to display in webView
let browserUrl = message.browserUrl // URL, url to open in browser
let deeplink = message.deeplink     // URL, deeplink url
```

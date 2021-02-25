Supported on iOS since version [8.2.1](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/8.2.1).

Available actions:
*  Opening of the external web content in webView
*  Opening of the external web content in device browser
*  Opening of particular mobile app screen over deeplink

To define which action to perform on notification tap or on in-app notification primary button tap you can use [API](https://www.infobip.com/docs/api#programmable-communications/mobile-app-messaging/send-single-push-notification) (`notificationOptions.primaryButtonAction parameter`) or [Infobip portal](https://portal.infobip.com/broadcast).

## Implementation of action handling within the application

### Opening of the external web content in webView

Instructions can be found by the link - [How to leverage in app web view to forward users to web pages](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-leverage-in-app-web-view-to-forward-users-to-web-pages)

### Opening of the external web content in device browser

Will be opened automatically without additional coding.

### Opening of particular mobile app screen over deeplink

Example can be found by the link - [How to use "deeplink" to land user to a particular app page?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-use-%22deeplink%22-to-land-user-to-a-particular-app-page%3F)

## `MTMessage` object

`MTMessage` object will contain following fields, depending on action, which is used.
```swift
let webViewUrl = message.webViewUrl // URL, url to display in webView
let browserUrl = message.browserUrl // URL, url to open in browser
let deeplink = message.deeplink     // URL, deeplink url
```
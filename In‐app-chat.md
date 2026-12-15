**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

- [Prerequisites](#prerequisites)
- [Example application](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In-app-chat-example-application-guide)
- [Display In-app chat view](#display-in-app-chat-view)
- [Chat setup error screen and error banners](#chat-setup-error-screen-and-error-banners)
- [Customer's Chat History](#customers-chat-history)
- [Authenticated chat](#authenticated-chat)
	- [Privacy Manifest](#privacy-manifest)
- [Customize In-app chat view](#customize-in-app-chat-view)
	- [Light and dark mode](#light-and-dark-mode)
	- [Provide your own UI for error alerts](#provide-your-own-ui-for-error-alerts)
- [Sending attachments](#sending-attachments)
	- [Attachments preview](#attachments-preview)
	- [Supported attachment types](#supported-attachment-types)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Multiple chat threads](#multiple-chat-threads)
- [Chat and push notifications](#chat-and-push-notifications)
	- [Customising push notification content](#customising-push-notification-content)
	- [Presenting chat when push notification is tapped](#presenting-chat-when-push-notification-is-tapped)
	- [Control when notifications appear](#control-when-notifications-appear)
- [Chat badge count on app icon](#chat-badge-count-on-app-icon)
- [Handling URLs and Deeplink Interactions](#handling-urls-and-deeplink-interactions)
- [Voice and video calls](#voice-and-video-calls)
- [Library events](#library-events)
- [Livechat Widget API](#livechat-widget-api)
- [Troubleshooting](#troubleshooting)
- [Legacy UI](#legacy-ui)


# Prerequisites

InAppChat is the mobile component for connecting and interacting with [Infobip's LiveChat](https://www.infobip.com/docs/live-chat) product. Built on top of [Mobile Messaging SDK](https://github.com/infobip/mobile-messaging-sdk-ios), InAppChat requires from you a careful setup, both in your mobile app and in Infobip's portal. The following steps must be prepared in order to ensure the chat communication:

**Step 1:** 

You must include and setup the Mobile Messaging SDK in your application. If you haven't already, please follow its [quick start guide](https://github.com/infobip/mobile-messaging-sdk-ios#quick-start-guide) carefully (***Important***: note how the first point in this guide is about defining a mobile application in Infobip's Portal page: you will need this application instance in the next step). Only by being able to receive a `pushRegistrationId` in your device at the end of the quick start guide (it is a good idea to enable and check the console debug logs for its response), you'll be able to successfully connect to InAppChat. 

**Note**: When creating a mobile app instance in portal (and generating your p12 file), make sure you target for your desired enviroment: sandbox certificates will work while debugging in Xcode, but Apple Store or Testflight requires a production one.

**Step 2:**

You need to [create a LiveChat Widget](https://www.infobip.com/docs/live-chat/getting-started#mobile-in-app-chat$0) in Infobip's portal page. Once your widget is created with the parameters you want, save it. Once saved, you must link it to your application created in the previous step. For doing so, in your widget's tabs, navigate to *Audience and Availability* → *Mobile Applications*, and select your mobile application profile. Then save again, and your widget will be ready to be used.

**Step 3:**

If you added Mobile Messaging as a dependency using [Swift Package Manager](Integration-via-Swift-Package-Manager), you will need to include ***InAppChat*** as library embedded in your app's target, and then import it with:
```
import MobileMessaging
import InAppChat
import LiveChatUI
```

> ### Notice
> CocoaPods integration is **DEPRECATED** and not supported from SDK version [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) onwards. The CocoaPods instructions below apply to earlier SDK versions only.

If you added Mobile Messaging using cocoapods, you can add InAppChat as dependency by including the following line in your `Podfile`:
```
pod 'MobileMessaging/InAppChat'
```
and simply importing:
```
import MobileMessaging
```

In order for your app to retrieve the chat widget parameters, you need to include the command `withInAppChat()` before you start MobileMessaging, as this example:

```swift
MobileMessaging
	.withApplicationCode(<# your application code #>, notificationType: <# your notifications types preferences #>)?
	.withInAppChat() // this line prepares In-app chat service to start
	.start()
```

`withInAppChat()` enables the chat service. If you wish for the SDK to open the chat when a push notification for it is tapped, you need to define the selected UI framework (`.uikit` or `.swiftUI`) as shown in [Presenting chat when push notification is tapped](#presenting-chat-when-push-notification-is-tapped). You can also handle inbound taps in your own message handling delegate.

# Display In-app chat view

Mobile Messaging In-app chat SDK provides a built-in, ready-to-use chat view which you can quickly embed into your own application. Note: if you need to access the old UI implementation, or need to support iOS 15, please read the section about [Legacy UI](#legacy-ui).

> ### Notice
> Since version 16.1.0, the chat offers a new design as its default for new widgets. For old widgets, the look of the legacy chat will keep showing until "new design" is toggled in your widget setup in Infobip's web portal. We recommend to enable new design as the old design will be eventually deprecated. Legacy UI documentation, if needed, can be found in the  [Legacy UI](#legacy-ui) section.
> From that same version 16.1.0, there is also an entirely new, pure SwiftUI way of displaying the chat:
> * `MMChatSwiftUIView` (SwiftUI, iOS 16+) always renders the new design (for the chat composer) in pure SwiftUI.
> * `MMChatViewController` (UIKit) remains as the UIKit compatible option. (Note that old `MMChatView` is now deprecated and should be replaced with `MMChatSwiftUIView`)

## Showing the chat in SwiftUI

The SDK provides `MMChatSwiftUIView`, a pure SwiftUI view (requires iOS 16+) for embedding the chat directly in your SwiftUI hierarchy.

**Simplest usage:**
```swift
NavigationStack {
    NavigationLink("Chat") {
        MMChatSwiftUIView()
    }
}
```

`embedsNavigationStack` defaults to `false`, so the example above uses the surrounding `NavigationStack`. Pass `true` when presenting the chat without a navigation container, such as directly in a sheet.

`MMChatSwiftUIView` accepts optional parameters:

```swift
MMChatSwiftUIView(
    settings: .mmDefault,       // theme/texts/icons — see Customize In-app chat view
    embedsNavigationStack: false,
    onLeaveScreen: {
        // called when the user backs out of the chat entirely (e.g. from a multi-thread widget's thread list)
    }
)
```

For a fully custom composer (message input bar), pass your own type conforming to `LCUIChatComposing`:
```swift
MMChatSwiftUIView(composer: MyComposerView.self)
```
See [Customize In-app chat view](#customize-in-app-chat-view) for how to build one.

`MMChatSwiftUIView` also accepts an optional `callbacks: MMChatSwiftUIViewCallbacks` parameter, letting you hook into this specific chat instance's lifecycle and, via `onMakeActions`, obtain a live `MMChatSwiftUIViewActions` handle to drive it (change language, send messages/contextual data, manage threads, stop/restart its connection):
```swift
@State private var actions: MMChatSwiftUIViewActions?

MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(
    jwtProvider: { yourValidJWT() },                       // see Authenticated chat
    onChatStateChange: { state in /* ... */ },             // see Multiple chat threads
    onChatEnabled: { enabled in /* ... */ },               // service availability while this chat view is visible
    onUnreadMessagesCountChange: { count in /* ... */ },   // see Unread chat push messages counter
    onChatException: { exception in return .noDisplay },   // see Provide your own UI for error alerts
    onBackAction: {
        // return `true` to allow the navigation to pop the chat entirely, or `false` if you handled the back action yourself.
        // This relates to multi-thread capable widgets, and we recommend letting it undefined unless you want full control on how the chat navigates internally
        return true
    },
    onMakeActions: { actions = $0 }
))
```

> ### Notice
> `MMChatSwiftUIView` has, by default, a swipe gesture for navigating to the previous screen. If you want to disable it (for example, because you don't have a back button in the navigation, or your chat is not presented full screen), you can alter this behaviour with the `MMChatSwiftUIView` method `backSwipeEnabled`.

```swift
MMChatSwiftUIView()
    .backSwipeEnabled(false) // enabled by default
```

See the [ChatExample](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/ChatExample) project for full examples, including custom composers, theming, and callbacks (search for `CallbacksChatScreen`).

> ### Notice
> To enable your chat entry point only after the SDK has synced its chat configuration, register an `MMInAppChatDelegate` before presenting chat and use `inAppChatIsEnabled(_:)`. If you present chat with missing setup, the SDK can show a [setup error screen](#chat-setup-error-screen-and-error-banners).
>
> Once `MMChatSwiftUIView` appears, `onChatEnabled` reports service availability to that view. Use `onMakeActions` to obtain its actions handle and `onChatStateChange` to enable controls when the widget reaches the state each action needs.

## Showing the chat in UIKit

Given that `MMChatViewController` is already a view controller, presenting it is easy. You can generate a chat view controller with its own navigation (and a dismiss(x) button), with the following code.

Note: `rootVC` below is the existing root view controller of your main window:

```swift
let chatVC = MMChatViewController.makeRootNavigationViewController()
rootVC.present(chatVC, animated: true)
```

If your app already has a navigation controller, push the chat view controller onto its stack:
```swift
let vc = MMChatViewController.makeChildNavigationViewController()
navigationController?.pushViewController(vc, animated: true)
```

Multi-thread widgets need a visible navigation bar for the back button that returns users to the thread list. Push the chat onto an existing navigation controller or present the navigation controller returned by `makeRootNavigationViewController()`.

Use the bare modal returned by `makeModalViewController()` only for single-thread widgets:
```swift
let chatVC = MMChatViewController.makeModalViewController()
rootVC.present(chatVC, animated: true)
```

All three `make...` factory methods above also accept an optional `newDesignSettings: LCUIChatSettings = .mmDefault` parameter, applied only while the new SwiftUI-based design is active (see [Customize In-app chat view](#customize-in-app-chat-view)):
```swift
let chatVC = MMChatViewController.makeRootNavigationViewController(newDesignSettings: LCUIChatSettings(theme: myTheme, texts: .mmLocalizedDefault))
rootVC.present(chatVC, animated: true)
```

> ### Notice
> The SDK retrieves the correct values internally so the chat can connect and load. You'll know it's ready when MMInAppChatDelegate's `inAppChatIsEnabled()` method receives `true`. If you try to present the chat before it's ready, you'll see an [error screen](#chat-setup-error-screen-and-error-banners) instead.

# Chat setup error screen and error banners

There are cases where chat cannot connect and/or load, for reasons such as misconfiguration in Infobip's portal side (improper environment, expired certificate, person removed, etc.), a system error, throttling or a mistake in the integration. When this happen, MMInAppChatDelegate's method inAppChatIsEnabled() will not return true. If you display the chat before this happens, a specific error screen will be displayed instead of the chat as shown below.

<center>
  <img src="Images/ChatSetupError.png"
       alt="Chat setup error screen"
       width="33%">
</center>

The easiest way to make the error screen appear is by setting an incorrect mmApplicationCode value, and then trying to show the chat.

When errors happen, the SDK sends exceptions with valuable [error codes](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Classes/Chat/MMChatErrors.swift) in MMInAppChatDelegate's method [didReceiveException](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#provide-your-own-ui-for-error-alerts), for further troubleshooting.

The colours on the chat setup screen error and the banners are affected also by the custom settings. See [Customize In-app chat view](#customize-in-app-chat-view) for details.

# Customer's Chat History

When your app is installed, it is assigned a set of ids for receiving push notifications and connecting to LiveChat. And also a "person" entity is created on Infobip side, automatically, and mostly empty, for that installation. 

While having an anonymous customer/person fits some use cases, most likely you have an authenticated customer you can/want to identify (for example by his/her email, phone number, or some other unique id). Fortunately, you can use the [Personalize feature](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations) of Mobile messaging to not only to link your customer to your app installation, but also for recovering the chat history of that customer.

Once your app has received the push registration, [personalize your customer](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations) and, next time the chat is shown, previously sent messages will be presented, recovering the open conversation.

There is also option to [depersonalize](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations#depersonalization), that reverts the customer to its original, anonymous state, emptying the chat history. This is a common/suggested practice in log-out flows.

# Authenticated chat

If your LiveChat widget requires customer authentication, combine SDK Personalization with a JWT (JSON Web Token). Supply a fresh JWT each time the SDK requests one. See the [token generation instructions](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers).

The authentication will use a unique identifier for your user, that can be an email address, a phone number, or an external identifier. It is crucial for this identifier to be valid, and to match the identity defined in the Personalization - there will be an authentication error otherwise. 

In ChatExample, configure the application code and the JWT-enabled widget’s signing values, then select **Advanced → Authenticated chat → Authenticate & open chat**. This personalizes the installation and opens the demo chat. To try the notification path, dismiss chat, leave **Allow opening chat from notifications** enabled, and tap an inbound chat notification for that installation. You can also relaunch the app by tapping the notification. After personalization succeeds, the demo saves the identity type and value selected on the Authenticated chat screen for use after a cold launch. Its retained `AppDelegate` uses that selection to generate a fresh JWT for both the authenticated sheet and chat opened from a push. The demo clears the saved selection when you depersonalize or switch to the separate Personalize flow.

**SwiftUI views you create.** To supply tokens directly to one `MMChatSwiftUIView` instance, set `jwtProvider` in its `callbacks`.

```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(
    jwtProvider: { generateFreshJWTForSignedInUser() }
))
```

**UIKit and SDK-managed notification presentation.** Implement `MMInAppChatDelegate.getJWT()` to supply a fresh JWT for the signed-in user. When a push tap opens a new `MMChatSwiftUIView`, the notification presenter creates its own callbacks and obtains the token from the delegate. See [Presenting chat when push notification is tapped](#presenting-chat-when-push-notification-is-tapped).

```swift
extension AppDelegate: MMInAppChatDelegate {
    func getJWT() -> String? {
        generateFreshJWTForSignedInUser()
    }
}
```

In your app delegate’s launch setup, enable chat with `withInAppChat(...)` and assign `MobileMessaging.inAppChat?.delegate = self` before the first chat loads. ChatExample registers the delegate immediately after calling `start()` in the same launch callback. If you use a separate delegate object, keep a strong reference in an app-level owner because the SDK holds the delegate weakly.

## Privacy Manifest

Apple requires from you to describe the reason for sharing your user's identity data. Before doing personalization of your user with actual identity values (such as phone number, email address, name, etc.), remember to include the privacy category affected, as well as the purpose for the sharing, within your PrivacyInfo file, as described in the [official documentation](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

# Customize In-app chat view

Customisation of the chat design is done through a single `LCUIChatSettings` value, bundling `theme`, `texts`, `icons` and `constraints`, passed to `MMChatSwiftUIView(settings:)` or to `MMChatViewController`'s `newDesignSettings` (see [Display In-app chat view](#display-in-app-chat-view)).

```swift
let brandColor = Color(UIColor(hexString: "C2410C"))

let theme = LCUIChatTheme(
    lightPrimaryColor: brandColor,
    darkPrimaryColor: brandColor,
    // `prefersLiquidGlass` defaults to `true`, and it is ignored below iOS 26
    layout: LCUIChatTheme.Layout(prefersLiquidGlass: false))

let icons = LCUIChatIcons(
    attachments: LCUIChatIcons.Attachments(addButton: Image(systemName: "plus.circle.fill")),
    sendButton: Image(systemName: "arrow.up.circle.fill"))

// Only the theme and the icons are customised here: `texts` keep the SDK-localised defaults, and `constraints` the widget's defaults
MMChatSwiftUIView(settings: LCUIChatSettings(theme: theme, texts: .mmLocalizedDefault, icons: icons))
```

The variables `lightPrimaryColor`/`darkPrimaryColor` define the accent colour per colour mode. Both parameters are optional. When omitted, the chat uses the widget's configured accent colours where available. Secondary and background colours come from fixed light/dark palettes, and the send button's colours are derived from that accent.

> ### Notice
> The SDK's default settings, `LCUIChatSettings.mmDefault` (the default value of `MMChatSwiftUIView`'s `settings` and of the `make...` factories' `newDesignSettings`), use `LCUIChatTexts.mmLocalizedDefault`: translations based on the language assigned to the SDK. However, `LCUIChatSettings(...)`'s own initializer defaults `texts` to `LCUIChatTexts()`, which contains English-only strings. So whenever you create your own `LCUIChatSettings` and want to keep the SDK localisation, pass `texts: .mmLocalizedDefault` explicitly, as in the example above. You can also replace the values, as shown below:

If you do want to override the default localised wording (we support multiple language), supply your own `LCUIChatTexts`:
```swift
let texts = LCUIChatTexts(
    sendAMessage: "Ask us anything...",
    cancel: Text("Dismiss"),
    send: Text("Go"))

MMChatSwiftUIView(settings: LCUIChatSettings(theme: theme, texts: texts, icons: icons))
```

`LCUIChatConstraints` (for max message length, allowed attachment types/sizes, etc) values are fetched from your widget configuration in Infobip's Portal, and we do not recommend altering unless strictly necessary.

For a fully custom composer (message input bar), conform to `LCUIChatComposing`, available on iOS 16 and later. Bind the text field to the SDK's text binding so chat can save and restore drafts as the user switches threads. Keep forwarding text changes and use the attachment binding and send callback for a staged file.

```swift
import SwiftUI
import InAppChat
import LiveChatUI

@available(iOS 16, *)
struct MyComposerView: LCUIChatComposing {
    @Environment(\.lcuiChatSettings) private var settings
    @State private var fallbackText = ""
    private let configuration: LCUIChatComposerConfiguration

    init(configuration: LCUIChatComposerConfiguration) {
        self.configuration = configuration
    }

    private var text: Binding<String> { configuration.text ?? $fallbackText }
    private var selectedAttachment: LCUIChatAttachment? {
        configuration.attachment?.wrappedValue
    }

    private var canSend: Bool {
        guard configuration.isEnabled,
              UInt(text.wrappedValue.count) <= settings.constraints.maximumCharacterCount
        else { return false }
        if selectedAttachment != nil { return configuration.onSendAttachment != nil }
        return !text.wrappedValue.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    }

    var body: some View {
        VStack {
            if let selectedAttachment {
                LCUIChatComposerAttachmentThumbnail(attachment: selectedAttachment) {
                    configuration.attachment?.wrappedValue = nil
                    selectedAttachment.discard()
                }
                .id(selectedAttachment.id)
            }

            HStack {
                Button(action: configuration.onAttachmentTapped) {
                    Image(systemName: "paperclip")
                }
                .disabled(!settings.constraints.isAttachmentUploadEnabled || selectedAttachment != nil)

                TextField(settings.texts.sendAMessage, text: text)
                    .onChange(of: text.wrappedValue) { configuration.onTextChange($0) }

                Button(action: submit) { 
                    settings.texts.send 
                }
                    .disabled(!canSend)
            }
        }
        .disabled(!configuration.isEnabled)
    }

    private func submit() {
        guard canSend else { return }
        let message = text.wrappedValue
        if let selectedAttachment, let sendAttachment = configuration.onSendAttachment {
            configuration.attachment?.wrappedValue = nil
            text.wrappedValue = ""
            sendAttachment(message, selectedAttachment)
        } else {
            configuration.onSend(message)
            text.wrappedValue = ""
        }
    }
}

MMChatSwiftUIView(composer: MyComposerView.self)
```

See the [ChatExample](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/ChatExample) project (`MinimalChatComposerView.swift`, `ShowChatListView.swift`) for full, real-world examples of theming and custom composers.

**Note:** `LCUIChatSettings` only takes effect while the new design is active. If your widget still runs the previous UI (see the notice in [Display In-app chat view](#display-in-app-chat-view)), customisation goes through `MMChatSettings` instead — documented under [Legacy UI](#legacy-ui).

## Light and dark mode

Use `setUIMode(_:)` to set the in-app chat appearance / color-mode. It will be used the next time the chat opens, and also is applied in run time. The default, `.auto`, follows the system appearance; `.light` and `.dark` force the corresponding colors. 

```swift
MobileMessaging.inAppChat?.setUIMode(.dark)
MobileMessaging.inAppChat?.setUIMode(.auto) // Follow system appearance again.
```

## Provide your own UI for error alerts

By default, when something goes wrong, In App Chat presents an alert banner with the received localised error description (if it exists). An example could be, a no Internet connection scenario. You don't need to do anything for this to work.

But you can control which messages are presented in this alert, and even avoid all the alerts altogether, if you wish a refined UI control or provide an error UI of your own. You can decide, per exception, whether it is presented (returning `MMChatExceptionDisplayMode.displayDefaultAlert`) or not (`.noDisplay`, in which case you can present your own UI).

**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onChatException`:**
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(
    onChatException: { exception in
        print(exception.message ?? "Exception code \(exception.code)")
        // Here you can present an error UI of your own
        return .noDisplay // you can alternatively allow displaying the default banner with .displayDefaultAlert
    }
))
```

**UIKit (`MMChatViewController`), or as a SwiftUI fallback when no `onChatException` callback is supplied, via `MMInAppChatDelegate`:**
```swift
func didReceiveException(_ exception: MMChatException) -> MMChatExceptionDisplayMode  {
    print(exception.message ?? "Exception code \(exception.code)")
    // Here you can present an error UI of your own
    return .noDisplay // you can alternatively allow displaying the default banner with .displayDefaultAlert
}
```
If neither is declared, the default banner will be presented.

**Note:** For the full list of error codes and descriptions, please visit [this page](https://www.infobip.com/docs/essentials/api-essentials/response-status-and-error-codes#live-chat-error-codes).

# Sending attachments

In order to be able to choose attachment, you application need to be able to open photo library to choose the file or use camera and microphone to capture photo and video. By the Apple policies you will need to add following keys with text descriptions to your App's Info.plist file:
* NSPhotoLibraryUsageDescription
* NSCameraUsageDescription
* NSMicrophoneUsageDescription

To enable document picker, you will need to turn on the iCloud Documents capabilities in Xcode.

<center><img src="Images/InAppChatiCloudCaps.png" alt="iCloud Capabilities"></center>

## Attachments preview

Supported file types are Images, Videos and PDFs.

In order to be able to save attachment to photo library, by the Apple policies you will need to add following key with text description to your App's Info.plist file:

* NSPhotoLibraryAddUsageDescription

## Supported attachment types

By default, In-app chat supports the file types listed in the table below. If the Livechat widget is configured with [custom attachment settings](https://www.infobip.com/docs/live-chat/message-types#custom-allowed-extensions), In-app chat will follow that configuration instead.

| Media type | File size limit | File format                                                                                                                |
|------------|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| image      | 10MB            | .jpg, .jpeg, .jpe, .bmp, .gif, .svg, .svgz, .png, .tiff, .tif                                                              |
| video      | 10MB            | .avi, .mpeg, .mpg, .mpe, .m1v, .m2v, .qt, .mov, .mp4, .mp4v, .mpg4                                                         |
| audio      | 10MB            | .aac, .mpga, .mp2, .mp2a, .mp3, .m2a, .m3a, .oga, .ogg, .spx, .opus, .wav                                                  |
| others     | 10MB            | .doc, .dot, .docx, .xls, .xlm, .xla, .xlc, .xlt, .xlw, .xlsx, .pdf, .txt, .text, .conf, .def, .list, .log, .in, .xml, .xsl |

# Unread chat push messages counter

Starting from version 9.2, new API is available to get and reset current unread chat push messages counter. The counter increments each time the application receives chat push message (this usually happens when chat screen is inactive or the application is in background/terminated state).
In order to get current counter value use following API:
```swift
if let count = MobileMessaging.inAppChat?.getMessageCounter {
//use the count the way that suits you
}
```

MobileMessaging SDK automatically resets the counter to 0 whenever user opens the chat screen. However, use the following API in case you need to manually reset the counter:
```swift
MobileMessaging.inAppChat?.resetMessageCounter()
```

Choose how to observe counter updates based on where you display the count.

**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onUnreadMessagesCountChange`:**
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(
    onUnreadMessagesCountChange: { count in
        //use the count the way that suits you
    }
))
```

**App-wide badge (SwiftUI or UIKit)**

Read `getMessageCounter` for the initial count and use `MMInAppChatDelegate.didUpdateUnreadMessagesCounter(_:)` for subsequent changes, including after chat is dismissed. Register the delegate before presenting chat and keep a strong reference to it for as long as the badge needs updates. The SDK holds the delegate weakly and forwards updates to it even while the SwiftUI view callback is active.

```swift
import UIKit
import MobileMessaging
import InAppChat

// Use a controller your app retains outside the chat presentation.
class RootViewController: UIViewController, MMInAppChatDelegate {
    override func viewDidLoad() {
        super.viewDidLoad()
        MobileMessaging.inAppChat?.delegate = self
    }
    //...
    func didUpdateUnreadMessagesCounter(_ count: Int) {
        //use the count the way that suits you
    }
}
```

#  Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using the system locale settings, but you can easily change the language any time you need.

For example, before showing the chat view controller, you can provide your locale string, and it wil be used the next time chat is presented:

```swift
// These are all valid formats for "Spanish" locale
MobileMessaging.inAppChat?.setLanguage("es_ES")
MobileMessaging.inAppChat?.setLanguage("es-ES")
MobileMessaging.inAppChat?.setLanguage("es")
```

And if you have the chat presented and loaded, you can change the language directly into it in real time (using the predefined MMLanguage's values):

> ### Notice
> Localization in chat happens only within the app, not outside. This means, your push notification content won't be translated in real time: push notification will only reflect the default language of your Livechat widget, as defined in Infobip web portal. But there is a solution: you can entirely customise the title and body of the push notifications, including applying localizations, by using a Notification Service Extension as [explained here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS). 


**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onMakeActions`:**
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(onMakeActions: { actions in
    Task {
    	do {
        	try await actions.setLanguage(.es)
        } catch {
        	// do your error handling
        }
    }
}))
```

**UIKit (`MMChatViewController`):**
```swift
let vc = MMChatViewController.makeModalViewController()
// chat is presented, loaded, and you need to change its language
do {
    try await vc.setLanguage(.es)
    // all went as expected or chat is not presented yet
} catch {
    print("Error changing language: \(error)")
}
```

**Universal, works regardless of the presented UI (or when no chat is currently on screen):**
```swift
MobileMessaging.inAppChat?.setLanguage("es")
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
let vc = MMChatViewController.makeModalViewController()
vc.setLanguage(.es) { error in
    // if error is nil, all went as expected or chat is not presented yet
}
```

</p>
</details>

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Inbox (formerly Conversations) via In-App Chat SDK. The data can be send any time, several times, with only one restriction: the chat must be already loaded and presented, and the communication should have started (meaning, there are messages visible and not the initial “Start the chat” button). The data sent will be automatically linked to the conversationId and accountId internally.

There are two parameters:
1. The mandatory data, sent as string, in the format of Javascript objects and values (for guidance, it must be accepted by JSON.stringify())
2. And optionally, a multithread strategy that can be left empty, and will use `ACTIVE` as the default. Possible values are:
    -   `ACTIVE`: Sends metadata to the current active conversation for the widget.
    -   `ALL`: Sends metadata to all non-closed conversations for the widget.
    -   `ALL_PLUS_NEW`: Sends metadata to all non-closed conversations for the widget and to any newly created conversations within the current session. If you send an event of a different type in the same session after using `ALL_PLUS_NEW`, it will override the previous metadata settings, and newly created chats will no longer receive metadata from the earlier usage of `ALL_PLUS_NEW`.


**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onMakeActions`:**
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(onMakeActions: { actions in
    Task {
    	do {
        	try await actions.sendContextualData("{name: 'Robert'}")
        } catch {
        	// do your error handling
        }
    }
}))
```

**UIKit (`MMChatViewController`):**
```swift
// Having created your MMChatViewController instance
let vc = MMChatViewController.makeChildNavigationViewController()
// Present and wait till the chat is loaded and ready, then simply call
do {
    try await vc.sendContextualData("{name: 'Robert'}")
} catch {
    print("Error: \(error)")
}
```

Alternatively, use the [Livechat Widget API](#livechat-widget-api) version shown below in [Sending Contextual Data without presenting chat](#sending-contextual-data-without-presenting-chat) — it works the same regardless of the presented UI, or whether the chat is currently on screen at all. 

## Sending Contextual Data without presenting chat
It is possible to send contextual data without presenting or starting the chat. The method can be invoked many times, but only the last data will be stored in the conversation (the contextual data is always overwritten).

There are two possible scenarios:
1. Contextual data is queued **before chat is present and loaded**. In-app chat SDK stores the data and automatically sends it once the chat is loaded and there is a thread created.
2. Contextual data is sent when **chat is present and loaded**. In a single thread, the data will be sent to an open conversation. In [multi-thread](#multiple-chat-threads), LiveChat widget tracks a list of open conversations, and based on the strategy, it will either send it to a currently `ACTIVE` thread, `ALL` threads, or `ALL_PLUS_NEW` for future created threads and the existing ones.

```swift
// Works regardless of the presented UI, and whether the chat is on screen at all
do {
    try await MobileMessaging.inAppChat?.api.sendContextualData("{name: 'Robert'}", multiThreadStrategy: .ALL_PLUS_NEW)
} catch {
    print("Error: \(error)")
}
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
MobileMessaging.inAppChat?.api.sendContextualData("{name: 'Robert'}", multiThreadStrategy: .ALL) { error in
    print("Contextual data sent with: " + (error?.localizedDescription ?? "Success"))
}
```

</p>
</details>

# Multiple chat threads

Default LiveChat widget (name of the channel InAppChat uses) works with single chat threads: one customer can only have one single open conversation. But the LiveChat widget could be created, in Customer Portal, with support for multiple chat threads. 

<img width="628" alt="beSettingMT" src="https://user-images.githubusercontent.com/11720218/203029753-2d7722c3-177b-4f27-9447-af14518169d4.png">

When the setting above is enabled, the InAppChat UI will automatically offer in mobile:

- A list (initially empty) of all the unsolved conversation threads the user has opened.
- A button to "Start new chat" thread.
- The capability to navigate to each specific chat thread upon tapping in them.

<img width="400" alt="Chat thread list" src="Images/chatThreadList.png">

### Presenting and hiding the Chat Input on multi-thread widgets

The SDK shows and hides its chat input as users move between the thread list and a conversation. In UIKit, the SDK places the button that returns users to the thread list in the navigation bar. Use a navigation controller with a visible bar for multi-thread chat, as shown in [Showing the chat in UIKit](#showing-the-chat-in-uikit).

In SwiftUI, present `MMChatSwiftUIView` inside an existing `NavigationStack` or set `embedsNavigationStack: true` when the chat needs its own stack. To intercept back navigation, use `callbacks.onBackAction`:
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(onBackAction: {
    // return `true` to leave the chat entirely (triggers `onLeaveScreen`/dismiss),
    // or `false` if you handled it yourself (e.g. navigated back to the threads list)
    return true
}))
```

If you want to observe chat state changes yourself — for instance, to drive chrome of your own around the chat, or to show/hide a completely custom input — you can do so as follows.

**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onChatStateChange`:**
```swift
MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(onChatStateChange: { state in
    // hide your own chat input for any state that represents a "chatting unavailable" scenario,
    // such as those containing "list", "loading" or "close" on its name
}))
```

You can find further details in the definition of [MMChatWebViewState](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Classes/Chat/WebView/ChatWebView.swift).

# Chat and push notifications

## Customising push notification content

In order to customise the content (title and text body) of the push notifications received for chat messages, you need to create a Notification Service Extension and apply your desired modifications as explained [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS#customising-the-push-notification-content).

## Presenting chat when push notification is tapped

There are two kinds of chat notification taps:
- **Inbound chat message:** Select a push presentation mode in `withInAppChat` to have the SDK present the chat. Without a mode, the SDK does not present chat; your app can still handle the tap through `inAppInboundLiveChatPushTapped(for:)`.
- **Broadcast "open chat" action:** If the action includes a keyword, the SDK sends it to the existing conversation on a single-thread widget or creates a thread on a multi-thread widget.

Choose the SDK presentation mode for inbound taps based on your app's UI. The selected mode also controls SDK presentation for broadcast actions.

### SwiftUI

Select `.swiftUI` before starting the SDK. This lets a tap that launches a killed app wait for the SwiftUI root view:

```swift
MobileMessaging.withApplicationCode(appCode, notificationType: [.alert, .sound])?
    .withInAppChat(pushPresentationMode: .swiftUI)
    .start()
```

Attach the `mmChatNotificationPresentation` modifier to the root view where chat should appear. The modifier alone does not opt in to automatic presentation:

```swift
ContentView()
    .mmChatNotificationPresentation()
```

The modifier presents `MMChatSwiftUIView` and opens the tapped conversation once chat is ready. Its optional `shouldPresent` async closure can return `false` to suppress both presentation and chat actions for a tap - for example, in case you consider your user as not-authenticated and taps must be ignored. 

The default call above works without additional settings.

For a widget that requires JWT authentication, register and retain an `MMInAppChatDelegate` that implements `getJWT()` at app launch. A chat created by `mmChatNotificationPresentation` uses its own callbacks, so it cannot use the `jwtProvider` from your in-app chat view. Follow the delegate setup in [Authenticated chat](#authenticated-chat).

If your in-app `MMChatSwiftUIView` uses custom `LCUIChatSettings`, pass the same settings to `mmChatNotificationPresentation(settings:)` so a chat created after a notification tap uses that appearance too. The modifier cannot read settings from a different chat view. For example:

```swift
// Override only the layout and keep the default accent colour behaviour.
let chatSettings = LCUIChatSettings(
    theme: LCUIChatTheme(layout: .init(prefersLiquidGlass: false)),
    texts: .mmLocalizedDefault)

ContentView()
    .mmChatNotificationPresentation(settings: chatSettings)
```

Use `chatSettings` with `MMChatSwiftUIView(settings:)` elsewhere in your app as well. When a tap routes into an already open chat, that chat keeps its existing settings. See [Customize In-app chat view](#customize-in-app-chat-view) for all settings options.

To present inbound chat messages yourself, use plain `withInAppChat()` without a push presentation mode and implement `MMMessageHandlingDelegate.inAppInboundLiveChatPushTapped(for:)`. The SDK calls it promptly with the tapped message, without presenting chat or navigating; use `message.chatThreadId` when your UI opens the thread. This callback also takes precedence if you have selected either SDK presentation mode.

```swift
final class ChatPushDelegate: NSObject, MMMessageHandlingDelegate {
    func inAppInboundLiveChatPushTapped(for message: MM_MTMessage) {
        // Present your chat UI and open message.chatThreadId when available.
    }
}

MobileMessaging.messageHandlingDelegate = yourDelegateInstance
```

Keep a strong reference to your delegate instance while your app handles chat notification taps.

For a broadcast "open chat" action, implement `MMMessageHandlingDelegate.inAppOpenLiveChatActionTapped(for:)` if your app handles presentation. The SDK calls your delegate without waiting for the widget or presenting chat; when a keyword is present, it still sends the keyword after the widget becomes available. Assign your message handling delegate to MobileMessaging as shown above.

The ChatExample app included in the SDK shows how to use this functionality.

**Note:** SwiftUI notification presentation requires iOS 16 or later and a widget using the new design; otherwise, the SDK uses UIKit presentation. The SDK tracks one SwiftUI notification presentation host per app. If you install the modifier in multiple windows, the most recently appeared instance receives taps; other windows are not selected automatically (this is important if you support multiple windows in an iPad app, for example). If you select `.swiftUI` but no host appears for a supported widget, the tap is discarded rather than opening a UIKit screen.

### UIKit

Select `.uikit` before starting the SDK to have it present chat for inbound message taps:

```swift
MobileMessaging.withApplicationCode(appCode, notificationType: [.alert, .sound])?
    .withInAppChat(pushPresentationMode: .uikit)
    .start()
```

When the SDK presents chat with UIKit, it uses the view controller returned by `MMMessageHandlingDelegate.inAppPresentingViewController(for:)`, or the topmost visible view controller if you do not implement that method or do not assign `MobileMessaging.messageHandlingDelegate`. If chat is already loaded, the SDK routes the tap into that chat.

Broadcast "open chat" actions use UIKit presentation by default with plain `withInAppChat()`. No notification tap delegate is required for SDK-managed presentation.

To control presentation yourself, implement `inAppInboundLiveChatPushTapped(for:)` for inbound taps or `inAppOpenLiveChatActionTapped(for:)` for broadcast actions. These callbacks take precedence over SDK presentation.

## Control when notifications appear

InAppChat decides automatically when to display/receive push notifications for incoming messages events based on the following rules:
* If Chat is not loaded/disconnected => Push notifications will be received
* If your app is in the background or a device is locked regardless of its connection status => Push notifications will be received
* If the app is in the foreground and chat is loaded/connected => Push notification will NOT be received

Given the fact that a chat could be loaded/connected but your app may have it hidden (e.g. behind another view) we provide you with the flexibility to control the logic above: You can still receive or stop push notifications in the foreground with these methods: `stopConnection` and `restartConnection`.

**UIKit (`MMChatViewController`):**

```swift
let vc = MMChatViewController.makeModalViewController() // Or your preferred presentation method/style
self.navigationController?.present(vc, animated: true, completion: nil)
// Hide the chat, e.g., by displaying a new modal on top of it
vc.stopConnection()
// Push notifications for new message events will start coming to the device
// When you detect that a chat is visible again to a user, you can reload the chat and stop push notifications by invoking:
vc.restartConnection()
```

**SwiftUI (`MMChatSwiftUIView`), scoped to that chat instance, via `callbacks.onMakeActions`:**
```swift
@State private var chatActions: MMChatSwiftUIViewActions?

MMChatSwiftUIView(callbacks: MMChatSwiftUIViewCallbacks(onMakeActions: { chatActions = $0 }))

// Hide the chat, e.g., by displaying a new modal on top of it
chatActions?.stopConnection()
// Push notifications for new message events will start coming to the device
// When you detect that a chat is visible again to a user, restart the connection:
chatActions?.restartConnection()
```

Note: `MobileMessaging.inAppChat?.api.stopConnection()`/`restartConnection()` control the separate [Livechat Widget API](#livechat-widget-api) connection, not the displayed `MMChatSwiftUIView`, so do not use them for this purpose.

Important: note that calling `stopConnection()` with the chat being visible to a user may produce latency issues (for example, few-second delays within the chat UI which affects the quality of user experience).


# Chat badge count on app icon

Badge count logic (the count of unread messages, and its reset to zero), as a number seen in red, near your app's icon, needs to be adjusted to your app's needs, thus cannot be applied automatically by our SDK. In order to see the options and what's needed, please read the [Notification Service Extension section and examples](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS).

# Handling URLs and Deeplink Interactions

You can intercept when an URL or DeepLink is tapped inside the chat, and act accordingly. Some possible use cases:
- **Deep linking:** You can navigate users to a specific screen in your app (after a link you recognise is tapped).
- **Custom browser:** Open URLs in a WebView or Chrome Custom Tab instead of the default mobile browser.
- **Analytics:** Track which URLs users interact with.
- **Blocking:** Prevent certain URLs from being opened at all.

In order to achieve this, implement the `MMInAppChatDelegate`'s method `onChatURIInteracted(_ uri: URL) -> Bool`. You will receive the URL tapped in the `uri` variable, and you can decide the outcome of it: to return `false` to intercept and handle the DeepLink yourself, or return  `true` to allow the default browser to open it (which is the default behaviour).

```swift 
    // The following code would be inside your MMInAppChatDelegate implementation:
    func onChatURIInteracted(_ uri: URL) -> Bool {
        // Here you would handle the deeplink based on your needs.
        print("onChatURIInteracted: \(uri.absoluteString)")
        return uri.absoluteString.contains("https://") // example of a simple detection of custom deeplinks (in the form appName://action
    }
```
# Voice and video calls

A chat user can receive voice and video calls, triggered by [Infobip Inbox](https://www.infobip.com/docs/inbox) agents, if your account and mobile app are properly configured for WebRTC. In order to apply the needed setup, please follow the guide and instructions of our [WebRTCUI component](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/webrtc-calls-and-ui). Once all steps are completed, and you have your **WebRTC Configuration Id** at hand, calls can be coupled with the chat by simply invoking the SDK method `withInAppChatCalls`, as seen below:

```swift 
MobileMessaging.withApplicationCode(
            <your push application code>, 
            notificationType: .alert)?.
            withInAppChat().
            withInAppChatCalls(configurationId: <your webrtc configuration Id>).
            start()
```

# Library events

Mobile Messaging SDK supports `MMNotificationInAppChatAvailabilityUpdated` event - [Library-events](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events), which is posted after the in-app chat availability status received from backend server. The userInfo dictionary contains the following key: MMNotificationKeyInAppChatEnabled - contains boolean value. 

Additionally, and only in case you need to process the message content separately (for example, for doing text-to-speech), you can access the raw message data using the following callback:

```swift
public var onRawMessageReceived: ((Any) -> Void)?
```
Usage example (the callback must be initialized before InAppChat is loaded): 

```swift
MobileMessaging.inAppChat?.onRawMessageReceived = { rawMessage in
    // You can use raw message for further processing on your side
}

```

# Livechat Widget API

The In-app chat SDK provides `MMInAppChatWidgetAPI` interface with comprehensive set of methods to interact with the Livechat widget. This API allows developers to perform various actions such as managing the widget's state, sending messages (text, attachments, or custom data with different levels of visibility in Inbox (formerly Conversations)), drafts or contextual data. It enables seamless interaction with the Livechat Widget without the need to display the InAppChat in UI, making it ideal for applications that require only background operations. 

To get Livechat Widget API follow:

```swift
var api = MobileMessaging.inAppChat?.api
```

**SwiftUI:** For building fully custom chat UI in SwiftUI, the SDK provides `MMChatWidgetAPIObservable` — an `ObservableObject` wrapper that bridges widget API delegate callbacks into `@Published` properties:

```swift
struct CustomChatUI: View {
    @State private var chat: MMChatWidgetAPIObservable?

    var body: some View {
        Group {
            if let chat {
                CustomChatContent(chat: chat)
            } else {
                Text("Chat unavailable")
            }
        }
        .onAppear {
            if chat == nil { chat = MMChatWidgetAPIObservable() }
        }
    }
}

private struct CustomChatContent: View {
    @ObservedObject var chat: MMChatWidgetAPIObservable

    var body: some View {
        Text("State: \(chat.viewState)")
        Button("Send") {
            Task { try await chat.api.send("Hello".livechatBasicPayload) }
        }
    }
}
```

Because `MMChatWidgetAPIObservable.init?()` is failable (returns `nil` when `MobileMessaging` was not started with `.withInAppChat()`), the instance is created via `@State` + `.onAppear` and observed through `@ObservedObject` in a child view. The observable exposes `viewState`, `lastError`, and `lastRawMessage` as `@Published` properties, and provides direct access to the widget API via the `api` property for calling async methods.

### MMInAppChatWidgetAPI public functions

**Note:** Payload data models are explained in ***Sending message payloads*** section.

#### Connection Management
```swift
/// Pauses the chat by closing its socket. As a result, the connection is considered terminated,
/// and remote push notifications will be delivered to the device.
/// This is useful when the app moves to the background or becomes inactive.
func stopConnection()

/// Resumes the chat by reopening its socket. As a result, the connection is reestablished,
/// and remote push notifications will no longer be delivered to the device.
/// - This is useful when the app moves to the foreground or becomes active.
func restartConnection()

/// Reset the widget, stop connection and load blank page
func reset()

/// Manually preloads the widget. Note: widget state is checked by all other API methods, so this method is not necessary in conjunction with them. You may only need loadWidget() after using reset() above, and in case you just want to listen to incoming widget events.
func loadWidget()
```

#### Message Operations (Async/Await - Recommended)
```swift
/// Sends message payload to the chat.
/// - Parameter payload: message payload to be sent. Max texts length allowed is 4096 characters. Max attachment size is defined on web account level.
/// - Returns: Void
/// - Throws: Error if the operation fails
func send(_ payload: MMLivechatPayload) async throws

/// Create thread with a message payload
/// - Parameter payload: message payload to be sent to the newly created thread. Max texts length allowed is 4096 characters. Max attachment size is defined on web account level.
/// - Returns: MMLiveChatThread - the newly created thread
/// - Throws: Error if the operation fails
func createThread(_ payload: MMLivechatPayload) async throws -> MMLiveChatThread

/// Get all threads
/// - Returns: Array of MMLiveChatThread
/// - Throws: Error if the operation fails
func getThreads() async throws -> [MMLiveChatThread]

/// Open specific thread
/// - Parameter id: Thread ID to open
/// - Returns: MMLiveChatThread - the opened thread
/// - Throws: Error if the operation fails
func openThread(with id: String) async throws -> MMLiveChatThread

/// Get currently active thread
/// - Returns: MMLiveChatThread? - the active thread or nil
/// - Throws: Error if the operation fails
func getActiveThread() async throws -> MMLiveChatThread?
```

#### Configuration Operations (Async/Await - Recommended)
```swift
/// Sets the language of the LiveChat widget.
/// - Parameter language: The enum with supported languages.
/// - Throws: Error if the operation fails
func setLanguage(_ language: MMLanguage) async throws

// NOTE: This method is deprecated for new design.
/// Set the theme of the Livechat Widget.
/// - Parameter themeName: unique theme name defined in portal
/// - Throws: Error if the operation fails
func setWidgetTheme(_ themeName: String) async throws

/// Set contextual data of the Livechat Widget.
/// - Parameter metadata: The mandatory data, sent as string, in the format of Javascript objects and values (for guidance, it must be accepted by JSON.stringify())
/// - Parameter multiThreadStrategy:
///     - `ACTIVE`: Sends metadata to the current active conversation for the widget.
///     - `ALL`: Sends metadata to all non-closed conversations for the widget.
///     - `ALL_PLUS_NEW`: Sends metadata to all non-closed conversations for the widget and to any newly created conversations within the current session.
/// - Throws: Error if the operation fails
func sendContextualData(_ metadata: String, multiThreadStrategy: MMChatMultiThreadStrategy) async throws

/// Navigates to the thread list if the widget supports multiple threads.
/// Otherwise, this function has no effect.
/// - Throws: Error if the operation fails
func showThreadsList() async throws

/// Opens a new thread
/// - Throws: Error if the operation fails
func openNewThread() async throws
```

<details><summary>expand to see completion block versions</summary>
<p>

```swift
func setLanguage(_ language: MMLanguage, completion: @escaping (Error?) -> Void)

func send(_ payload: MMLivechatPayload, completion: @escaping ((Error)?) -> Void)

func createThread(_ payload: MMLivechatPayload, completion: @escaping (MMLiveChatThread?, (Error)?) -> Void)

func sendContextualData(_ metadata: String, multiThreadStrategy: MMChatMultiThreadStrategy, completion: @escaping (Error?) -> Void)

// NOTE: this method is deprecated for new design
func setWidgetTheme(_ themeName: String, completion: @escaping (Error?) -> Void)

func getThreads(completion: @escaping (Result<[MMLiveChatThread], Error>) -> Void)

func openThread(with id: String, completion: @escaping (Result<MMLiveChatThread, Error>) -> Void)

func getActiveThread(completion: @escaping (Result<MMLiveChatThread?, Error>) -> Void)

func showThreadsList(completion: @escaping (Error?) -> Void)

func openNewThread(completion: @escaping (Error?) -> Void)
```

</p>
</details>

### Widget API Events 

To receive widget API events, assign a delegate as shown below:

```swift
// Example
MobileMessaging.inAppChat?.api.delegate = self
```

The delegate provides the following callback methods:

```swift
/// Receive  errors happened within `MMInAppChatWidgetAPI`
func didReceiveError(exception: MMChatException)

/// Send changes in `MMNotificationKeyInAppChatViewChanged` of ChatWebView
func didChangeState(to state: MMChatWebViewState)

/// In case you need to process the message content separately
func onRawMessageReceived(_ message: Any)

```
# Sending message payloads

All contents sent with the Livechat SDK API share the same protocol, MMLivechatPayload, as  seen in the definition of the method below, which will complete with nil in case of success, or return error in case of a failure. (If an error is returned, it will include a description of the original payload that failed to be sent).
```swift
func send(_ payload: MMLivechatPayload, completion: @escaping ((Error)?) -> Void)
```

There are three kind of payloads you can send:
* Drafts, which are seen only by the agents in Inbox (formerly Conversations).
* Basic, for sending either a text or an attachment.
* Custom Data, which allows you to send a javascript object, and optionally messages only visible for the agents, or visible by both, the agent and your Livechat user.

Creating a payload is rather simple, as seen in the examples below. Keep in mind restrictions on content applies (for instance, max lenght for any text is 4096 characters, and your account setup will also define a max attachment size).

```swift
let draftPayload = "my draft text".livechatDraftPayload

let basicTextPayload = "my basic text".livechatBasicPayload

let basicAttachmentPayload = MMLivechatBasicPayload(fileName: "image.png", data: pictureData)

let customDataPayload = MMLivechatCustomPayload(
                        customData: "{  \"key\": \"value\" }",
                        agentMessage: "Text to be seen only by agents",
                        userMessage: "Text to be seen by the livechat user and agents)")
```
If you know the thread Id you want to send a payload to, you can also include its Id when initialising the payload. Otherwise, if left nil, the payload will be sent, by default, to the current active thread in the widget.

```swift
let draftPayloadToThreadId = MMLivechatDraftPayload(text: text, threadId: "123-abc-...")

let basicTextPayload = MMLivechatBasicPayload(text: text, threadId: "123-abc-...")

let basicAttachmentPaylad = MMLivechatBasicPayload(fileName: "image.png", data: pictureData, threadId: "123-abc-...")

let customDataPayload = MMLivechatCustomPayload(
                        customData: "{  \"key\": \"value\" }",
                        agentMessage: "Text to be seen only by agent",
                        userMessage: "Text to be seen by user and agent)",
                        threadId: "123-abc-...")
```
# Creating a new thread

If your widget supports multiple threads, you can create a new thread anytime, with a payload within, with the following method:

```swift
func createThread(_ payload: MMLivechatPayload, completion: @escaping ((MMLiveChatThread?, (Error)?) -> Void))
```

**Note:** 
Payload constructions and mentions (from `send` method above) still applies. Only exception is: a `Draft` payload won't be able to create a thread (only `Basic` and `Custom Data` ones can do so), and any threaId included will be ignored by the method.

# Troubleshooting

If you face any issue using the chat, specially on the first time integration, we encourage to try your application code/certificates in our ChatExample application, as this may give you a hint of potential mistakes. An example of the most common issues our integrators face:

1. The chat content appears blank, and the text input fields is disabled.

Chat should only be presented once the MMInAppChatDelegate's inAppChatIsEnabled() method returns true. If you try to present it otherwise, the connection won't be establish, and chat will be disabled. There are many reasons for inAppChatIsEnabled() not returning true: from incorrect codes/ids in your setup, to badly defined livechat widget in Infobip's web portal. Usually, the console logs (if you [enabled debug logs](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/How-to-enable-SDK-logging-for-troubleshooting-purposes) in our SDK) will give you a hint of the issue, and re-checking this guide, or comparing with our ChatExample, should be enough to successfully integrate InAppChat. But if the issue continues, don't exitate to contact our support or ask for help here in our repository's [Issues section](https://github.com/infobip/mobile-messaging-sdk-ios/issues).

2. I do receive inAppChatIsEnabled() as true, but the chat keeps appearing blank.

Please confirm, within the security and authentication (last) section of your widget setup (in Infobip's web portal), if "Mobile app customer authentication - Authenticate users on mobile using JSON Web Token" is enabled. If you enabled it by mistake, disable it. If you want to authenticate mobile users, make sure you are sending a correct JSON Web Token (otherwise, similar to the point #1, the chat will remain disabled).

If authentication works when you open chat in the app but fails when a notification opens it, verify that your app registers and retains the `MMInAppChatDelegate` at launch and that `getJWT()` can supply a fresh token for the signed-in user. See [Authenticated chat](#authenticated-chat).

3. I get in the logs an error about no push registration id.

Please re-check the [quick start guide](https://github.com/infobip/mobile-messaging-sdk-ios#quick-start-guide) and the steps mentioned above, specially [the part](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/I-don't-receive-push-notifications) about the difference between Sandbox and Production environments, and how they need different p12 files uploaded to Infobip's web portal for Apple push notification's to work.

4. When a chat push notification is tapped, the app is invoked, and remains wherever it previously was - but I want it to display the chat related to the push notification I tapped.

Select `.withInAppChat(pushPresentationMode: .uikit)` for SDK-managed UIKit presentation of inbound chat push taps, or `.swiftUI` with `.mmChatNotificationPresentation()` on the root view for the new SwiftUI design. Broadcast "open chat" actions use UIKit by default. To control presentation yourself, implement `inAppInboundLiveChatPushTapped(for:)` for inbound taps or `inAppOpenLiveChatActionTapped(for:)` for broadcast actions. See [Presenting chat when push notification is tapped](#presenting-chat-when-push-notification-is-tapped).

# Legacy UI

<details><summary>Expand for the legacy UI integration reference</summary>
<p>

The content below documents the older APIs: the deprecated `MMChatView` SwiftUI wrapper, the three-level `MMChatSettings` customisation system, and other UIKit-chrome-specific behaviors that only apply when the new SwiftUI-based design (see [Display In-app chat view](#display-in-app-chat-view)) is not active. Consider migrating to the new settings described above as the legacy UI will stop being supported soon.

### Showing the chat in SwiftUI (deprecated `MMChatView`)

The SDK provides `MMChatView`, a ready-to-use SwiftUI view that wraps the underlying `MMChatViewController`. It automatically handles UIKit-specific adjustments (navigation bar appearance, keyboard resizing) so you don't need to configure them manually. See the "Note on SwiftUI" section below for details. *Important*: consider using only one MMChatView as active/presented at a time to avoid potential delegation issues.

**Simplest usage on iOS 15:**
```swift
NavigationView {
    NavigationLink("Chat") {
        MMChatView()
    }
}
```

**With back button handling** (needed for widgets supporting multi-threading):

```swift
struct ChatScreen: View {
    @Environment(\.dismiss) private var dismiss
    @State private var chatCoordinator: MMChatView.Coordinator?

    var body: some View {
        MMChatView()
            .onMakeChatCoordinator { chatCoordinator = $0 }
            .navigationBarBackButtonHidden(true)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button {
                        if chatCoordinator?.handleBackAction() ?? true {
                            dismiss()
                        }
                    } label: {
                        Image(systemName: "chevron.backward")
                    }
                }
            }
    }
}
```

`MMChatView` supports chainable modifiers for common configurations:

| Modifier | Description |
|----------|-------------|
| `.onMakeChatCoordinator { }` | Receive the coordinator for back button handling and VC access |
| `.onChatStateChange { state in }` | Observe chat view state changes |
| `.useExternalChatInput()` | Hide the built-in compose bar and use your own input |
| `.chatComposer(composer)` | Provide a custom `MMChatComposer` implementation |
| `.jwtProvider { return jwt }` | Provide a JWT to this chat view |
| `.onUnreadMessagesCountChange { count in }` | Receive unread message count updates |
| `.onChatException { exception in return .noDisplay }` | Handle chat exceptions |
| `.onChatEnabled { enabled in }` | Observe chat availability status |

See the [ChatExampleLegacy](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExampleLegacy/MobileChatExample/SwiftUIChatView.swift) project for full examples.

### Note on SwiftUI

If you use `MMChatView` (recommended), the UIKit-specific adjustments described below are handled automatically — you can skip this section.

If you are building your own `UIViewControllerRepresentable` wrapper around `MMChatViewController`, there are a couple of UIKit-based modifications you may want to opt out of before presenting the chat:

1. **Navigation bar appearance override** — the SDK applies the widget's main colour to the navigation bar. To prevent this from affecting your SwiftUI navigation:
```swift
MMChatSettings.sharedInstance.shouldSetNavBarAppearance = false
```

2. **Keyboard frame handling** — UIKit keyboard resizing logic can conflict with SwiftUI's own keyboard avoidance:
```swift
MMChatSettings.sharedInstance.shouldHandleKeyboardAppearance = false
```

3. **External chat input** — if you want to define your chat input in SwiftUI and only show the message list from the SDK. With `MMChatView`, use the `.useExternalChatInput()` modifier instead:
```swift
// Using MMChatView (recommended)
MMChatView()
    .useExternalChatInput()

// Using your own wrapper
MMChatSettings.sharedInstance.shouldUseExternalChatInput = true
```

For a deeper control on the chatInput's and chatMessages's view frames, you can find them in `MMChatViewController`'s `messagesViewFrame` and `chatInputViewFrame`. The [ChatExampleLegacy project](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExampleLegacy/MobileChatExample/SwiftUIChatView.swift) provides a full example of external input in SwiftUI.

### Customize In-app chat view (old three-level system)

InAppChat offer **three levels** of customisation, all of them optional, each level allowing more freedom (thus being more complex as result).

The **first level** is defined as *"General Chat Settings"*, and consist of values that are shared with the chat web widget, but also can be modified in runtime through code. The way to access this general chat settings, and customising the basics of the chat appearance, is through the instance: `MMChatSettings.settings`, and consists of the following variables:
* `title` (String) - title for navigation bar when using NavigationViewController
* `sendButtonTintColor` (UIColor) - tint color for Send button when active
* `sendButtonTintDisabledColor` (UIColor) - tint color for Send button when disabled
* `attachmentButtonTintColor` (UIColor) - tint color for attachment button when active
* `attachmentButtonTintDisabledColor` (UIColor) - tint color for attachment button when disabled
* `navBarItemsTintColor` (UIColor) - tint color of navigation bar items when using NavigationViewController
* `navBarColor` (UIColor) - color of navigation bar when using NavigationViewController
* `navBarTitleColor` (UIColor) - color of title of navigation bar when using NavigationViewController

The **second level** is defined as *"Advanced Chat Settings"*. It allows you to modify anything from our UI classes, with the implication of extra effort in terms of testing and design in your end. You can access the long list of exposed variables through the instance `MMChatSettings.settings.advancedSettings`, which includes all fonts, icons, frames and colours our chat compose bar uses. In the [ChatExampleLegacy project](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/ChatExampleLegacy), included within the SDK, you can see its capabilities (search for [setCustomSettings](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExampleLegacy/MobileChatExample/OptionListVC.swift))

The **third level** is defined as *"Custom Chat Replacement"*. It allows you to completely exclude the compose bar we offer for interacting with the chat, and use your own input instead. There are two possible ways to achieve this: simply create the MMChatViewController() and handle the input yourself, or follow the list of requirements below: 
1. Create your custom view implementing our MMChatComposer protocol.
2. Use the MMComposeBarDelegate methods to interact with the chat.
3. Inject your view in our chat view controller before it is loaded (for example, with the provided initialiser `MMChatViewController.makeCustomViewController(with: yourCustomInputView)`.

In the **ChatExampleLegacy project**, included within the SDK, you can see its capabilities (search for [showReplacedChatInNavigation](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExampleLegacy/MobileChatExample/OptionListVC.swift))

All available customisation keys and parameters are in the classes [MMChatSettings and MMAdvancedChatSettings](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Classes/Chat/ChatSettings.swift).

**Note:** If you want a full control on frames (i.e., due to keyboard events) and navigation bar styles, check the "Note on SwiftUI" section above.

### Themes for messages

Define a named CSS theme in the advanced customisation settings of your [Live Chat widget](https://www.infobip.com/docs/live-chat/widget-customization) to customise the appearance of messages.

To select a theme before the chat loads, set its name in `MMChatSettings.settings.widgetTheme`:

```swift
MMChatSettings.settings.widgetTheme = "your_theme_name"
```

To change the theme after the chat has loaded, call `setWidgetTheme(_:)` on the active chat.

**UIKit (`MMChatViewController`)**

```swift
let vc = MMChatViewController.makeModalViewController()
try await vc.setWidgetTheme("your_theme_name")
```

<details><summary>Expand for the UIKit completion handler version</summary>

```swift
let vc = MMChatViewController.makeModalViewController()
vc.setWidgetTheme("your_theme_name") { error in
    if let error {
        print(error.localizedDescription)
    }
}
```

</details>

**SwiftUI (deprecated `MMChatView` coordinator)**

```swift
// After obtaining chatCoordinator via .onMakeChatCoordinator { chatCoordinator = $0 }
try await chatCoordinator?.chatVC?.setWidgetTheme("your_theme_name")
```

In the **ChatExampleLegacy project**, included within the SDK, you can see how different settings are defined, and are dynamically applied, by searching for [onChangeColorTheme](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/ChatExampleLegacy/MobileChatExample/OptionListVC.swift).

### Provide your own UI for error alerts (deprecated SwiftUI modifier)

**SwiftUI (`MMChatView` modifier):**
```swift
MMChatView()
    .onChatException { exception in
        print(exception.message ?? "Exception code \(exception.code)")
        return .noDisplay
    }
```

### Unread chat push messages counter (deprecated SwiftUI modifier)

**SwiftUI (`MMChatView` modifier):**
```swift
MMChatView()
    .onUnreadMessagesCountChange { count in
        badgeCount = count
    }
```

### Changing localization (deprecated SwiftUI coordinator sample)

**SwiftUI** (via the deprecated `MMChatView` coordinator):
```swift
@State private var chatCoordinator: MMChatView.Coordinator?

MMChatView()
    .onMakeChatCoordinator { chatCoordinator = $0 }

// Then, when you need to change language:
try await chatCoordinator?.chatVC?.setLanguage(.es)
```

### Sending Contextual Data (deprecated SwiftUI coordinator sample)

**SwiftUI** (via the deprecated `MMChatView` coordinator):
```swift
@State private var chatCoordinator: MMChatView.Coordinator?

MMChatView()
    .onMakeChatCoordinator { chatCoordinator = $0 }

// Then, when the chat is loaded and ready:
try await chatCoordinator?.chatVC?.sendContextualData("{name: 'Robert'}")
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
let vc = MMChatViewController.makeChildNavigationViewController()
vc.sendContextualData("{name: 'Robert'}") { error in ... }
```

</p>
</details>

### Presenting and hiding the Chat Input on multi-thread widgets (deprecated SwiftUI modifier)

**SwiftUI:** Use the `.onChatStateChange` modifier on the deprecated `MMChatView`:
```swift
@State private var chatState: MMChatWebViewState = .unknown

MMChatView()
    .useExternalChatInput()
    .onChatStateChange { state in
        chatState = state
    }

// Show/hide your custom input based on chatState
```

**UIKit:** Use `MMInAppChatDelegate`'s `chatDidChange(to state:)` method or the [event MMNotificationInAppChatViewChanged](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events).

### Navigation Bar and Back Button on multi-thread widgets (legacy UIKit chrome)

For multi-thread widgets, use a navigation controller with a visible bar as described in [Showing the chat in UIKit](#showing-the-chat-in-uikit). In the legacy UI, you can customise the back button and intercept its action:

```swift
// Optional definition of a custom back button (but we recommend leaving the default one to handle the navigation for you)
let vc = MMChatViewController.makeRootNavigationViewController()
vc.initialLeftNavigationItem = UIBarButtonItem(image:style:target:action)
```

The chat will then decide to consume or propagate the 'action' added to the button based on the chat needs.

### Authenticated chat (deprecated SwiftUI modifier)

**SwiftUI (`MMChatView` modifier):**
```swift
/*
1 - The customer authenticates in your system, and you recognise his/her unique identifier
2 - You call Personalize with this unique identifier
3 - Now display the chat with a JWT provider:
*/
MMChatView()
    .jwtProvider {
        return generateFreshJWT() // freshly new generated token each time it's called
    }
```

This provider applies to the `MMChatView` instance. For SDK-managed notification presentation, follow the delegate setup in [Authenticated chat](#authenticated-chat).

### Control when notifications appear (deprecated SwiftUI coordinator sample)

**SwiftUI** (via the deprecated `MMChatView` coordinator):
```swift
// Stop connection when chat is hidden
chatCoordinator?.chatVC?.stopConnection()
// Restart when chat becomes visible again
chatCoordinator?.chatVC?.restartConnection()
```

</p>
</details>

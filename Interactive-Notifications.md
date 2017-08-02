Interactive notifications are push notifications that provide an option for end user to interact with application through button tap action. This interaction can be accomplished by using our [predefined categories](#predefined-categories) or [creating your own](#custom-categories). 

Feature is provided since Mobile Messaging SDK version 2.6.9.

Each category has its own ID and actions with their IDs. `mm_` prefix is reserved for all predefined IDs and cannot be used for custom actions. Actions may bring app to foreground or leave it in the background.

## Configure project to use interactive notifications

1. If you are using Delegate Inheritance approach to integrate the library, you don't need this. If you are using Delegate Composition approach, you need to wrap system callbacks to Mobile Messaging callbacks
2. Implement actionHandler
3. Use `withInteractiveNotificationCategories` method to [register custom categories](#custom-categories)

## Send interactive notification

Interactive notifications can be tested through our [Single PUSH message](https://dev.infobip.com/docs/send-push-notifications) and [Multiple PUSH messages](https://dev.infobip.com/docs/send-bulk-push-notifications) APIs by using `category` parameter. 

## Predefined categories

Mobile Messaging SDK provides one predefined interactive category for now, but this list will be extended.

Display of Interactive Notifications with predefined categories can be tested without any additional implementation on SDK side through Push API.

> A = action

| Category ID | Action ID | A - Title | A - Foreground | A - isAuthenticationRequired | A - Destructive |
| --- | --- | --- | --- | --- | --- |
| mm_accept_decline | mm_accept | Accept | true | true | false |
|| mm_decline | Decline | false | true | true |

> ### Note
> Mobile Messaging SDK provides localization for action button titles of predefined categories. Titles are localized for the following languages: Arabic, Czech, Danish, German, English, Spanish (Latin America), Spanish, Finnish, French, Hebrew, Croatian, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Dutch, Polish, Portuguese (Portugal), Portuguese, Romanian, Russian, Slovak, Swedish, Thai, Turkish, Vietnamese, Chinese (Simplified), Chinese (Traditional), Hindi.

## Custom categories

Setting up custom categories enables you to configure interactive notification categories along with their actions. 
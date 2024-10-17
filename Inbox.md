Inbox allows you to communicate with all active mobile users without dependency on poor push performance or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization)

## Installing Inbox components

> ### Notice
> If you'd like to use Swift Package Manager, check [Integration via Swift Package Manager guide](Integration-via-Swift-Package-Manager)

In order to add Inbox module into your application using CocoaPods, add `MobileMessaging/Inbox` dependency in your `Podfile`:
```ruby
pod 'MobileMessaging/Inbox'
```

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is the case-sensitive data.

Mobile Messaging Inbox SDK provides two APIs for fetching messages:
- API that requires user to be authenticated (uses JWT token based authorization)
    ```swift
    MobileMessaging.inbox?.fetchInbox(
        token: String,
        externalUserId: String,
        options: MMInboxFilterOptions?,
        completion: (_ inbox: MMInbox?, _ error: NSError?) -> Void)
    ```
    This API is more secure and should be used in production, although it requires additional effort to be used. This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side (See [how to generate JWT](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization)). In order to enable this API, choose the "JSON Web Token (JWT)" radio button in "Inbox authorization type" section on your [App Profile configuration page](https://portal.infobip.com/apps/mam/profiles).

- API that does not require user to be authenticated (uses application code based authorization)
    ```swift
    MobileMessaging.inbox?.fetchInbox(
        externalUserId: String,
        options: MMInboxFilterOptions?,
        completion: (_ inbox: MMInbox?, _ error: NSError?) -> Void)
    ```
    This API only works for Sandbox App Profiles (make sure you have created a Sandbox App Profile on [Infobip Portal](https://portal.infobip.com/apps/mam/profiles) and should be used only for testing and demo purposes. It has no additional requirements and it's simple to use. In order to enable this API for your App Profile choose the "Application code" radio button in "Inbox authorization type" section on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

See more code examples in the following sections of this document.

### Possible errors responses

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization. 

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case of expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occured or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:
```swift
MobileMessaging.inbox?.fetchInbox(
    token: <# your JWT in Base64 #>,
    externalUserId: <# some user Id #>,
    options: <# filtering options or nil #>,
    completion: { inbox, error in
        if (error.mm_code == "UNAUTHORIZED") {
            //TODO: I'm pretty sure the JWT token payload is correct here,
            // it's just the token got expired,
            // I will call my backend to reissue the fresh token for me and try again.")
        }
    })
```

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `MobileMessaging.inbox.fetchInbox(token:externalUserId:options:completion:)` instead of `MobileMessaging.inbox.fetchInbox(externalUserId:options:completion:)`.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MMInboxFilterOptions.fromDateTime` and less than `MMInboxFilterOptions.toDateTime`. By default or in case of `nil`, filter by date/time is not applied. For example the following `fetchInbox` call would return Inbox messages sent for current day:
    ```swift
    let now = Date()
    let calendar = Calendar.current
    let startTime = calendar.startOfDay(for: now)
    let todaysMessagesFilter = MMInboxFilterOptions(fromDateTime: startTime, toDateTime: now, topic: nil, limit: nil)
    MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: todaysMessagesFilter,
        completion: { inbox, error in
            // handle error or get inbox data:
            println("Total number of messages", inbox?.countTotal)
            println("Total number of unread messages", inbox?.countUnread)
            println("Fetched messages", inbox?.messages)
        })
    ```

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `nil`, filter by topic is not applied.
    ```swift
    let promoMessagesFilter = MMInboxFilterOptions(topic: "myPromoTopic")
    MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: promoMessagesFilter,
        completion: { inbox, error in
            // handle error or get inbox data:
            println("Total number of messages", inbox?.countTotal)
            println("Total number of unread messages", inbox?.countUnread)
            println("Fetched messages", inbox?.messages)
        })
    ```

- limiting the maximum number of messages that will be returned by Infobip server. By default or in case of `nil`, server returns 20 messages as maximum. This one together with filtering by `toDateTime` is useful when you need to implement pagination that might help reducing mobile data usage and fetch messages by chunks. For example, the following listing shows how to fetch whole inbox by chunks of 10 messages, one by one, from the most recent to the oldest:
    ```swift
    fileprivate var myMessages: [MM_MTMessage] = []
    
    ...

    let oldestMessageDate = myMessages.last?.sendDateTime
    let toDateTime = oldestMessageDate == nil ? nil : Date.init(timeIntervalSince1970: oldestMessageDate!)
    let chunkMessagesFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: toDateTime, topic: nil, limit: 10)
    MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: chunkMessagesFilter,
        completion: { inbox, error in
            if let inbox = inbox {
                self.myMessages = self.myMessages + inbox.messages
            }
        })
    ```

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```swift
let messageIds = <# list of message Ids that you consider as seen by the end user #>
MobileMessaging.inbox?.setSeen(
    externalUserId: <# some user Id #>,
    messageIds: messageIds,
    completion: { error in
        // retry the call if error occurs
})
```

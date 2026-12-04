Inbox allows you to communicate with all active mobile users without dependency on poor push performance or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [following article](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization)

## Installing Inbox components

Using Swift Package Manager, add the `MobileMessagingInbox` module to your app's target (see [Integration via Swift Package Manager guide](Integration-via-Swift-Package-Manager)) and import it:
```swift
import MobileMessaging
import MobileMessagingInbox
```

> ### Notice
> CocoaPods integration is **DEPRECATED** and not supported from SDK version [16.0.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/16.0.0) onwards. The CocoaPods instructions below apply to earlier SDK versions only.

In order to add Inbox module into your application using CocoaPods, add `MobileMessaging/Inbox` dependency in your `Podfile`:
```ruby
pod 'MobileMessaging/Inbox'
```

Cursor pagination (`cursor` / `nextCursor`) and Inbox message deletion require iOS SDK **15.10.0 or later**. Check published versions in the [SDK release notes](https://github.com/infobip/mobile-messaging-sdk-ios/releases).

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is the case-sensitive data.

This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side ([See how to generate JWT](Inbox-authorization)). In order to enable this API, generate JSON Web Token (JWT) for inbox at App Profile configuration page by navigating to "JWT private keys for mobile app inbox" and press "Generate key".

**Async/Await API (Recommended):**
```swift
    MobileMessaging.inbox?.fetchInbox(
        token: String,
        externalUserId: String,
        options: MMInboxFilterOptions?
    ) async throws -> MMInbox?
```

**Completion Block API:**
```swift
    MobileMessaging.inbox?.fetchInbox(
        token: String,
        externalUserId: String,
        options: MMInboxFilterOptions?,
        completion: (_ inbox: MMInbox?, _ error: NSError?) -> Void)
```

For Sandbox App Profiles we also provide API that does not require user to be authenticated (uses application code based authorization):

**Async/Await API (Recommended):**
```swift
    MobileMessaging.inbox?.fetchInbox(
        externalUserId: String,
        options: MMInboxFilterOptions?
    ) async throws -> MMInbox?
```

**Completion Block API:**
```swift
    MobileMessaging.inbox?.fetchInbox(
        externalUserId: String,
        options: MMInboxFilterOptions?,
        completion: (_ inbox: MMInbox?, _ error: NSError?) -> Void)
```

This API has no additional requirements authorization and simple to use, but can be used only for testing and demo purposes. In order to enable this API for your App Profile choose the "Application code" radio button in "Inbox authorization type" section on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

The returned `MMInbox` contains the messages, message counters and `nextCursor` - an opaque cursor for fetching the next page of messages (see [Pagination with cursor](#pagination-with-cursor)).

The completion-handler fetch and mark-as-read APIs on `MMInboxService` are also available to Objective-C callers. Delete is an async API; Objective-C callers get it with a `completionHandler:` (for example `deleteMessagesWithToken:externalUserId:messageIds:completionHandler:`), which is not called on the main queue. Swift code outside an async context can call it from a `Task`. Check that `MobileMessaging.inbox` is non-nil before calling these APIs.

See more code examples in the following sections of this document.

### Registration readiness

Fetching and deleting require a nonblank server-issued `pushRegistrationId`, for both JWT and App-code authorization. Starting the SDK alone does not mean registration has completed. An existing nonblank registration ID can be used immediately; otherwise wait for `MMNotificationRegistrationUpdated` before calling these APIs, or retry after that event if a call reports that registration is unavailable. This checks registration availability, not notification permission or whether the registration is enabled.

### Possible errors responses

Blank external user IDs and blank JWTs passed to the token-based fetch API are rejected locally without sending a request. The completion runs on the main queue (the async variant throws), with `MMInternalErrorDomain`, code `17`, and `mm_code` `"20013"` (the same code as the Android SDK). The reason is in `mm_message` and `localizedDescription`. A blank token never falls back to Application Code authorization; use the tokenless overload for sandbox App-code authorization.

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization. 

#### Registration not ready (local)

If registration is unavailable, fetch and delete fail locally without sending an inbox request: the async APIs throw, and the fetch completion runs on the main queue. The error has `MMInternalErrorDomain` (`"com.mobile-messaging"`), code `1` (`MMInternalErrorType.NoRegistration`), and no `mm_code`. Input validation happens before this readiness check. The SDK does not queue the inbox operation; retry it after `MMNotificationRegistrationUpdated`.

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case of expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occurred or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:
```swift
do {
    let inbox = try await MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: <# filtering options or nil #>
    )
    // handle inbox data
} catch let error as NSError {
    if (error.mm_code == "UNAUTHORIZED") {
        //TODO: I'm pretty sure the JWT token payload is correct here,
        // it's just the token got expired,
        // I will call my backend to reissue the fresh token for me and try again.
    }
}
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
MobileMessaging.inbox?.fetchInbox(
    token: <# your JWT in Base64 #>,
    externalUserId: <# some user Id #>,
    options: <# filtering options or nil #>,
    completion: { inbox, error in
        if (error?.mm_code == "UNAUTHORIZED") {
            //TODO: I'm pretty sure the JWT token payload is correct here,
            // it's just the token got expired,
            // I will call my backend to reissue the fresh token for me and try again.
        }
    })
```

</p>
</details>

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `MobileMessaging.inbox.fetchInbox(token:externalUserId:options:completion:)` instead of `MobileMessaging.inbox.fetchInbox(externalUserId:options:completion:)`.

This code describes the fetch endpoint. The delete endpoint reports the same App-code/JWT-profile mismatch as HTTP `401` with `mm_code == "UNAUTHORIZED"`. Fetch and delete accept the same credentials but use different backend endpoints and error contracts; the SDK preserves the code returned by each endpoint.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MMInboxFilterOptions.fromDateTime` and less than `MMInboxFilterOptions.toDateTime`. By default or in case of `nil`, filter by date/time is not applied. For example the following `fetchInbox` call would return Inbox messages sent for current day:
    ```swift
    let now = Date()
    let calendar = Calendar.current
    let startTime = calendar.startOfDay(for: now)
    let todaysMessagesFilter = MMInboxFilterOptions(fromDateTime: startTime, toDateTime: now, topic: nil, limit: nil)
    do {
        let inbox = try await MobileMessaging.inbox?.fetchInbox(
            token: <# your JWT in Base64 #>,
            externalUserId: <# some user Id #>,
            options: todaysMessagesFilter
        )
        // handle inbox data:
        print("Total number of messages", inbox?.countTotal)
        print("Total number of unread messages", inbox?.countUnread)
        print("Fetched messages", inbox?.messages)
    } catch {
        // handle error
    }
    ```

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `nil`, filter by topic is not applied. You can filter by either a single topic or multiple topics:

    **Single topic filtering:**
    ```swift
    let promoMessagesFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: nil, topic: "myPromoTopic", limit: nil)
    do {
        let inbox = try await MobileMessaging.inbox?.fetchInbox(
            token: <# your JWT in Base64 #>,
            externalUserId: <# some user Id #>,
            options: promoMessagesFilter
        )
        // handle inbox data:
        print("Total number of messages", inbox?.countTotal)
        print("Total number of unread messages", inbox?.countUnread)
        print("Fetched messages", inbox?.messages)
    } catch {
        // handle error
    }
    ```

    **Multiple topics filtering:**
    ```swift
    let multiTopicsFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: nil, topics: ["promoTopic", "newsTopic", "alertTopic"], limit: nil)
    do {
        let inbox = try await MobileMessaging.inbox?.fetchInbox(
            token: <# your JWT in Base64 #>,
            externalUserId: <# some user Id #>,
            options: multiTopicsFilter
        )
        // handle inbox data:
        print("Total number of messages", inbox?.countTotal)
        print("Total number of unread messages", inbox?.countUnread)
        print("Total filtered messages", inbox?.countTotalFiltered)
        print("Unread filtered messages", inbox?.countUnreadFiltered)
        print("Fetched messages", inbox?.messages)
    } catch {
        // handle error
    }
    ```

    > **Important:** With no topic filter or singular `topic`, the backend defaults to 20 messages when `limit` is `nil`. Any nonempty `topics` array, including a single item, uses legacy client-side filtering: the SDK fetches up to 1,000 messages, filters that batch locally, and applies a positive `limit` to the matching messages, not per topic. A `nil`, zero or negative limit does not truncate those local matches. This mode does not paginate beyond that batch, and its filtered counters describe matches in that batch. A missing, `nil` or empty `topics` array uses the unfiltered backend request and honors its page limit and cursor.

- limiting the maximum number of messages that will be returned. By default, when using single topic filtering or no topic filtering, the default limit of 20 messages will be applied. Together with cursor pagination this lets you fetch the inbox in chunks, reducing mobile data usage (see [Pagination with cursor](#pagination-with-cursor)).

### Pagination with cursor

Available starting with iOS SDK **15.10.0**.

Each fetched `MMInbox` contains `nextCursor`. To fetch the next (older) page, pass it as `cursor` in `MMInboxFilterOptions` together with the **same** `topic`, `fromDateTime` and `toDateTime` used for the previous page. `limit` may change between pages. When `nextCursor` is `nil`, there is no further page to fetch.

First page:
```swift
fileprivate var myMessages: [MM_MTMessage] = []
fileprivate var nextCursor: String?

...

let firstPageFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: nil, topic: "myPromoTopic", limit: 10)
do {
    let inbox = try await MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: firstPageFilter
    )
    if let inbox = inbox {
        self.myMessages = inbox.messages
        self.nextCursor = inbox.nextCursor
    }
} catch {
    // handle error
}
```

Next page:
```swift
guard let cursor = self.nextCursor else {
    return // no more messages
}
// keep topic and date filters exactly the same as for the first page
let nextPageFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: nil, topic: "myPromoTopic", limit: 10, cursor: cursor)
do {
    let inbox = try await MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: nextPageFilter
    )
    if let inbox = inbox {
        self.myMessages = self.myMessages + inbox.messages
        self.nextCursor = inbox.nextCursor
    }
} catch {
    // handle error, e.g. "INVALID_CURSOR" - start over from the first page
}
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
guard let cursor = self.nextCursor else {
    return // no more messages; without a cursor the first page would be fetched again
}
let nextPageFilter = MMInboxFilterOptions(fromDateTime: nil, toDateTime: nil, topic: "myPromoTopic", limit: 10, cursor: cursor)
MobileMessaging.inbox?.fetchInbox(
    token: <# your JWT in Base64 #>,
    externalUserId: <# some user Id #>,
    options: nextPageFilter,
    completion: { inbox, error in
        if let inbox = inbox {
            self.myMessages = self.myMessages + inbox.messages
            self.nextCursor = inbox.nextCursor
        }
})
```

</p>
</details>

Things to keep in mind:
- Treat the cursor as an opaque string. Do not parse it or build it yourself. Missing, null, empty and whitespace-only cursors request the first page. Nonblank cursor values are preserved unchanged.
- A cursor belongs to the filters it was returned with. Reusing it with a different `topic`, `fromDateTime` or `toDateTime` fails with `"INVALID_CURSOR"` error. Reset pagination (start again without a cursor) whenever the user or filters change, or when `"INVALID_CURSOR"` is received.
- The cursor marks a position in the current inbox; it is not a frozen snapshot. Between pages messages may expire, and the message counters may change.
- `countTotal`, `countUnread`, `countTotalFiltered` and `countUnreadFiltered` do not depend on the cursor or `limit`: they describe the whole inbox / the whole filtered result, not the current page.
- `nextCursor` is `nil` on the last page, and also when pagination is not available: with any nonempty `topics` array (filtering is done on the device), with backend `limit: 0` (unfiltered or singular `topic`), or with older backend versions without cursor support (in that case fetching behaves as before - only the first page is returned).
- Cursor pagination is not supported with any nonempty `topics` array, including a single topic. Passing a nonblank cursor with such an array fails without sending a request. A blank cursor is treated as absent, preserving legacy client-side filtering. Use singular `topic` for server-side filtering and pagination. If both `topic` and `topics` are supplied, `topic` takes precedence and `topics` is ignored.

### Understanding filtered count fields

When you apply filters (date range, topic, or multiple topics), the `MMInbox` response includes additional count fields that represent the filtered results:

- `countTotal` - Total number of messages in the entire inbox (before applying filters)
- `countUnread` - Number of unread messages in the entire inbox (before applying filters)  
- `countTotalFiltered` - Total number of messages after applying filters (only present when filters are used)
- `countUnreadFiltered` - Number of unread messages after applying filters (only present when filters are used)

These filtered count fields (`countTotalFiltered` and `countUnreadFiltered`) are `nil` when no filters are applied and contain the actual filtered counts when any filtering options are used.

```swift
let todaysMessagesFilter = MMInboxFilterOptions(fromDateTime: startTime, toDateTime: now, topic: nil, limit: nil)
do {
    let inbox = try await MobileMessaging.inbox?.fetchInbox(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        options: todaysMessagesFilter
    )
    if let inbox = inbox {
        print("Total inbox messages: \(inbox.countTotal)")
        print("Total unread messages: \(inbox.countUnread)")

        if let filteredTotal = inbox.countTotalFiltered {
            print("Messages matching today's filter: \(filteredTotal)")
        }

        if let filteredUnread = inbox.countUnreadFiltered {
            print("Unread messages from today: \(filteredUnread)")
        }
    }
} catch {
    // handle error
}
```

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```swift
let messageIds = <# list of message Ids that you consider as seen by the end user #>
do {
    try await MobileMessaging.inbox?.setSeen(
        externalUserId: <# some user Id #>,
        messageIds: messageIds
    )
} catch {
    // retry the call if error occurs
    print("Error: \(error)")
}
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
let messageIds = <# list of message Ids that you consider as seen by the end user #>
MobileMessaging.inbox?.setSeen(
    externalUserId: <# some user Id #>,
    messageIds: messageIds,
    completion: { error in
        // retry the call if error occurs
})
```

</p>
</details>

## Deleting Inbox messages

Available starting with iOS SDK **15.10.0**.

You can delete one or more Inbox messages of a user. Deletion uses the same authorization as fetching: pass the same JWT you use for `fetchInbox` (the token must be valid for the same user, so obtain a new one when it expires).

**Async/Await API (Recommended):**
```swift
// MobileMessaging.inbox is nil when the SDK is not started. With optional chaining (`try await MobileMessaging.inbox?.deleteMessages(...)`)
// the call would then be skipped without an error, so check it explicitly before treating the messages as deleted.
guard let inbox = MobileMessaging.inbox else {
    return // SDK not started, nothing was deleted
}
let messageIds = <# Ids of the messages the user selected for deletion #>
do {
    try await inbox.deleteMessages(
        token: <# your JWT in Base64 #>,
        externalUserId: <# some user Id #>,
        messageIds: messageIds
    )
    // remove the messages from your UI
} catch {
    // see possible errors below
    print("Error: \(error)")
}
```

To delete a single message, pass an array with one identifier: `messageIds: [message.messageId]`.

<details><summary>expand to see how to call it from completion-handler code</summary>
<p>

Delete has no completion-handler variant. From code that is not async, call it from a `Task`:

```swift
Task { @MainActor in
    guard let inbox = MobileMessaging.inbox else {
        return // SDK not started, nothing was deleted
    }
    let messageIds = <# Ids of the messages the user selected for deletion #>
    do {
        try await inbox.deleteMessages(token: <# your JWT in Base64 #>, externalUserId: <# some user Id #>, messageIds: messageIds)
        // the deletion was accepted
    } catch {
        // see possible errors below
    }
}
```

In Objective-C, use the generated `completionHandler:` method. Dispatch to the main queue before updating UI:

```objc
[MobileMessaging.inbox deleteMessagesWithToken:token externalUserId:externalUserId messageIds:messageIds completionHandler:^(NSError * _Nullable error) {
    dispatch_async(dispatch_get_main_queue(), ^{
        // error == nil means the deletion was accepted
    });
}];
```

</p>
</details>

For Sandbox App Profiles with "Application code" Inbox authorization, the same method is available without the `token` parameter: `deleteMessages(externalUserId:messageIds:)`.

### Delete behavior

- **Success** (no error): the deletion was accepted. Message Ids that do not exist, were already deleted or do not belong to the user are also reported as success, so deleting is idempotent and it is safe to repeat the same call.
- **Local validation error**: a blank supplied JWT, a blank External User Id, an empty `messageIds` list or a blank message Id is rejected without sending a request. A blank token never falls back to App-code authorization. The call throws. Such errors have `MMInternalErrorDomain` (`"com.mobile-messaging"`), code `17`, and `mm_code` `"20013"` (the same code as the Android SDK); the reason is in `mm_message` and `localizedDescription`.
- **Registration not ready**: without a nonblank push registration ID, deletion fails locally with error code `1` in `MMInternalErrorDomain`, with no `mm_code`. No inbox request is sent; retry after `MMNotificationRegistrationUpdated`.
- **Server errors** usually carry the error code in `error.mm_code`. Typical values (authentication, authorization and rate limiting may be enforced by the API gateway, so treat these as examples rather than an exhaustive list):
    - `"UNAUTHORIZED"` - missing, invalid or expired credentials (JWT), JWT without application, or Application code used for an App Profile that requires JWT. For the last case, delete returns HTTP `401` / `"UNAUTHORIZED"`, while fetch reports `"ACCESS_TOKEN_MISSING"`; sharing credentials does not imply identical endpoint error codes.
    - `"FORBIDDEN"` - JWT does not belong to the given External User Id, or the credentials do not belong to this application.
    - `"NOT_FOUND"` - application was not found.
    - `"BAD_REQUEST"` - server-side request validation failed. Empty lists and blank IDs detected by the SDK are rejected locally with `"20013"`, before any HTTP request. If a request passes local validation but is rejected by the server, the SDK propagates that server error.
    - `"TOO_MANY_REQUESTS"` - rate limit exceeded; retry later with backoff.
    - server errors (5xx) - retry the same call with backoff. A server error can occur even when the messages have already been deleted; repeating the call is safe.
- Not every error has `mm_code`: errors whose response body has no error code (for example an empty body from a gateway) have `"com.mobile-messaging.http"` domain with the HTTP status code as `code`, and the server's error text in `localizedDescription` when the body has one, and network errors have `NSURLErrorDomain`. Check `mm_code` first, then `domain` and `code`. For any error caused by an HTTP response, `error.mm_httpStatusCode` holds the HTTP status (for example `401`, `403` or `429`); it is `nil` for local errors and network errors.

> ### Notice
> Deletion becomes visible everywhere with a delay (eventual consistency), and there is no guaranteed upper bound for it. A `fetchInbox` call made shortly after a successful deletion may still return the deleted messages and the previous counters. Remove successfully deleted messages from your UI and keep filtering their IDs out of subsequently fetched pages. Keep server totals separate from the number of locally visible messages, and replace server totals with each accepted fetch response rather than permanently decrementing them locally. You can refresh counters with `limit: 0` for an unfiltered or singular-topic request, but even a successful fetch can return stale counters. Do not subtract deleted IDs that are absent from that response's page: they may already be excluded from its counters. An ID missing from one page does not prove that deletion has propagated everywhere. See `InboxModel` in the [InboxExample](https://github.com/infobip/mobile-messaging-sdk-ios/tree/master/InboxExample) for deletion suppression across fetched pages.

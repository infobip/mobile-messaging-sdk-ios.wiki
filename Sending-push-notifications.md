Sending push notifications to your device is fairly simple. The easiest way to target a device with push notification is to use the `pushRegistrationId` of this particular device. You can obtain it from the SDK when device registers for notifications:
```swift
let pushRegistrationId = MobileMessaging.installation?.pushRegistrationId
```

Once you know your `pushRegistrationId`, you can easily send a notification to your device using `applicationCode` of your application from the [Infobip Portal](https://portal.infobip.com/push/applications) with just one API call:
```
POST /push/2/message/single HTTP/1.1
Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
Content-Type: application/json
Accept: application/json
{
    "from": "`applicationCode`",
    "to": {
        "pushRegistrationId": "`pushRegistrationId`"
    },
    "text": "My first push notification"
}
```

You can find more information about different targeting options and notification options at [Infobip Development Portal](https://dev.infobip.com/push-messaging/send-single-push-notification).

Next steps: [Sending push notifications with failover](Sending-push-notifications-with-failover)
One of the most popular use-cases for push notifications is to send them together with SMS or any other type of failover. First thing to be able to do that is to configure a `msisdn` number through the SDK in order to associate a particular device with this `msisdn` number.

`TODO: NEED TO HAVE "gsms" OR "phoneNumbers" IN API`
```swift
let currentUser = MobileMessaging.currentUser
currentUser?.msisdns = ["79210000000"]
currentUser?.save { error in
    // you can handle an error if there was one while performing server request
}
```

After that you will be able to send push notification to your device using `OMNI Channel Messaging API` using a specific [scenarioKey](https://dev.infobip.com/omni-channel/push-example#1-create-omni-scenario). If such push notification won't be delivered to your device, then it will automatically failover to SMS and the message will be sent as an SMS:

```
POST /omni/1/advanced HTTP/1.1
Authorization: Basic QWxhZGRpbjpvcGVuIHNlc2FtZQ==
Content-Type: application/json
{ 
  "scenarioKey":"AD9E01A5DC7BEE2C2B828D208182A611",  
  "destinations":[ 
    { 
      "to":{
        "phoneNumber": "41793026727"
      }
    }
  ],
  "push": {
    "text": "This push message"
  },
  "sms": {
    "text": "This is SMS failover message"
  }
}
```

You can find more information about OMNI scenarios, `validity period` and other settings at [Infobip Development Portal](https://dev.infobip.com/omni-channel/push-example).
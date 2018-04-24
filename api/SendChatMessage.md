# Send Chat Message
This method allows you to send a downstream chat message which will be received by mobile devices with your chat application installed. You can send a message to one or multiple devices targeting them by Push Registration IDs.

# Definition
@POST https://api.infobip.com/push/1/applications/{applicationCode}/chat/message

# Path Parameters
| Name | Description|
| ------ | ------ |
|**applicationCode**<br>*required*|PUSH Application Code you are using to send messages. Application Code is the application identifier which links your mobile application to the application profile created in Infobip Platform. It is required to insert the Application Code in Mobile Messaging SDK configuration once you implement it in your mobile application.|

# Body Parameters
| Name | Description |
| ------ | ------ |
|**to**<br>*required*|**Object**<br>[Recipient destination address](#recipient-destination-address-examples). Note that only Push Registration ID accepted for chat API as destination.|
|**text**<br>*required*|**String**<br>Text of the message that will be sent.|
|**author**<br>*optional*|**Object**<br>Message author details. Described in table [Author](#author).|
|**notificationOptions**<br>*optional*|**Object**<br>JSON object that contains notification options. Described in table [Notification Options](#notification-options).|
|**customPayload**<br>*optional*|**Object**<br>Extra information delivered with a notification. Formatted as custom JSON object.|

# Author
| Name | Description|
| ------ | ------ |
|**id**<br>*optional*|**String**<br>Unique identifier of the author.|
|**firstName**<br>*optional*|**String**<br>Author's first name.|
|**lastName**<br>*optional*|**String**<br>Author's last name.|
|**middleName**<br>*optional*|**String**<br>Author's middle name.|
|**email**<br>*optional*|**String**<br>Author's email.|
|**gsm**<br>*optional*|**String**<br>MSISDN in international format (Example: 41793026727)|
|**data**<br>*optional*|**Object**<br>Author's custom data. Formatted as custom JSON object.|

# Notification Options
| Name | Description|
| ------ | ------ |
|**contentUrl**<br>*optional*|**String**<br>URL of the image displayed in the notification. Rich push notifications are available on devices with iOS 10 and Android 4.1.+. [Supported on iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications) since MM SDK version 2.5.8. [Supported on Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Rich-notifications) since MM SDK version 1.6.4.|
|**category**<br>*optional*|**String**<br>Category id for actionable notification. [Supported on Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Interactive-notifications) since MM SDK version 1.6.16. [Supported on iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Interactive-Notifications) since MM SDK version 2.6.9. Predefined category ids: `mm_accept_decline` - Accept & Decline button actions.|

# Request example:

``` json
POST /push/1/applications/{applicationCode}/chat/message HTTP/1.1
Host: oneapi.infobip.com
Authorization: App applicationCode
Content-Type: application/json
{
   "to" : {
       "pushRegistrationId" : "3D7F797B-8841-4A95-9AAB-D529E94D6964"
   }, 
   "text": "Good morning!",
   "author" : {
       "firstName" : "Boris"
   }
}
```

# Response example:

``` json
{
	"bulks": [{
		"to": {
			"pushRegistrationId": "3D7F797B-8841-4A95-9AAB-D529E94D6964"
		},
		"status": {
			"groupId": 1,
			"groupName": "PENDING",
			"id": 26,
			"name": "PENDING_ACCEPTED",
			"description": "Message accepted, pending for delivery"
		},
		"messageCount": 1,
		"bulkId": "e1sd58p7ptuxg8hg1qb4"
	}]
}
```

# Recipient destination address examples

>Note: For chat API only Push Registration ID is supported as destination for the message.

Use this method to target recipient's device associated with the single Push Registration ID:
``` json
{
	"to": {
		"pushRegistrationId": "3D7F797B-8841-4A95-9AAB-D529E94D6964"
	},
	...
}
```

Use list of Push Registration IDs to target all assosiated devices:
``` json
{
	"to": {
		"pushRegistrationId": ["3D7F797B-8841-4A95-9AAB-D529E94D6964", "69827EDB-A806-4AF6-A7F6-98298EAA4F14"]
	},
	...
}
```

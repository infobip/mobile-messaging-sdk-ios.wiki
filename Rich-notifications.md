Mobile messaging platform enables you to attach media content (static or animated GIF images) to push notification from provided URL as of iOS 10 and MM SDK 2.5.8. 

## Configure extension

Rich notifications were introduced with Notification Service Extension and **must to be configured** as described [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Using-Notification-Service-Extension-for-Rich-Notifications-and-to-improve-delivery-reporting).

## Send rich notification

In order to receive media content through Push within Notification Center, you need to create a new campaign on Customer portal or [send a message](https://dev.infobip.com/docs/send-push-notifications) through Push API with `contentUrl` parameter.

<center><img src="Images/RichNotifCUP.png?raw=true" alt="Rich notification - CUP"/></center>

## Receive it on device

Provided content will be displayed in the notification center.

<center><img src="Images/RichNotifIos10.gif?raw=true" alt="Rich notification - iOS10"/></center>
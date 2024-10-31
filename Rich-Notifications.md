- [Requirements](#requirements)
- [Configure extension](#configure-extension)
- [Send rich notification](#send-rich-notification)
- [Receive it on device](#receive-it-on-device)

Mobile messaging platform enables you to attach images to push notification from provided URL as of iOS 10 and MM SDK 2.5.8. 

## Requirements

* iOS MM SDK 2.5.8+ (with [notification extension](#configure-extension))
* iOS version 10+
* supported: image, animated gif, audio, video 
    * file formats (max size) - [by Apple](https://developer.apple.com/documentation/usernotifications/unnotificationattachment#overview):
        - image (5 MB) JPEG, GIF, PNG 
        - audio (10 MB) AIFF, WAV, MP3, M4A 
        - video (50 MB) MPEG, MPEG2, MP4, AVI
* no defined aspect ratio by Apple
* max resolution size isn't defined by Apple, but we recommend not to go over 1280x1280/300Kb
* for image downloading iOS requires HTTPS connection. URLs need to support TLS 1.2

## Configure extension

Rich notifications were introduced with Notification Service Extension and **must be configured** as described [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS).

## Send rich notification

In order to receive media content through Push within Notification Center, you need to create a [new Push campaign](https://portal.infobip.com/communications/broadcast/create) on Portal or [send a message](https://www.infobip.com/docs/api/channels/mobile-app-messagings) through Push API with `contentUrl` parameter.

<table class="rich_notif">
<tr>
<td><img src="Images/RichNotifCUP.png?raw=true" alt="Rich notification - CUP - step 1"/></td>
<td><img src="Images/RichNotifCUP2.png?raw=true" alt="Rich notification - CUP - step 2"/></td>
<td><img src="Images/RichNotifCUP3.png?raw=true" alt="Rich notification - CUP - step 3"/></td>
</tr>
</table>

## Receive it on device

Provided content will be displayed in the notification center.

<center><img src="Images/RichNotifIos10.gif?raw=true" alt="Rich notification - iOS10"/></center>

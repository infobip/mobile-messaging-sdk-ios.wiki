For playing custom sounds, make sure you have [sound file in your application project](#add-sound-file-to-the-application-project) to be able to target it by [sending a message](#send-message). 

[Check the cases](#why-dont-i-hear-my-custom-sound) when your custom sound won't be played.

## Add sound file to the application project
Place custom sound files in your app bundle (e.g. drag & drop file in XCode) or in the `Library/Sounds` folder of your app's container directory (if the folder does not exist, create it).

[Apple's official docs](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/SupportingNotificationsinYourApp.html#//apple_ref/doc/uid/TP40008194-CH4-SW10) on how to **prepare a sound file**.

Also, you should register for playing the sound by providing `.sound` option in `UserNotificationType` via [App delegate composition](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Integration-via-app-delegate-composition) or [App delegate inheritance](https://github.com/infobip/mobile-messaging-sdk-ios#app-delegate-inheritance).

## Send message
In order for custom notification sound to be played by the OS, you need to [send message by API](https://dev.infobip.com/docs/send-push-notifications#section-notification-options) with the name of the sound (with extension) by using `soundName` parameter in `notificationOptions`.

## Why don't I hear my custom sound?
IOS notifications are delivered along with playing the default alert sound. Default sound is played if:
- custom sound name isn't set in send message API request 
- sound file targeted by API is not found by the provided name (e.g. valid name: `my_sound.wav`, e.g. invalid name: `my_sound`)
- sound file is not valid - cannot be longer than 30 seconds or is of wrong extension (supported file formats: **.wav** **.aiff** **.caf**)

> NOTE: Prerequisite for playing any sound is that sound is enabled for device and for your application.
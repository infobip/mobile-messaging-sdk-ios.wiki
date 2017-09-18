IOS notifications are delivered along with playing the default alert sound. Default sound is played if:
- custom sound name isn't set in send message API request 
- sound file targeted by API is not found by the provided name (e.g. valid name: `my_sound.wav`)
- sound file is not valid - cannot be longer than 30 seconds or is of wrong extension (supported file formats: **.wav** **.aiff** **.caf**)

[Apple's official docs](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/SupportingNotificationsinYourApp.html#//apple_ref/doc/uid/TP40008194-CH4-SW10) on how to **prepare a sound file**. Prepared sound file needs to be added to your application project and targeted by send message API. 

> NOTE: Prerequisite for playing any sound is that sound is enabled for device and for your application.

## Add sound file to the application project
Place custom sound files in your app bundle (e.g. drag & drop file in XCode) or in the `Library/Sounds` folder of your app's container directory (if the folder does not exist, create it).

## Send message
In order for custom notification sound to be played by the OS, you need to [send message by API](https://dev.infobip.com/docs/send-push-notifications#section-notification-options) with the name of the sound (with extension) by using `soundName` parameter in `notificationOptions`.
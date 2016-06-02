This guide is designed to get you up and running with Mobile Messaging example application

1. [Download](https://github.com/infobip/mobile-messaging-sdk-ios/archive/master.zip) the Mobile Messaging project.
2. Open a terminal window, and `$ cd` into `infobip-mobile-messaging-ios/Example` directory.
3. Integrate MobileMessaging SDK with the Example Application by running `$ pod install`.
4. Open the `MobileMessagingExample.xcworkspace` that was created. This should be the file you use to build and run the Example Application.
5. Replace an existing Bundle Identifier `com.infobip.mobilemessaging.example` with your unique Bundle Identifier.

	<center><img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/ChangingBundleId.png?raw=true" alt="Change the Bundle Identifier"/></center>

6. Prepare a new App ID for the Bundle Identifier, provisioning profiles and APNs certificate ([APNs Certificate Guide](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/Guides/CERTIFICATES.md)).
7. Prepare your Infobip account (https://portal.infobip.com/push/) to get your Application Code:
	1. [Create new application](https://dev.infobip.com/v1/docs/push-introduction-create-app) on Infobip Push portal.
	2. Navigate to your Application where you will get the Application Code.
	3. Mark the "Available on iOS" checkbox.
	4. Mark the "Sandbox" checkbox if you are using sandbox environment for the application.
	5. Click on "UPLOAD" under "APNS Certificates" and locate the .p12 certificate you exported from your Keychain earlier.

	<center><img src="Images/CUPCertificate.png?raw=true" alt="CUP Settings"/></center>
8. Build and run the application on your iOS device. Make sure you've chosen the right scheme and device:

	<center><img src="Images/XcodeSchemeAndDevice.png?raw=true" alt="Select a build scheme and device"/></center>

Now you should be able to launch Push campaigns and receive push messages on your device running the Example application.
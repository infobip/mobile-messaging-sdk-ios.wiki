> ### Notice
> Geofencing feature is **DEPRECATED** and not supported from SDK version [12.19.0](https://github.com/infobip/mobile-messaging-sdk-ios/releases/tag/12.19.0) onwards.

- [Configuring project for using geofencing services](#configuring-project-for-using-geofencing-services)
- [Installation](#installation)
- [Usage](#usage)
  * [Enabling the Geofencing service](#enabling-the-geofencing-service)
  * [Custom initialization and startup flow](#custom-initialization-and-startup-flow)
  * [Handle region entered event](#handle-region-entered-event)
- [Privacy Manifest](#privacy-manifest)

Geofencing service allows you to establish a virtual fence around a predefined geographic area. When one of your app users enters or exits the area, you can set your app to push a message to the user. [Infobip IP Messaging Platform](https://portal.infobip.com/omni/create-campaign) supports geolocation based campaigns. This guide explains how you can easily setup your iOS application to support geolocation-based campaigns.

## Configuring project for using geofencing services

Include `NSLocationWhenInUseUsageDescription` and `NSLocationAlwaysUsageDescription` keys in your app’s Info.plist. These keys let you describe the reason your app accesses the user’s location information. The system includes the value of these keys in the alert panel displayed to the user when requesting permission to use location services.

> **Important**:
>
> For iOS 11 compatibility you are additionally required to include the `NSLocationAlwaysAndWhenInUseUsageDescription` key in your app's Info.plist file. If this key is not present, authorization requests fail immediately ([Documentation](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/request_always_authorization)).

## Installation
> ### Notice
> If you'd like to use Swift Package Manager, check [Integration via Swift Package Manager guide](Integration-via-Swift-Package-Manager)

In order to install Geofencing service, declare an additional dependency in you podfile:
```ruby
pod 'MobileMessaging/Geofencing'
```
and perform `pod update` command from the Terminal.

## Usage

MobileMessaging SDK has geofencing service disabled by default.

### Enabling the Geofencing service

In order to enable the Geofencing service, use the `withGeofencingService()` factory method in addition to your MobileMessaging initialization chain:

```swift
// Swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
    MobileMessaging
        .withApplicationCode(<#your application code#>, notificationType: <#for example MMUserNotificationType(options: [.alert, .sound])#>)?
        ...
        .withGeofencingService()?
        ...
        .start()
    ...
}   
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [[[MobileMessaging withApplicationCode: <#your application code#> notificationType: <#your preferred MMUserNotificationType#>]
        withGeofencingService]
        start:nil];
    ...
}
```

</p>
</details>

In this case, Geofencing service starts up after the MobileMessaging is started and the service will automatically prompt user for permissions for the app to use iOS Location Services. The “Always” authorization level is requested by default for the sake of better monitoring accuracy.

### Custom initialization and startup flow

In case you want to change the default authorization level or to implement your own initialization and launching flow the Geofencing service has a convenient API:
```swift
// Swift
MobileMessaging.geofencingService.authorize(.WhenInUse) { capabilityStatus in
    switch capabilityStatus {
    case .Authorized:
        // user has authorized the service, you are free to start using it
        MobileMessaging.geofencingService.start()
    case .Denied:
        // user denied the access for Location Service, you can try to talk him out of it :)
    case .NotAvailable:
        // the service is not available on the device, there is nothing you can do
    case .NotDetermined:
        break // a fairly unlikely scenario
    }
}
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
[[MobileMessaging geofencingService] authorize: MMLocationServiceUsageWhenInUse completion:^(enum MMCapabilityStatus capabilityStatus) {
    switch (capabilityStatus) {
        case MMCapabilityStatusAuthorized:
            // user has authorized the service, you are free to start using it
            [[MobileMessaging geofencingService] start: nil];
            break;
        case MMCapabilityStatusDenied:
            // user denied the access for Location Service, you can try to talk him out of it :) #>
            break;
        case MMCapabilityStatusNotAvailable:
            // the service is not available on the device, there is nothing you can do #>
            break;
        case MMCapabilityStatusNotDetermined:
            // a fairly unlikely scenario
            break;
    }
}];
```

</p>
</details>

Once user grants permissions for your application to use location services, the Geofencing service starts automatically.

In order to stop the service:
```swift
// Swift
MobileMessaging.geofencingService.stop()
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
[[MobileMessaging geofencingService] stop];
```

</p>
</details>

### Handle region entered event

In order to be notified about the region entered event you can subscribe to `MMNotificationGeographicalRegionDidEnter`:
```swift
//Swift
NotificationCenter.default.addObserver(self,
                                     selector: #selector(self.geographicalRegionEntered(_:)),
                                     name: NSNotification.Name(rawValue: MMNotificationGeographicalRegionDidEnter),
                                     object: nil)
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
// Objective-C
[[NSNotificationCenter defaultCenter] addObserver: self
                                         selector: @selector(geographicalRegionEntered:)
                                             name: MMNotificationGeographicalRegionDidEnter
                                           object: nil];

```

</p>
</details>

The `NSNotification` object will contain the information about the region:
```swift
// Swift
@objc func geographicalRegionEntered(_ notification: NSNotification) {
    guard let region = notification.userInfo?[MMNotificationKeyGeographicalRegion] as? MMRegion else
    {
        return
    }
    print("Region entered: \(region)")
    <# handle the event the way you like #>
}
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
// Objective-C
-(void)geographicalRegionEntered:(NSNotification *)notification {
    MMRegion * region = notification.userInfo[MMNotificationKeyGeographicalRegion];
    NSLog(@"Region entered: %@", region);
    <# handle the event the way you like #>
}
```

</p>
</details>

If the region was entered successfully and the corresponding region message was shown to the user, a `MMNotificationMessageReceived` event is emitted. [Learn more how to handle this event.](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Library-events#mmnotificationmessagereceived)

## Privacy Manifest

Apple requires from you to describe the reason for sharing your user's location. Before offering Geofencing in your app, remember to include the Location category (precise or coarse), as well as the purpose for the sharing, within your PrivacyInfo file, as described in the [official documentation](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).

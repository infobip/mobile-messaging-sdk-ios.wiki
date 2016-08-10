Geofencing allows you to establish a virtual fence around a predefined geographic area. When one of your app users enters or exits the area, you can set your app to push a message to the user. [Infobip IP Messaging Platform](https://portal.infobip.com/push/) supports geolocation based campaigns. This guide explains how you can easily setup your iOS application to support geolocation-based campaigns.

## Configuring project for using geofencing services

1. Include the `UIRequiredDeviceCapabilities` key in the app’s `Info.plist` file. The value for the `UIRequiredDeviceCapabilities` is an array of strings indicating the features that your app requires. Two strings are required for using geofencing services:
    - `location-services`
    - `gps`

2. Enable the **Background Modes** capability in your Xcode project (located in the **Capabilities** tab of your project) and enable the **Location updates** mode.

## API initialization and usage

MobileMessaging SDK has geofencing services enabled by default. The SDK will automatically prompt the user for permissions for the app to use iOS Location Services. In order to disable the geofencing services, use the following code:
- In case you are starting MobileMessaging manually:
    ```swift
    MobileMessaging.withApplicationCode("your_application_code", notificationType: .Alert).withGeofencingServiceDisabled(true).start()
    ```
- In case you are inheriting your `AppDelegate` from `MobileMessagingAppDelegate`, you override `geofencingServiceDisabled` variable in your `AppDelegate`:
    ```swift
    override var geofencingServiceDisabled: Bool {
	    return true
    }
    ```

Main class used in geofencing API is MMLocationManager. MMLocationManager is responsible for receiving regions data, installing regions for monitoring and reporting entering and exiting monitored regions. All events are reported via delegate. Delegate should implement MMLocationManagerProtocol.

#### Starting region monitoring
The use of location services requires user authorization. Prior to using location services, your app must request authorization from the user to use those services. Request that authorization in view controllers viewDidAppear: function so you can display an alert if user has denied location services previously. A typical sequence for using location services is as follows:

1. Call the authorizationStatus class method to get the current authorization status for your app.
If the authorization status is CLAuthorizationStatus.Restricted or CLAuthorizationStatus.Denied, your app is not permitted to use location services and you should abort your attempt to use them.
2. If the authorization status was CLAuthorizationStatus.NotDetermined, call the requestAlwaysAuthorization method to request authorization from the user.
3. Call method MMLocationManager.sharedInstance.startMonitoringCampaignsRegions() to start monitoring campaigns.

```swift
//Swift
override func viewDidAppear(animated: Bool) {
    // Request permissions
    if CLLocationManager.authorizationStatus() == CLAuthorizationStatus.NotDetermined {
        // Create MMLocationManager and ask user for authorization.
        MMLocationManager.sharedInstance.locationManager.requestAlwaysAuthorization()
    } else if CLLocationManager.authorizationStatus() == CLAuthorizationStatus.Denied {
        // Authorization has been denied previously.
        let alert = UIAlertController(title: "Location services",
                                      message: "Location services were previously denied by the user. Please enable location services for this app in settings.",
                                      preferredStyle: UIAlertControllerStyle.Alert)
        let defaultAction = UIAlertAction(title: "Dismiss",
                                          style: UIAlertActionStyle.Default,
                                          handler: {(action: UIAlertAction) -> Void in })
        alert.addAction(defaultAction)
        self.presentViewController(alert, animated: true, completion: nil)
    } else {
        MMLocationManager.sharedInstance.locationManager.startUpdatingLocation()
    }
 
    MMLocationManager.sharedInstance.startMonitoringCampaignsRegions()
}
```

#### Stoping region monitoring
To stop region monitoring call function:

```swift
MMLocationManager.sharedInstance.locationManager.stopMonitoringCampaignsRegions()
```

## MMLocationManagerProtocol

MMLocationManagerProtocol is used for handling MMLocationManager events. Object implementing this protocol can be assigned as MMLocationManager delegate. Functions from protocol are called when new regions are added for monitoring and when person enters or exits monitored region.
```swift
public protocol MMLocationManagerProtocol: class {
    // Functions called when new regions from campaings are added for region monitoring.
    func canAddCampaign(campaign: MMCampaign) -> Bool
    func willAddCampaing(campaign: MMCampaign)
    func didAddCampaing(campaign: MMCampaign)
 
    // Functions called when person enters or exits monitored region.
    func didEnterRegion(region: MMRegion)
    func didExitRegion(region: MMRegion)
}
```

## Geofencing Local Notifications

Region events are posting two local notifications. These notifications are posted on region enter and exit. Names of local notifications are MMNotificationGeographicalRegionDidEnter and MMNotificationGeographicalRegionDidExit. 
Region events from system will be reported even if app is terminated. In that case application will be started in background. Because MMLocationManager is singleton object created at startup, containing CLLocationManager, these events can be handled as soon as app is running.
To handle these events register these notifications in app delegates application(_:didFinishLaunchingWithOptions:) function.

```swift
func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

    // Other code...

    // Register for Local Notifications
    NSNotificationCenter.defaultCenter().addObserver(self,
                                                     selector: #selector(geographicalRegionEntered),
                                                     name: MMNotificationGeographicalRegionDidEnter,
                                                     object: nil)
    NSNotificationCenter.defaultCenter().addObserver(self,
                                                     selector: #selector(geographicalRegionExited),
                                                     name: MMNotificationGeographicalRegionDidExit,
                                                     object: nil)
    return true
}
```
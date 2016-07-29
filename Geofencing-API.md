## Introduction

**MobileMessaging Geofencing iOS API** is used to receive, parse and install geofencing regions. Regions are received via remote notifications as custom payload. All received regions are circles defined by longitude, latitude and radius. Received regions are used to track when person enters or exits received regions. Upon enter or exit monitored region, delegate functions are being called.

## Configuring project for using core location

#### Setting keys to info.plist file
It is needed to set "NSLocationAlwaysUsageDescription" key in info.plist. Key contains string which is displayed to user when user calls function requestAlwaysAuthorization() on CLLocationManager object.
Also it is needed to add two strings to "Required device capabilities". Those strings are: "gps" and "location-services".

#### Adding map capabilities
Also if you want to use maps inside application, you must turn on Maps in Capabilities tab of your target.

## API initialization and usage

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

Region events are posting two local notifications. These notifications are posted on region enter and exit. Names of local notifications are MMNotificationGeographicalRegionDidEnter and MMNotificationGeographicalRegionDidExit. Because MMLocationManager is shared object, it is created as soon as application is started.
Region events from system will be reported even if app is terminated. In that case application will be started in background. To handle these events register these notifications in app delegates application(_:didFinishLaunchingWithOptions:) function.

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
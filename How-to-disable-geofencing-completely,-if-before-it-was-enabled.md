1. Go to the **Capabilities** Tab in Xcode Project Settings, find the **Background modes** and uncheck **Location updates** checkbox. After this Background modes should look like in picture (location updates unchecked): 

    <center><img src="Images/BackgroundModes.png?raw=true" alt="Background modes"/></center>

2. Find **Required Device Capabilities** array in your app's Info.plist file.

    <center><img src="Images/requiredDeviceCapabilities.png?raw=true" alt="Required device capabilities"/></center>

    Remove two strings from Required Device Capabilities
    - `location-services`
    - `gps`

3. Remove the  **NSLocationAlwaysUsageDescription** key from your app's Info.plist file

4. Disable geofencing service as described here [Disabling geofencing service startup](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Geofencing-service#disabling-the-default-geofencing-service-startup)

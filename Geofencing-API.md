## Introduction

**MobileMessaging Geofencing iOS API** is used to receive, parse and install geofencing regions. Regions are received via remote notifications as custom payload. All received regions are circles defined by longitude, latitude and radius. Received regions are used to track when person enters or exits received regions. Upon enter or exit monitored region, delegate functions are being called.

## Configuring project for using core location
### Setting keys to info.plist file

It is needed to set "NSLocationAlwaysUsageDescription" key in info.plist. Key contains string which is displayed to user when user calls function requestAlwaysAuthorization() on CLLocationManager object.
Also it is needed to add two strings to "Required device capabilities". Those strings are: "gps" and "location-services".
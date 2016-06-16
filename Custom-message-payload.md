By using Custom Payload you can send custom data together with regular push messages from [New Campaign page](https://portal.infobip.com/push/campaigns/new). The custom payload can be made of key-value pairs:

<center><img src="Images/CustomPayloadKeyValue.png?raw=true" alt="CUP Settings"/></center>

or plain JSON:

<center><img src="Images/CustomPayloadJSON.png?raw=true" alt="CUP Settings"/></center>

The following example code shows how you can retrieve the custom payload from within your application by overriding `application(:didReceiveRemoteNotification:fetchCompletionHandler:)` application delegate callback:

```objective-c
//Objective-C
-(void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [MobileMessaging didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
	
    NSLog(@"Dish is %@", userInfo[@"dish"]);
    NSLog(@"URL is %@", userInfo[@"url"]);
}
```

```swift
//Swift
func application(application: UIApplication, didReceiveRemoteNotification userInfo: [NSObject : AnyObject], fetchCompletionHandler completionHandler: (UIBackgroundFetchResult) -> Void) {
    MobileMessaging.didReceiveRemoteNotification(userInfo, fetchCompletionHandler: completionHandler)
	
    print("Dish is \(userInfo["dish"] as? String)")
    print("URL is \(userInfo["url"] as? String)")
}
```

If you prefer to use observer pattern, use the following code:
```objective-c
//Objective-C
// 1. Subscribe for MMNotificationsMessageReceived notification:
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(handleNewMessageReceivedNotification:) name:MMNotificationMessageReceived object:nil];

// 2. Handle the notification:
-(void)handleNewMessageReceivedNotification:(NSNotification *)notification {
	id payload = notification.userInfo[@"MMNotificationKeyMessagePayload"];
	if ([payload isKindOfClass:[NSDictionary class]]) {
		NSLog(@"Dish is %@", payload[@"dish"]);
		NSLog(@"URL is %@", payload[@"url"]);
	}
}
```

```swift
//Swift
// 1. Subscribe for MMNotificationsMessageReceived notification:
NSNotificationCenter.defaultCenter().addObserver(self,
                                                 selector: #selector(self.handleNewMessageReceivedNotification(_:)),
                                                 name: MMNotificationMessageReceived, object: nil)
...
// 2. Handle the notification:
func handleNewMessageReceivedNotification(notification: NSNotification) {
    if let userInfo = notification.userInfo,
       let payload = userInfo[MMNotificationKeyMessagePayload] as? [NSObject : AnyObject]
    {
        print("Dish is \(payload["dish"] as? String)")
        print("URL is \(payload["url"] as? String)")
    }
}
```
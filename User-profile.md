Infobip platform creates an empty user profile as soon as device registers on the platform. You can enrich this user profile using the SDK APIs. Example below explains how to set `firstName`, `lastName`, `email` and `phoneNumber` using user personalization:

```swift
let userIdentity = MMUserIdentity(phones: ["79210000000"], emails: ["john.doe@infobip.com"])
let userAttributes = MMUserAttributes(firstName: "John", middleName: nil, lastName: "Doe")
MobileMessaging.personalize(forceDepersonalize: true, withUserIdentity: userIdentity, userAttributes: userAttributes, completion: { error in
    if let error = error {
        < handle error if not nil >
    }
})
```

<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
MMUserIdentity *userIdentity = [[MMUserIdentity alloc] initWithPhones:@[@"79210000000"] emails:@[@"john.doe@infobip.com"] externalUserId:nil];
MMUserAttributes *userAttributes = [[MMUserAttributes alloc] initWithFirstName:@"John" middleName:nil lastName:@"Doe" tags:nil genderNonnull:MMGenderNonnullUndefined birthday:nil customAttributes:nil];
[MobileMessaging personalizeWithForceDepersonalize:true userIdentity:userIdentity userAttributes:userAttributes completion:^(NSError * _Nullable error) {
	if (error != nil) {
		/* handle error if not nil */
	}
}];
```

</p>
</details>

> ### Notice
> Personalizing relates to user login functionality, while saving user data relates to user's app registration process as it requires non-assigned user identity. Read more [here](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Users-and-installations#personalization-phone-numbers-emails-and-external-user-id).

Afterwards, you should be able to find this user profile at [Infobip Portal](https://portal.infobip.com/people/people) using for example the `phones` provided via the SDK:

<center><img src="Images/SearchPerson.png" alt="Searching for user profile"></center>

Then you can click on that user in order to see the user profile. You should see your `firstName` and `lastName` there as well as `phoneNumber` and `email` under "Contact Information" tab.

<center><img src="Images/UserProfile.png" alt="User profile"></center>

You can find more details about further profiling and at [Users and installations](Users-and-installations).


## Privacy Manifest

Apple requires from you to describe the reason for sharing your user's identity data. Before doing personalisation of your user with actual identity values (such as phone number, email address, name, etc.), remember to include the privacy category affected, as well as the purpose for the sharing, within your PrivacyInfo file, as described in the [official documentation](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_data_use_in_privacy_manifests).
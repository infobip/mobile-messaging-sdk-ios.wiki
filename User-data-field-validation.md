# User Data Field Validation

## Overview

Starting from version 14.1.2, the Mobile Messaging SDK validates user data fields against the Customer Profiles API (formerly People API) limits before sending data to the server. If any field exceeds its limit, the SDK rejects the request locally, without a network round-trip, and returns an error.

## Field Limits

The following limits are enforced based on the [Customer Profiles API (formerly People API) specification](https://www.infobip.com/docs/api/customer-engagement/people/person-profile/update-a-person):

| Field | Limit | Description |
|-------|-------|-------------|
| `firstName` | 255 characters | Person's first name |
| `lastName` | 255 characters | Person's last name |
| `middleName` | 50 characters | Person's middle name |
| `externalUserId` | 256 characters | Unique ID for a person from your external system |
| `emails` | 100 emails | Maximum number of email addresses per person |
| `emails` (per address) | 255 characters | Maximum length of a single email address |
| `phones` | 100 phone numbers | Maximum number of phone numbers per person |
| `customAttributes` (per value) | 4096 characters | Maximum length per custom attribute value |

## Validation Behavior

- Validation runs before any HTTP request is made. If any field is invalid, the whole operation is rejected and **no partial updates are made**.
- All violations are reported together in a single error.
- For `personalize`, user identity is validated before user attributes. If the identity is invalid, only the identity violations are reported and user attributes are not checked.
- The error has the `MMInternalErrorDomain` domain (`"com.mobile-messaging"` in Objective-C) and code `17`.
- `error.localizedDescription` is a short summary: `User data validation failed. Please check field limits.`
- `error.mm_message` contains the full list of violated fields.
- The same full message is logged at error level.
- Validation cannot be disabled, because the server would reject the same data anyway.

## Example: Handling Validation Errors

```swift
if let user = MobileMessaging.getUser() {
    user.firstName = String(repeating: "a", count: 260) // exceeds the 255 limit
    user.middleName = String(repeating: "b", count: 55)  // exceeds the 50 limit

    do {
        try await MobileMessaging.saveUser(user)
    } catch let error as NSError where error.domain == MMInternalErrorDomain && error.code == 17 {
        print(error.mm_message ?? error.localizedDescription)
        // User data validation failed:
        //   - firstName exceeds maximum length of 255 characters (actual: 260)
        //   - middleName exceeds maximum length of 50 characters (actual: 55)
        //
        // Please check the field limits at: https://www.infobip.com/docs/api/customer-engagement/people/update-a-person
    } catch {
        // handle other errors
    }
}
```

<details><summary>expand to see completion block version</summary>
<p>

```swift
if let user = MobileMessaging.getUser() {
    user.firstName = String(repeating: "a", count: 260)

    MobileMessaging.saveUser(user, completion: { error in
        if let error = error as NSError?, error.domain == MMInternalErrorDomain, error.code == 17 {
            print(error.mm_message ?? error.localizedDescription)
        }
    })
}
```

</p>
</details>
<details><summary>expand to see Objective-C code</summary>
<p>

```objective-c
MMUser *user = [MobileMessaging getUser];
user.firstName = [@"" stringByPaddingToLength:260 withString:@"a" startingAtIndex:0];

[MobileMessaging saveUser:user completion:^(NSError * _Nullable error) {
    if (error != nil && [error.domain isEqualToString:@"com.mobile-messaging"] && error.code == 17) {
        NSLog(@"%@", error.mm_message ?: error.localizedDescription);
    }
}];
```

</p>
</details>

The same applies to personalization. `MMUserIdentity` is checked for `externalUserId`, `emails` and `phones`, and `MMUserAttributes` for `firstName`, `lastName`, `middleName` and `customAttributes`:

```swift
let userIdentity = MMUserIdentity(externalUserId: String(repeating: "c", count: 300))! // exceeds the 256 limit
do {
    try await MobileMessaging.personalize(withUserIdentity: userIdentity, userAttributes: nil)
} catch let error as NSError {
    print(error.mm_message ?? error.localizedDescription)
    // User data validation failed:
    //   - externalUserId exceeds maximum length of 256 characters (actual: 300)
    // ...
}
```

## Affected Methods

Field validation is applied to:

- `MobileMessaging.saveUser(_:)` and `MobileMessaging.saveUser(_:completion:)`
- All `MobileMessaging.personalize(...)` variants, including the ones with `forceDepersonalize`, `keepAsLead` and `setDeviceAsPrimary`

## Custom Attribute Validation

Custom attributes have a per-value limit of 4096 characters. The validation checks the string representation of the value. For a list of objects, the length of its JSON representation is checked, because that is what is sent to the server:

```swift
user.customAttributes = [
    "description" : "Short description" as NSString,                // valid
    "age"         : 25 as NSNumber,                                 // valid
    "isPremium"   : true as NSNumber,                               // valid
    "longText"    : String(repeating: "a", count: 5000) as NSString // invalid - exceeds 4096 characters
]
```

## Best Practices

1. **Always handle the error** returned by `saveUser` and `personalize`, so you can react to validation errors.
2. **Validate data in your UI** - consider limiting input lengths so that users can't enter data that exceeds the limits.
3. **Test edge cases** - test with data at the boundary limits (e.g., exactly 255 characters) to make sure your app handles limits correctly.

## Troubleshooting

**Q: `localizedDescription` doesn't tell me which field is invalid.**
**A:** Read `error.mm_message`, which contains the full list of violated fields. The same message is also printed to the SDK logs.

**Q: Are partial updates allowed if some fields are valid?**
**A:** No, validation follows an all-or-nothing approach. If any field is invalid, the entire operation is rejected with no partial updates.

## Additional Resources

- [Customer Profiles API (formerly People API) Documentation](https://www.infobip.com/docs/api/customer-engagement/people/person-profile/update-a-person)
- [Users and installations](Users-and-installations)

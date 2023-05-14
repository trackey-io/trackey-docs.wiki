Identifying a user is a required step for using trackey. Thanks to the identification we are able to associate the user with all its previous responses and with the data received through the integrations.

The identify call looks like this
```javascript
trackey_sdk.identifyUser({
  userId: '12345',
  email: 'john_doe@gmail.com',
  property1: 'value1',
  property2: 'value2',
});
```

The unique identity can be provided through the userId or the email fields. At least one of them must be provided, and ideally both. It is preferable to pass the userId, which won't change throughout the whole user lifecycle, unlike the email, that can change.

You can also pass user properties that will be stored for later usage(in the segments or as liquid tags). The properties are listed in the object as the property 
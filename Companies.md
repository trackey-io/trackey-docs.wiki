Linking a user to a company is as simple as adding a reference to the identifyUser call
```javascript
trackey_sdk.identifyUser({
  userId: '1234',
  email: 'johndoe@gmail.com',
  flowsCreated: 12,
  company: "<company-id>"
});
```
## Register a new company
If you want to register a company data, for example after the administrator just the created the company account you can do it as follows
```javascript
trackey_sdk.registerCompany({
  id: '1234',
  numberOfEmployees: 120
});
```
The id of the company is a required field. The rest of the properties will be stored as custom company properties.

## Include company data in the user identification
The company data can also be included in the use identification call
```javascript
trackey_sdk.identifyUser({
  userId: '1234',
  email: 'johndoe@gmail.com',
  flowsCreated: 12,
  company: {
    id: "<company-id>",
    numberOfEmployes: 120
  }
});
```


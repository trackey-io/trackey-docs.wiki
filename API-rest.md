The Trackey API rest allow you to add data about your users. That data is merged with the one received from other sources, like the [SDK](https://github.com/trackey-io/trackey-docs/wiki/Javascript-SDK-installation) or he [segment integration](https://github.com/trackey-io/trackey-docs/wiki/Segment-integration).

## Data types
All the requests and responses follow the JSON schema.

## Authentication
The authentication can be done adding a header field api_key with the value found [here](https://app.trackey.io/settings).

## User identification
If you want to add user information that cannot be added in the [sdk identifyFunction](https://github.com/trackey-io/trackey-docs/wiki/Identify-Users), weather because it is sensible information or because it is not available in the frontend, you can do it here.

**Api endpoint**: https://app.trackey.io/public-api/appusers **method**: POST
### Sample payload
```json
{
    "id": "USER-ID-ABC-123",
    "email": "john.doe@gmail.com",
    "properties": {
        "firstProp": "value1",
        "secondProp": "value2"
    }
}
```
The same rules about ids and emails explained in the [identify user sdk function](https://github.com/trackey-io/trackey-docs/wiki/Identify-Users) apply.

## Group users and companies
Creating a new company is similar to creating a user
**Api endpoint**: https://app.trackey.io/public-api/appusers **method**: POST
### Sample payload
```json
{
    "id": "company-id",
    "properties": {
        "firstCompanyProp": "value1",
        "secondCompanyProp": "value2"
    }
}
```
### Attaching company to user 
When creating a user you can directly include the company as a field to include associated
```json
{
    "id": "USER-ID-ABC-123",
    "email": "john.doe@gmail.com",
    "properties": {
        "firstProp": "value1",
        "secondProp": "value2"
    },
    "company": "company-id"
}
```
Or, if you want to save two steps, attach the company data directly to the user payload
```json
{
    "id": "USER-ID-ABC-123",
    "email": "john.doe@gmail.com",
    "properties": {
        "firstProp": "value1",
        "secondProp": "value2"
    },
    "company": {
        "id": "company-id",
        "properties": {
            "firstCompanyProp": "value1",
            "secondCompanyProp": "value2"
        }
    }
}
```
## Track events
Tracking new user events through the API is almost identical as doing it through the [SDK](https://github.com/trackey-io/trackey-docs/wiki/Events).
### Sample payload
```json
{
    "userId": "USER-89142",
    "name": "did_something"
}
```

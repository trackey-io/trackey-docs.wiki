Both the [users](../Identify-Users) and [companies](../Companies) have properties that can be passed through the [sdk](../Javascript-SDK-installation) functions, the API rest or the segment integration. The properties have always the same form
```javascript
{
  ...
  property: <value>,
  ...
}
```

Right now Trackey support the following types of values:
1. string
```javascript
{
  ...
  property: 'something',
  ...
}
```
2. number
```javascript
{
  ...
  property: 12,
  ...
}
```
3. boolean
```javascript
{
  ...
  property: true,
  ...
}
```
4. Date
A string representing a date.
```javascript
{
  ...
  property: '2012-04-23T18:25:43.511Z',
  ...
}
```

Trackey do not support object nor array value types at the moment. If you have a use case that requires it, [contact us](https://www.trackey.io/contact)
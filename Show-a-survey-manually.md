Normally when the survey is automatically selected by Trackey according to the user attributes(segment it belongs, country, language, page location, etc.). If you want to initialize an specific survey manually you also can.

```javascript
trackey_sdk.fromSurvey('surveyId');
```
Trackey reacts dinamically to the events received through the Api Rest/Segment integration, however there is a delay added to that, so if you want an instant survey display after a concrete user action, you have to use the fromSurvey function. This can be user, for example, if you want to display a survey when the user scrolls passed a specific point.


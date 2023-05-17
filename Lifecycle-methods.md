Lifecycle methods allow you to call custom code throughout the user interaction with a survey.

## On show
The callback get's called as soon as the surveys is displayed to the user
```jsx
sdk.onShow(function(surveyId) {
  console.log('Survey ' + surveyId+ ' was shown');
});
```

## On close
This callback is called exclusively when the user closes the survey manually
```jsx
sdk.onClose(function(surveyId) {
 console.log('Survey ' + surveyId+ ' was closed');
});
```

## On complete
This callback is called when the user answers all the questions of the survey.
```jsx
sdk.onComplete(function(surveyId, responseData) {
  console.log('Survey ' + surveyId+ ' was submitted');
  console.log(responseData);
});
```
The responseData includes an array with all the question responses

Once you have signed up and created your first survey it is time to integrate Trackey into you web app.

Reach to the [integration page](https://app.trackey.io/settings/script) page. There, you will find a code snippet for the most known web frameworks. Let's discuss each one in detail.

## Javascript
The most straightforward way of integrating Trackey is using vanilla javascript integration. Just paste it at the end of your body tag.
```html
<script src="https://staging.trackey.io/build/bundle.js"></script>
<link rel="stylesheet" href="https://staging.trackey.io/build/bundle.css"/>
<script>
    const trackey_popup_div = document.createElement('div');
    trackey_popup_div.id = 'trackey_library';
    document.body.appendChild(trackey_popup_div);

    window.trackey_sdk.init(
      '<api-key>',
      '<account-id>',
    );
    window.trackey_sdk.identifyUser({
      userId: '12345',
      email: 'john_doe@gmail.com',
      property1: 'value1',
    });
</script>
```
All you need to do after pasting is to change userId and email with the user ones. You can also include more user properties, like property1. To know more about the identifyUser call [see](https://github.com/trackey-io/trackey-docs/wiki/Identify-Users)

## React
If you are using an SSR framework you don't have access to an html file to paste the script of the previous section, in that case you need to head to you root file(_app.js in Next e.g.) and include
```javascript
useEffect(() => {
  const s = document.createElement('script');
  s.type = 'text/javascript';
  s.src = 'http://localhost:3002/build/bundle.js';
  s.addEventListener('load', () => {
      const trackey_popup_div = document.createElement('div');
      trackey_popup_div.id = 'clickout_library';
      document.body.appendChild(trackey_popup_div);

      window.sdk.init(
          'ba5ca384d8984e74a7f1d6829fc029f9',
          'a3e209df-eddc-402e-a69f-e27414af2a6c',
      );
      window.sdk.identifyUser({
          userId: '12345',
          email: 'john_doe@gmail.com',
          property1: 'value1',
      });
  });
  document.body.appendChild(s);
}, []);
```
As in the previosu case, all you need to do after pasting is to change userId and email with the user ones. You can also include more user properties, like property1. To know more about the identifyUser call [see](https://github.com/trackey-io/trackey-docs/wiki/Identify-Users)

## Other frameworks
The rest of the frameworks works in a similar way. If you have a SPA framework and have access to an html use the Javascript snippet. And if you have a framework with SSR use the react snnipet (adpating the userEffect to the particular case).
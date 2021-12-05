## Health

Check the API health.

[Document link](https://developer.mantiumai.com/reference/api_health_health_get)

```js

const mantiumAi = require('@mantium/mantiumapi');

mantiumAi.Health().check().then((response) => {
  console.log("*************** Health response ***************");
  console.log(response);
});
```

### Example of a successful completion response
```js
OK. API Version vX-XXXXXXXX running since YYYY-MM-DDTHH:MM:SS+00:00.
```
[Go to Table of Contents](https://github.com/mantiumai/mantiumclient-js/wiki#table-of-contents)
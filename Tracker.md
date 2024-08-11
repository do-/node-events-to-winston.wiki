# Methods
## `getDefaultEvents ()`
Returns the default events setup used as a base by the constructor. In the base implementation, only the `'error'` event is configured:
```js
{
  error: {
    level: 'error', 
    message: error => error.stack, 
    details: error => error
  },
}
```
## `getDefaultOptions ()`
Returns the default bag of options used as a base by the constructor:
```js
{
  sep: '/',
  maxPathLength: 100,
  events: {},
}
```
The `events` property is then filled with the `getDefaultEvents ()` result.
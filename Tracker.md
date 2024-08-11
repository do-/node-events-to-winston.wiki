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
## `getPath ()`
Returns the path (aka bread crumbs) for based on `[Tracker.LOGGING_ID]` properties of `this.emitter` and his parents recursively up by `[Tracker.LOGGING_PARENT]` references. To prevent memory overrun, the threshold of `this.maxPathLength` (100 by default) is used.
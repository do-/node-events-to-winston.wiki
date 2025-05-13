# Properties
|Name|Type|Description
|-|-|-
|`emitter` | [EventEmitter](https://nodejs.org/docs/latest/api/events.html) | The object to observe
|`events` | Object | Listening [configuration](https://github.com/do-/node-events-to-winston/wiki#info-objects-properties-tracker-settings)
|`id` | String | The alleged `emitter`'s unique id (arbitrary set or calculated via `getId ()`)
|`isVirgin` | Boolean | `true` upon creation, `false` after first `getInfo ()` call
|`logger` | [winston.logger](https://github.com/winstonjs/winston?tab=readme-ov-file#creating-your-own-logger) | The logger to write into
|`start` | Number | [Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now) at the moment of the instance creation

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
## `getId ()`
Returns the `id` value to be set in info objects. If the `id` option is not set explicitly, but `this.getPath ()` returns an array, returns its content joined with `this.sep` (`'/'` by default).

## `getInfo (event, payload)`
Constructs the [info object](https://github.com/winstonjs/winston?tab=readme-ov-file#streams-objectmode-and-info-objects) for the incoming `event` with the given `payload`.

See the corresponding [section](https://github.com/do-/node-events-to-winston/wiki#info-objects-properties-tracker-settings) for details.

## `getPath ()`
Returns the path (aka bread crumbs) based on `[Tracker.LOGGING_ID]` properties of `this.emitter` and his parents recursively up by `[Tracker.LOGGING_PARENT]` references. 

To prevent memory overrun, the threshold of `this.maxPathLength` (100 by default) is used. 

For [nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) `this.emitter.[Tracker.LOGGING_ID]`, returns `null`.

## `listen ()`
For each of `this.events`, creates the appropriate `.listener` (wrapping `this.log`) and registers it to `this.emitter`.

## `log (event, payload)`
Invokes `getInfo (event, payload)` and feeds its result to `this.logger`.

## `unlisten ()`
For each of `this.events`, unregisters the `.listener` from `this.emitter`.

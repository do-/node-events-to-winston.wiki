[`formatPhase`](https://github.com/do-/node-events-to-winston/blob/main/lib/format/Phase.js) is a [`winston`'s `logform`](https://github.com/winstonjs/logform) compatible info object formatter. It sets two additional `info` properties:
* `info.phase` — the symbolic name of the lifecycle [phase](#phases);
* `info.sigil` — its short (1 char) label
and optionally prepends `info.sigil` to `info.message`.

# Phases

| Name | Sigil | Condition | Description |
| - | - |- |- |
| `error` | `!` | [see below](#iserror-info) | This is an error message
| `single` | `*` | `isFirst && isLast` | The only message this `Tracker` ever publishes
| `first`  | `>` | `isFirst && !isLast` | 1st (but not last) `Tracker`'s message 
| `last`  | `<` | `!isFirst && isLast` | last (but not 1st) `Tracker`'s message 
| `other`  | `-` | `!isFirst && !isLast` | Some info during the lifecycle

# Usage
```js
const winston = require ('winston')
const {Tracker, formatElapsed} = require ('events-to-winston')

const logger = winston.createLogger (transports: [
  new transports.Console ({
    format: winston.format.combine (
      formatPhase ({
//      message: true,         // `false` to lease info.message as is and use info.phase, info.sigil later
//      delimiter: ' '         // used when message: true
//      sigils: {error: '?'},  // if you want override some
//      errorLevels: ['carp'], // aside from known 'error', 'warn', 'emerg', 'alert' and 'crit'
      }),
      winston.format.json ()
    )
  }),
])
```
# Methods 

## `getDefaultOptions ()`
Returns the object with default options values (see comments in the example above).

## `getPhase (info)`
Returns the [phase](#phases) symbolic name for the given info object.

## `isError (info)`
Determines whether `info` is an error message, that is:
* `info.details` is an `Error` instance;
* `info.event === 'error'`;
* `info.level` is one of known `errorLevels`.

## `transform (info)`
Called by `winston` internals, performs the actual transformation.
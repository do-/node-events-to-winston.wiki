[`format/Elapsed`](https://github.com/do-/node-events-to-winston/blob/main/lib/format/Elapsed.js) is a [`winston`'s `logform`](https://github.com/winstonjs/logform) compatible info object formatter generating the `message` from the `elapsed` value using `'% ms'` or whatever  template is configured.

# Usage
```js
const winston = require ('winston')
const {Tracker, formatElapsed} = require ('events-to-winston')

const logger = winston.createLogger (transports: [
  new transports.Console ({
    format: winston.format.combine (
      formatElapsed ({
//      template: '%i ms',                              // default: no need to mention
//      check: info => true,                            // to suppress additional checks
//      format: `${info.elapsed} (${info.details.id})`, // example custom format, `template` ignored
      }),
      winston.format.json ()
    )
  }),
])
```
When used with `winston.format.combine`, it 
* looks for the `elapsed` property in the info object,
* if found, performs the additional `check`, just in case. By default it verifies that:
  * `message === event` (set by [`Tracker`](https://github.com/do-/node-events-to-winston/wiki/Tracker), left unchanged)
  * `elapsed` is an integer number
* with all conditions satisfied, sets `message = format (info)`
  * by default, using [`util.format ()`](https://nodejs.org/docs/latest/api/util.html#utilformatformat-args) with the `template`
    * `'% ms'` by default
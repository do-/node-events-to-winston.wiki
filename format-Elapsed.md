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
//      format: `${info.elapsed} (${info.details.id})`, // custom format, `template` ignored
      }),
      winston.format.json ()
    )
  }),
])
```
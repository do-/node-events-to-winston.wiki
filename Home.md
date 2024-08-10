`events-to-winston` is a tool for observing any [`EventEmitter`](https://nodejs.org/docs/latest/api/events.html) with a [`winston`](https://github.com/winstonjs/winston) logger.

# Installation
```sh
npm install events-to-winston
```

# Usage
```js
const {Tracker} = require ('events-to-winston')

// const logger = winston.createLogger (...)
// const myEventEmitter = new MyEventEmitterClass (...)

const tracker = new Tracker (emitter, logger, {
  events: {
    progress: {
      level: 'info',
//    message: 'progress', // by default, equals to the event name
//    message: function (payload) {return `${this.id}: ${payload}%`},        // `this` is myEventEmitter
//    details: function (payload) {return {id: this.id, progress: payload}}, // to set `info.details`
//    elapsed: true,       // to set `info.elapsed`: ms since the `tracker` creation
    }
  }
//, maxPathLength: 100
//, sep: '/'
})

tracker.listen ()

// tracker.unlisten ()
```
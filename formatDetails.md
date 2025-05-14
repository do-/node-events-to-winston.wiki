[`format/Details`](https://github.com/do-/node-events-to-winston/blob/main/lib/format/Details.js) is a [`winston`'s `logform`](https://github.com/winstonjs/logform) compatible info object formatter that appends JSON stringified `info.details` (if defined) to the `info.message`.

The serialization is done by the means of [`safe-stable-stringify`](https://github.com/BridgeAR/safe-stable-stringify?tab=readme-ov-file#safe-stable-stringify), as in `winston`'s own [`json()`](https://github.com/winstonjs/logform?tab=readme-ov-file#json) format.


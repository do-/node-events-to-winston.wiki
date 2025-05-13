[`formatPhase`](https://github.com/do-/node-events-to-winston/blob/main/lib/format/Phase.js) is a [`winston`'s `logform`](https://github.com/winstonjs/logform) compatible info object formatter. It sets two additional `info` properties:
* `info.phase` — the symbolic name of the lifecycle [phase](#phases);
* `info.sigil` — its short (1 char) label
and optionally prepends `info.sigil` to `info.message`.

# Phases

| Name | Sigil | Condition | Description |
| - | - |- |- |
| `error` | `!` | (see below) | This is an error message
| `single` | `*` | `isFirst && isLast` | The only message this `Tracker` ever publishes
| `first`  | `>` | `isFirst && !isLast` | 1st (but not last) `Tracker`'s message 
| `last`  | `<` | `!isFirst && isLast` | last (but not 1st) `Tracker`'s message 
| `other`  | `-` | `!isFirst && !isLast` | Some info during the lifecycle
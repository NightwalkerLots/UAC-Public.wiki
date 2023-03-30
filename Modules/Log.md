## Log

This module stores any mod actions, module detections, and miscellaneouses activities. This module can store up to 32256 log entries (chunks: 64 @ buffer: 512).

Commands:

- Shows log list:

```html
log list <options: ViewOptions | .> <filter: FilterAction | FilterDetection | FilterOther | .>

log list
log list [page 5] [type detection name Hacker]
log list [page 2] [type action modName Mod]
```

- Shows log info on an index:

```html
log info <index: number>

log info 0051
log info 10763
```

## Gamemode

This module detects bad gamemode.

Config:

- automod-default-action: `'warn' | 'kick' | 'ban' | 'blacklist` _Automod default action_
- automod-duration: `TimeFormat` _Automod duration, only applies with `'ban'`_

Commands:

- Adding a detection

```html
allowedgm add <id: any> <priority: number> <filter: TagFilter> <gamemode: GameMode[]>

allowedgm add spec 10 ["spec"] ["spectator"]
allowedgm add surv 10 ["surv"] ["survival"]
```

- Setting a tag filter for detection

```html
allowedgm set-filter <id: any> <filter: TagFilter>

allowedgm set-filter spec ["spec"]
```

- Setting allowed gamemodes for detection

```html
allowedgm set-gamemode <id: any> <gamemode: GameMode[]>

allowedgm set-gamemode spec ["spectator"]
allowedgm set-gamemode member ["survival", "adventure"]
```

- Removing a detection

```html
allowedgm remove <id: any>

allowedgm remove spec
allowedgm remove surv
```

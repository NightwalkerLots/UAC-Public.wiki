<div align="center">
    <img src="https://raw.githubusercontent.com/NightwalkerLots/UAC-Public/rewrite/pack/pack_icon.png" alt="UAC" height="150">
    <br>
    <b>
        This wiki is intended for the rewrite version of UAC. For the legacy wiki, see <a href="https://www.unityentertainment.xyz/uac-user-manual">here</a>.
    </b>
    <br><br>
</div>

## Blacklist

This module prevents blacklisted players from joining the world when enabled.

Commands:

- Adding a player to blacklist

```html
blacklist add <player: name | uid>

blacklist add Hacker
blacklist add #ut8w
```

- Removing a player from blacklist

```html
blacklist remove <player: name | uid>

blacklist remove Hacker
blacklist remove #ut8w
```

- Shows blacklisted players

```html
blacklist list
```

---

## Chat

This module prevents a player from spamming the chat by assing a cooldown after a message is sent and limiting the amount of characters sent every message.

Config:

- slowmode: `number` _Cooldown between message_
- max-length: `number` _Max characters length for a message_

Commands:

- Mute a player

```html
mute <player: name | uid> <type: 'normal' | 'shadow' | 'hard'> <duration: TimeFormat> <reason...: any>
mute <player: name | uid> <type: 'normal' | 'shadow' | 'hard'> <reason...: any>
mute <player: name | uid> <duration: TimeFormat> <reason...: any>
mute <player: name | uid> <reason...: any>

mute Spammer hard 1d Spamming
mute Spammer2 hard Spamming
mute Spammer3 1d Spamming
mute Spammer4 Spamming
mute #ut8x Spam evasion
```

- Mute the server

```html
servermute <type: 'normal' | 'hard'> <duration: TimeFormat> <reason...: any>
servermute <type: 'normal' | 'hard'> <reason...: any>
servermute <duration: TimeFormat> <reason...: any>
servermute <reason...: any>

servermute hard 1d Annoying members
servermute hard Annoying members
servermute 1d Annoying members
servermute Annoying members
```

- Unmute a player

```html
unmute <player: name | uid> <reason...: any>

unmute Hacker Timeout
unmute #ut8x Timeout
```

- Unmute the server

```html
serverunmute <reason...: any>

serverunmute Timeout
```

- Shows muted player list

```html
mutelist
```

---

## Combat

This module detects any cheats used for PvP, such as KillAura, Reach, AutoAim, and AutoClicker. This module has CombatLog detection that can also be integrated with Minecraft commands.

Config:

- max-reach: `number` _Max hit distance_
- max-hor-deg-tol: `number` _Max horizontal degree tolerance_
- max-ver-deg-tol: `number` _Max vertical degree tolerance_
- max-cps: `number` _Max CPS_

- flag-timer: `number` _Time in milliseconds for a flag wears off_
- flag-immune: `number` _Period of time in ticks the player won't be flaggged after flagged_
- alert-threshold: `number` _Number of flags before alert_
- automod-threshold: `number` _Number of flags before automod_

- combat-log-detection: `boolean` _Enables CombatLog detection_
- combat-log-timer: `TimeFormat` _Time for the combatlog marker wears off after player is damaged by other player_
- combat-log-command: `any` _Command to be executed when the combatlogged player rejoins_

- automod-default-action: `'kick' | 'ban' | 'blacklist` _Automod default action_
- automod-duration: `TimeFormat` _Automod duration, only applies with `'ban'`_

---

## Crasher

This module blocks an attempt of crashing a server. Deprecated because the crasher type 1 method no longer works.

The hard limit for a player's position is 50331647 blocks from 0 on an axis.

---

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

---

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

---

## Movement

This module detects any illegal movements with speed and acceleration detection. Supports teleportation command.

Config:

- max-velocity: `number` _Max speed in blocks/tick_
- max-acceleration: `number` _Max acceleration in blocks/tick^2_

- flag-timer: `number` _Time in milliseconds for a flag wears off_

- correction-ticks: `number` _Number of previous ticks to revert the player position_
- correction-threshold: `number` _Number of flags before correction_
- alert-threshold: `number` _Number of flags before alert_
- automod-threshold: `number` _Number of flags before automod_

- automod-default-action: `'kick' | 'ban' | 'blacklist` _Automod default action_
- automod-duration: `TimeFormat` _Automod duration, only applies with `'ban'`_

---

## Nuker

This module detects bad breaking speed.

Config:

- max-speed: `number` _Max block broken speed in blocks/tick before flag_
- max-hard-speed: `number` _Max block broken speed in blocks/tick before automod_

- flag-timer: `number` _Time in milliseconds for a flag wears off_

- automod-threshold: `number` _Number of flags before automod_

- automod-default-action: `'kick' | 'ban' | 'blacklist` _Automod default action_
- automod-duration: `TimeFormat` _Automod duration, only applies with `'ban'`_

---

## RBRelay

This module sends a message to Discord through RealmBot.

Config:

- log-action: `boolean` _Logs mod action_
- log-detection: `boolean` _Logs module detection_
- log-other: `boolean` _Logs miscellaneous stuff_
- log-other-filter: `any` _Category filter for other log type, separated with comma_ (e.g. `playerjoin,playerleave`)

- target-tag: `any` _Target tag_

---

## Whitelist

This module prevents non-whitelisted players from joining the world when enabled.

Commands:

- Adding a player to whitelist

```html
whitelist add <player: name | uid>

whitelist add Mod
whitelist add #ut8x
```

- Removing a player from whitelist

```html
whitelist remove <player: name | uid>

whitelist remove Mod
whitelist remove #ut8x
```

- Shows whitelisted players

```html
whitelist list
```

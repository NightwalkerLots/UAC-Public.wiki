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

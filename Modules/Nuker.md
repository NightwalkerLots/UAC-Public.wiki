## Nuker

This module detects bad breaking speed.

Config:

- max-speed: `number` _Max block broken speed in blocks/tick before flag_
- max-hard-speed: `number` _Max block broken speed in blocks/tick before automod_

- flag-timer: `number` _Time in milliseconds for a flag wears off_

- automod-threshold: `number` _Number of flags before automod_

- automod-default-action: `'kick' | 'ban' | 'blacklist` _Automod default action_
- automod-duration: `TimeFormat` _Automod duration, only applies with `'ban'`_

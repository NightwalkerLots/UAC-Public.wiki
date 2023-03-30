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

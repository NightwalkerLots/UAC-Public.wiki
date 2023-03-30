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

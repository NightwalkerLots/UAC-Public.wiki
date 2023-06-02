<div align="center">
    <img src="https://raw.githubusercontent.com/NightwalkerLots/UAC-Public/rewrite/pack/pack_icon.png" alt="UAC" height="150">
    <br>
    <b>
        This wiki is intended for the rewrite version of UAC. For the legacy wiki, see <a href="https://www.unityentertainment.xyz/uac-user-manual">here</a>.
    </b>
    <br><br>
    UAC is an anticheat created for Minecraft: Bedrock Edition worlds, realms, or servers.
    <br><br>
</div>

## Commands

- `!gui` - Opens up modules GUI that is user-friendly
- `!module` - Edits / configures module
  - `!module configure <id> <property> <value>` - Configures module settings

    If `property` and `value` is unspecified, this shows configurable properties for the module.

    If `value` is unspecified, this shows the info of the property.

  - `!module enable <id>` - Enables a module
  - `!module disable <id>` - Disables a module
  - `!module list` - Shows module list
  - `!module allconfig` - Shows all modules' configurations

## Module: Ban (Passive)

This module is type of passive module which will still work when disabled. This module manages banned people and prevents banned people from joining.

Related commands: `!ban`, `!unban`, `!banlist`

## Module: Block Access (Disabled by default)

This module checks for player permission when placing / breaking a block by testing for player gamemode, allow, deny, and border blocks in the Y direction of the placed block. **Enabling this can cause lag.**

## Module: Blacklist

This module acts like untimed banned and prevents blacklisted people from joining when enabled.

Related commands: `!blacklist`

## Module: Chat (Passive)

This module is type of passive module which will still work when disabled. This module prevents players from spamming the chat by adding slowmode and adding maximum text length. This module also prevents muted players from chatting.

Related commands: `!mute`, `!mutelist`, `!unmute`, `!servermute`, `!serverunmute`

## Module: Combat

This module detects bad combat reach and killaura by calculating toleratable hit angles. It can also detects autoclicker and specific AutoAims. This module has a combatlog handler which will run a command when a user logged out during combat.

This module has potential for causing many false-flags, especially during lag.

## Module: Crasher (Disabled by default, deprecated)

This module automatically takes automod action when someone goes beyond safe distance of a world (50331647). In the recent versions, this hack no longer works.

## Module: Freeze (Passive)

This module is type of passive module which will still work when disabled. This module manages freezed players and prevents freezed players from moving.

Related commands: `!freeze`, `!unfreeze`, `!freezelist`

## Module: Gamemode

This module manages allowed gamemodes for specified selector. This module will automatically takes action if somebody has illegal gamemode.

Note that some cheats may change the gamemode client-sided and remain undetected by the anticheat, but this module will still be enabled by default.

Related commands: `!gamemode`

## Module: IllegalItem (Disabled by default)

This module managed banned items, maximum stack for an item, maximum enchantment levels, allowed enchantments for enchantment slots, detects non-empty container, and sanitizes potentially damaging item.

In the recent versions, this cheat only works in local worlds. It is why this module is disabled by default.

Related commands: `!banneditem`, `!illench`, `!maxstack`, `!sanitize`

## Module: Log

This module logs every automod action & player actions done by modules & moderators. It will also log miscellaneous stuff, such as player join & player leave.

It has 64 storage chunks and each can contain up 512 log entries and 4M characters, which means it can handle up to 32256 entries (last chunk overwritten by the active stream) and up to 256M characters.

Related commands: `!log`

## Module: Movement

This module detects bad velocity & acceleration per tick.

Most movement hacks (such as BHop, Fly, Jetpack, Speed, TP, HighJump, etc.) are failed and detected by this module. Some exclusions are _specific_ flying method that cannot be detected as illegal by this module.

Most false-flags may be caused by this module due to how sensitive the value initially set, especially lag.

## Module: Nuker

This module detects bad block breaking speed. It has high sensivity that will kick nukers very quickly.

This module has potential for causing false-flags due to lag.

## Module: RBRelay (Disabled by default)

No functionality.

## Module: Whtielist

This module acts opposite as the blacklist module. It prevents non-whitelisted people from joining when enabled.

Related commands: `!whitelist`

<div align="center">
    <img src="https://raw.githubusercontent.com/NightwalkerLots/UAC-Public/rewrite/pack/pack_icon.png" alt="UAC" height="150">
    <br>
    <b>
        This wiki is intended for the rewrite version of UAC. For the legacy wiki, see <a href="https://www.unityentertainment.xyz/uac-user-manual">here</a>.
    </b>
    <br><br>
</div>

## Authorization

In SE3 and UAC, there are 3 ways to obtain access to UAC:

1. Having OP in a world

    By default, the configured permission level set for Minecraft OP is `100`.

    **Note that this does not work in Realms.** For BDS, this requires `op-permission-level` to be set to `2`, `3`, or `4`.

2. Through the `!auth` command

    This command is intended to be used for realms, in which case the OP detection does not work. This command is a one-time use by anyone.

    If an operator uses this command, the command will be deleted and nothing else happens.
    Otherwise, this command will request you to add a tag provided. If success, a new random permission key will be created will permission level 100, and the command will be deleted.

3. Through the `!op` command

    This command allows you to enter the permission key set by the realm / server owner given to you.
    This is different from gaining access by having OP in a world - it has its own permission level set different from the OP permission level.
    This means staffs can use staff commands only without the need of being OP.

    For example, if the admin gives the key `5bcc2e107e190cdf` to you, you'll have to type `!op 5bcc2e107e190cdf`.

## How Permission Works

SE3 uses a permission system that uses keys, which each represents its own permission level. For example, players with permission key `staff` which has level `60` can only access commands that has minimum level `60` or below. There are no keys set by default.

OP level means the permission level players will have then they have Minecraft OP. By default, this sets to `100`, which means giving someone OP will grant them access to sensitive system commands, such as `!eval`, `!permission`, etc.

Permission key list can be configured via the config file `scripts/core/config/permission.js`, or through in-game command `!permission`. There are no limits on how many keys that can be set at once, however the maximum key length that's assignable to a player is 23 characters.

Permission keys are stored externally. This means everyonce can see them. However, they will only see the ciphered text of permission keys. SE3 uses AES-256 with Counter mode to encrypt / decrypt the list. The cipher key & counter is randomized on first-use, unless set in the config.

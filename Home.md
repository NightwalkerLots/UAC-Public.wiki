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

## Installation (local worlds)

1. Pick a world you wish to install UAC on, otherwise create a new one.

2. On the experimental section, enable Beta-API.

3. On the behavior packs section, apply Unity Anticheat.

4. Create / load the world and type `!auth`.

    Ignore this step if you're willing to upload the world to UAC.

## Installation (realms)

1. Pick a world you wish to install UAC on, otherwise create a new one.

2. On the experimental section, enable Beta-API.

    If realm does NOT support enabling experimental features, you'll have to download the world, enable Beta-API experimental feature, and replace your realm world with the world.

    If you're creating a new world from realm and cannot find / enable the experimental feature, you'll have to follow the installation guide on local worlds **without applying UAC** and upload your world from there.

3. On the behavior packs section, apply Unity Anticheat.

4. Join the realm and type `!auth` to gain a one-time access to UAC and follow the instruction given.

## Compiling

Prerequisites:

- [Node.js](https://nodejs.org/)
- [TypeScript](https://www.npmjs.com/package/typescript)

To compile script files: run `tsc -p dev/tsconfig.json`.

To watch script file changes: run `tsc -w -p dev/tsconfig.json`

To update the compiled script, copy the `pack` (output) folder to the following destination:

- Release: `%localappdata%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\development_behavior_packs`
- Preview: `%localappdata%\Packages\Microsoft.MinecraftWindowsBeta_8wekyb3d8bbwe\LocalState\games\com.mojang\development_behavior_packs`

The pack will not be cloned into individual worlds when applied and acts as a _pack source_ for all worlds. If you did not want this to happen, change the `development_behavior_packs` to `behavior_packs`.

An utility file (`util.bat`) is provided to do the job easier.

- `compile` compiles the script files, it is the same as running `tsc -p dev/tsconfig.json`
- `watch` watches for script file changes, it is the same as running `tsc -w -p dev/tsconfig.json`
- `ur` copies the `pack` folder into the release destination
- `up` copies the `pack` folder into the preview destination
- `cls` clears the input
- `exit` exits the input

Individual commands can be called instantly without the need to open the input (e.g. `util.bat watch`).

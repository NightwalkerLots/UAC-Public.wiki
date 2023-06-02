<div align="center">
    <img src="https://raw.githubusercontent.com/NightwalkerLots/UAC-Public/rewrite/pack/pack_icon.png" alt="UAC" height="150">
    <br>
    <b>
        This wiki is intended for the rewrite version of UAC. For the legacy wiki, see <a href="https://www.unityentertainment.xyz/uac-user-manual">here</a>.
    </b>
    <br><br>
</div>

## Editing the pack

Before getting started, it is best to use [Visual Studio Code](https://code.visualstudio.com/) or any code editor that has JavaScript / TypeScript IntelliSense and JSDoc support to prevent any mistakes while editing.

For an existing world, you can locate your world in `%localappdata%\Packages\Microsoft.MinecraftUWP_8wekyb3d8bbwe\LocalState\games\com.mojang\minecraftWorlds`, and in the `behavior_packs` folder of the world, look for UAC pack, and from there you can navigate and edit the code directly.

To modify the pack or its configuration globally, you will first have to download the pack from releases. If the extension provided is `.mcpack`, rename it to `.zip`. Extract into a new folder. (For some zip explorer, It is actually possible to edit the zip directly, but it is not recommended)

The configuration files are located in `scripts/core/config` (for SE3 configuration) and `scripts/ac_core/config` (for UAC configuration) relative to the root of the behavior pack. Most of the configurations has its own description & structure.

After done editing the pack, zip the folder **contents** and change the extension from `.zip` to `.mcpack`. From there, you can import and use your modified pack.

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

# Bitburner workspace

This project features a little workspace for developing Bitburner ([github](https://github.com/bitburner-official/bitburner-src)) ([steam](https://store.steampowered.com/app/1812820/Bitburner/)) scripts in VS Code.
Bitburner is a cool idle game built around writing "hacking" scripts. Their in-game editor is already
pretty good, but for actually building bigger interconnected systems using an external editor is more convenient.

To sync files between Bitburner and VS Code the [Bitburner File Sync Plugin](https://github.com/ficocelliguy/bitburner-file-sync-plugin) is used.

## Contents

This projects features a few quality of life features to help managing Bitburner script development:
- Biome for formatting and linting.
- Typescript for type validation.
- VSCode settings for Biome & bitburner-file-sync-plugin

## Usage

To use the workspace you'll need to perform a few steps.
1. Start a Bitburner Remote API using the Bitburner File Sync Plugin: `Command palette (CTRL+SHIFT+P)` -> `Bitburner: Start Sync Server`
2. In Bitburner: `Options` -> `Remote API` -> `Connect` (port: 12525)
3. In VSCode: `Command palette` -> `Bitburner: Download files from Server`

You should get `NetscriptDefinitions.d.ts` and `NetscriptGlobals.d.ts` in your root directory. If that is not the case select `Command palette` -> `Bitburner: Download Type Definitions`.

Files should be synced in the `src/` directory automatically while you edit them. Note that you need to re-enable the server and the connect in Bitburner each time you start up.

### Development

To install the linter/formatter and typescript you can run `pnpm install`.

### Who stores what

The idea behind this project setup is that the game itself still takes care of storing your scripts. Because of this the `src` directory is git-ignored.
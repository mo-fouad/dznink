<p align="center"><img src="docs/icon.png" width="96" alt="DznInk"></p>
<h1 align="center">DznInk</h1>
<p align="center">You describe it, DznInk designs it.</p>

DznInk is a light desktop canvas where an AI agent builds designs and you watch them appear. You ask Claude for a screen, it builds it on the canvas; you pan, zoom, point at a layer, adjust it, and export.

![DznInk with three screens an agent built](docs/screenshot.png)

## Download

| System | File |
|---|---|
| Mac, Apple Silicon (M1 and later) | [DznInk-mac-arm64.dmg](https://github.com/mo-fouad/dznink/releases/latest/download/DznInk-mac-arm64.dmg) |
| Mac, Intel | [DznInk-mac-x64.dmg](https://github.com/mo-fouad/dznink/releases/latest/download/DznInk-mac-x64.dmg) |
| Windows 10 and 11, 64-bit | [DznInk-win-x64.exe](https://github.com/mo-fouad/dznink/releases/latest/download/DznInk-win-x64.exe) |
| Linux, AppImage | [DznInk-linux-x86_64.AppImage](https://github.com/mo-fouad/dznink/releases/latest/download/DznInk-linux-x86_64.AppImage) |
| Linux, Debian and Ubuntu | [DznInk-linux-amd64.deb](https://github.com/mo-fouad/dznink/releases/latest/download/DznInk-linux-amd64.deb) |

All versions are on the [releases page](https://github.com/mo-fouad/dznink/releases).

**Mac:** this version is not yet signed with Apple, so the first time you open it macOS says it cannot verify DznInk. Open **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**. It asks once.

**Windows:** the installer is not signed yet, so Windows shows "Windows protected your PC". Choose "More info", then "Run anyway".

## Start designing

There are two ways to ask for a design. Both use your own Claude account; DznInk has no account of its own and sends your designs nowhere.

**From Claude Code.** Open Settings (the gear) and press **Connect** under Claude Code. Then start Claude Code in a terminal and ask: "build a sign-in screen in DznInk". The canvas shows the work as it happens.

**From the chat bar in the app.** Open Settings, and under **AI** paste an Anthropic API key ("Get a key in your browser" opens the page that makes one). Then type in the bar at the bottom of the window. The chat runs through [Claude Code](https://claude.com/product/claude-code), which must be installed.

The [guide](GUIDE.md) covers everything else: the chat and attachments, the Design context page, adding skills, connecting agents over MCP, and the shortcuts.

## What it does

- Builds screens from a description, and changes them when you point at a layer and ask.
- Opens `.dzn` and `.pen` files, and imports Figma `.fig` files.
- Layers, pages, a style guide the agent follows, and a small panel to adjust what it built.
- Before and after for each request, with one undo for all of it.
- Export as PNG, or copy as PNG, SVG or JSX.
- Stays fast on large files: a 29,500-layer design draws a frame in under 3 ms.

## Problems and ideas

Please use [Issues](https://github.com/mo-fouad/dznink/issues). Say which system you are on and the version shown in Settings, under About.

## Support DznInk

DznInk is free. If it is useful to you, [sponsoring](https://github.com/sponsors/mo-fouad) pays for the time to keep building it.

## Licence

Free to use, including for commercial work; see [LICENSE.txt](LICENSE.txt). The source is not published. DznInk includes software and fonts by others, listed in [NOTICES.txt](NOTICES.txt). DznInk is not made by or affiliated with Anthropic, Figma or pen.dev.

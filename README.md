# Shade

Shade brings back classic Mac OS **WindowShade** for modern macOS. Double-click any window's title bar, in any app, and the window rolls up so only its title bar shows. Double-click again and it rolls back down. More at [magia-practica.github.io/shade](https://magia-practica.github.io/shade/).

## Requirements

macOS 26 Tahoe or later.

## Install

**Download:** grab the latest `Shade-<version>.dmg` from the [Releases page](https://github.com/magia-practica/shade/releases/latest), open it, and drag Shade to your Applications folder.

**Homebrew:**

```sh
brew install --cask magia-practica/tap/shade
```

Shade keeps itself up to date after that.

## Trial and price

Shade is free to try for 14 days, with everything switched on. After that it is a one-time $5 purchase through [Polar](https://buy.polar.sh/polar_cl_w4foa2iwRFCTezmYEJictZkEPfqcTbX9YiLTZ4aWEpt). You will get a license key to enter in Shade's Settings.

## Permissions

- **Accessibility (required).** Shade needs this to see your double-clicks on title bars and to move windows. Nothing works without it.
- **Screen Recording (optional).** Shade can use it to show a picture of the title bar on the rolled-up bar. If you skip it, Shade still works and shows a plain bar instead.

Shade's first-run setup walks you through both.

## Privacy

Network use is limited to Polar license checks and Sparkle update checks. There is no analytics or crash reporting. Captured images live only in memory.

## Uninstall

Quit Shade from its menu bar icon, then delete Shade from your Applications folder. If you installed with Homebrew, run:

```sh
brew uninstall --cask shade
```

## Support

Questions, bugs or ideas? Please open an issue on this repository's [Issues](https://github.com/magia-practica/shade/issues) page.

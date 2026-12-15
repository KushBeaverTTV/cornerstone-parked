# Cornerstone Parked

![Cornerstone Parked](assets/banner.png)

A bar pill for windows you have parked: minimized windows, and windows on Hyprland
special workspaces. It takes no space when nothing is parked.

## Screenshots

<img src="assets/screenshots/drawer.png" alt="The Cornerstone Parked drawer listing two minimised windows" width="350">

The drawer with two minimised windows.

Taken on the author's Omarchy desktop with real data.

## What it does

- **Bar pill**: hidden when nothing is parked. When something is, it shows a count
  (`󰖰 N`). It updates from Hyprland events, not by polling.
- **Left click**: opens a list of the parked windows, with app icons and the workspace
  each one is on. Restore a window by clicking it, or close it from its row.
- **Right click**: restores every minimized window.
- **Restore all minimized**: a button in the list, shown when more than one window is
  minimized.

Windows on a special workspace named `special:wispr-hidden` are internal helper windows
and are never listed.

## Install

Needs Hyprland (the default on Omarchy), `hyprctl` and `jq`.

```sh
omarchy plugin add https://github.com/KushBeaverTTV/cornerstone-parked.git --enable
```

## Configure

There are no settings. The pill appears by itself when a window is minimized or moved
to a special workspace.

## Troubleshooting

- **The pill never appears.** Check that `hyprctl activeworkspace -j` prints JSON in a
  terminal. If it does not, Hyprland is not running as expected.
- **Restore does nothing.** The restore uses `jq` to read the active workspace. Install
  `jq`.

## Tests

```sh
node tests/run.js
```

The tests cover the list parsing, sorting and labels. They do not talk to Hyprland.

## Where this came from

Part of the Cornerstone set of Omarchy shell plugins by Kush Beaver Productionz.

## Not finished

- The Hyprland commands (restore, close) were not run against a live Hyprland session
  in this pass. Only the parsing is tested.

## Licence

MIT. See [LICENSE](LICENSE).

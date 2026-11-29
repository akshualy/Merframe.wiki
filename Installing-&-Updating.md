Downloads are on the [releases page](https://github.com/akshualy/Merframe/releases) and on the [Merframe website](https://yareli.net/merframe).

## Windows

Pick the `.exe` (NSIS installer) or the `.msi`. Windows may warn you on install that the application is not known. This is normal, and I'm not willing to pay Microsoft to make it go away.

## Linux

`AppImage` is the preferred way of running the application. Due to how GitHub serves files, you must set the execution permission yourself:

```bash
chmod +x ./Merframe_amd64.AppImage
```

`.deb` and `.rpm` packages are provided for Debian, Ubuntu, Fedora and their relatives.

On Arch, install the `.pkg.tar.zst` with `pacman -U`, or build it from source with `makepkg` in [`packaging/arch/`](https://github.com/akshualy/Merframe/tree/main/packaging/arch).

The in-game overlays need X11 or XWayland. Proton runs the game under XWayland, so Wayland desktops (including Hyprland) work. For more information, read [Overlays](Overlays).

## Updating

The app offers you a self-installing update when one is available. You may disable this under Settings -> General -> Updates, or during any update offer. The About page has a button to check for updates manually at any time.

The Arch package does not update itself. You'll have to install the next `.pkg.tar.zst` with `pacman -U` again.

## Tray

Merframe can keep running in your tray when you close the window, which keeps overlays and notifications working. The first time you close the window, Merframe will ask you whether it should minimize to the tray or quit.

That answer will be remembered, but you can change it at any time under Settings -> General -> Tray -> "When you close the window": `Ask`, `Minimize to tray` or `Quit`. Through the tray icon you can show Merframe again or fully close it.

If your desktop has no tray, closing the window always quits Merframe. Refer to your window manager's instructions on how to get a tray bar.

## Where Merframe data is

| Platform | Directory |
| --- | --- |
| Linux | `~/.local/share/Merframe/` |
| Windows | `%APPDATA%\Merframe\` |

This folder has the SQLite database (`merframe.sqlite`), the last inventory as `inventory.json.gz`, the WFCD data and image cache, the settings (`merframe.json`), the warframe.market token (`market_token`) if Merframe is unable to store it in your OS keyring, and Merframe's own log `merframe.log`. Please attach the Merframe log to bug reports.

You can delete your Merframe data through a button under Settings -> General -> Danger Zone. You may also manually delete the Merframe folder, but will need to manually remove the warframe market token from your OS keyring.
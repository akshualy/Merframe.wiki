Merframe draws small windows over the game. Every overlay is also shown on the Overlays page of the app, in case you prefer a multi-monitor setup or your window manager is not supporting Merframe.

## Contents

- [Where overlays work](#where-overlays-work)
- [Settings shared by all overlays](#settings-shared-by-all-overlays)
- [Broken overlays](#broken-overlays)
- [Relic Rewards](#relic-rewards)
- [Relic Recommendation](#relic-recommendation)
- [Riven](#riven)
- [Ducatering](#ducatering)
- [Live Arbitration](#live-arbitration)
- [In-game notifications](#in-game-notifications)

## Where overlays work

| Platform | Works |
| --- | --- |
| Windows | Yes. The game has to run in borderless or windowed mode, a fullscreen game draws over every other window. |
| Linux, X11 | Yes |
| Linux, Wayland | Yes, through XWayland. Proton runs the game under XWayland, so Hyprland, KDE and GNOME on Wayland will work. |

"Where an overlay renders" on the Overlays page has three choices:
- `Over game if possible` (default): overlay windows when the session allows it, otherwise the Overlays page
- `Always over the game`: In case Merframe thinks your Window Manager doesn't support overlays but you're sure that it actually does
- `Only the Overlays tab`

"Monitor" has the choice "Automatic", and will list your other monitors should you desire to put it onto a different monitor.

On base Wayland, your chosen Monitor may be ignored if the game is focused on a different one. There is no fix for this.

On Hyprland, the space around an overlay may be blurred. Add `windowrule = no_blur on, match:title ^(Merframe .*)$` to your config to turn that off (on older Hyprland versions: `windowrule = noblur, title:^(Merframe .*)$`).

## Settings shared by all overlays

- `Enable overlays` is for all overlays. Off disables every overlay (including in-game notifications).
- `Only while the game is active` hides the overlay windows while Warframe is not the focused window.
- `Overlay opacity`
- `Placement`, per overlay: top left, top right, bottom left, bottom right, center.
- `Test`, per overlay: shows the overlay with example data so you can see how it looks and where it will show. Click `Stop` to hide it again.
- `Text size` and `animations` under Settings -> General -> Display apply to the overlays as well.

Overlays can only show while Merframe is running. If you don't want to see the main window, you can minimize Merframe into the tray (Check [Installing & Updating](Installing-&-Updating#tray)).

## Broken overlays

If Warframe updates and significantly changes the system an Overlay relies on (for example, complete rework of the riven rolling system), it will result in Merframe being unable to work with it. The Overlay page itself will display how many Overlays currently do not work, and each Overlay itself on that page will have a marker if it is affected.

There is nothing you can or need to do, the next Merframe update will contain a fix.

## Relic Rewards

Shown while the relic reward selection is open. It mirrors the rewards shown and highlights the recommended pick. It also shows Platinum and Ducat value of each reward, and whether the part is owned or still needed for a set.

Rewards you've already picked during the current fissure will be reflected on this display.

- `Show your Platinum and Ducats` shows your current balance in the overlay in the bottom right.
- `Copy the rewards to the clipboard` writes the rewards and their platinum prices to your clipboard when the screen opens.

## Relic Recommendation

Shown while the relic select screen is on open. It ranks your relics for the fissure you picked/are running and shows the best ones.

Relics you've already picked during the current fissure will be reflected on this display.

- `Relics shown` allows you to adjust the amount between `3` and `10`.
- `Owned refinement` or `Always Radiant` toggles whether Merframe calculates the payout as if you refine the relic first, or at the current refinement of your relic.

## Riven

Shown while you inspect (from a chat link) or cycle a riven. It grades the riven's stats against the ranges of its weapon, displays desired stats, and shows how closely matching rivens are priced on warframe.market.

## Ducatering

Shown while the Ducat Kiosk is open. It walks you through selling your Prime parts for Ducats. Since this is a more complex flow, you can read [Ducatering](Ducatering) for the whole flow and the filters. Filter changes only apply on new screens.

## Live Arbitration

Shown while an Arbitration runs and for a brief moment after the run ends. It shows how efficient your Arbitration run is, if you're interested in meta runs, such as elapsed time, reward cycles, drones, drones per minute, and alive enemies. Some Arbitration information is unfortunately host-side, so the drone and enemy stats will not show if you're the client.

## In-game notifications

Notifications can be shown as an overlay in-game. Turn this on under Settings -> Notifications -> "In-game notifications" and pick which types to show (all enabled by default). It needs overlays enabled. For more information, you may read up on [Notifications](Notifications).
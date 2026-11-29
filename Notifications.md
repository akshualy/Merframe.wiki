Merframe can inform you about events in the game or on warframe.market as they happen. There's two separate setting setups for "where" and "what".

## Contents

- [Where](#where)
- [Alert types](#alert-types)
- [Fissure Alerts](#fissure-alerts)
- [Reward Alerts](#reward-alerts)
- [Arbitration Alerts](#arbitration-alerts)
- [Cycle Timers](#cycle-timers)
- [Discord](#discord)

## Where

Under Settings -> Notifications:

- Toasts (notification pop-ups) in the app, with a position (any corner, top center or bottom center). Errors are always shown.
- `In-game notifications` will display the same notifications as an overlay over the game, with their own position. Off by default, needs overlays enabled. You can mute these one by one. Options are inventory changes, completed trades, fissure alerts, reward alerts, Arbitration alerts, timer alerts, closed market orders and auctions.
- `Desktop notifications`, with or without your desktop's notification sound.
- Only notify while Warframe is in the background (on by default).
- `Mirror to Discord` will result in a webhook that gets sent the alert types you pick. See [Discord](#discord). Any other application that accepts discord-shaped webhooks will work as well (such as Fluxer).
- `Test Notifications` sends a test through everything you turned on, including settings you have not saved yet.

What you get notified about can be configured under Settings -> Alerts.

## Alert types

| Type | When |
| --- | --- |
| Inventory changes | A new inventory was read from the game and something changed |
| Completed trades | A trade went through, alongside what you gave and got |
| Closed orders and auctions | Merframe closed a warframe.market order or auction after a trade (Settings -> Market and Data) |
| New conversations | Someone opened a chat with you in the game |
| Fissure alerts | A fissure matched one of your filter rows |
| Reward alerts | An alert, invasion or event offers a reward you are filtering for |
| Arbitration alerts | A reminder for or filter-matching Arbitration rotation is coming up or started |
| Cycle timers | A world cycle is about to change into a phase you picked |

## Fissure Alerts

Each row is one filter. Tier, Location (any planet, Veil Proxima and other Railjack regions), Mission type, Subtype (Normal, Steel Path, Normal + Steel Path, Void Storm). A fissure or Void Storm notifies when it matches any of the rows. The World page of Merframe shows the fissures that match.

## Reward Alerts

Notifies when an alert, invasion or event has one of the configured rewards. You may configure for Orokin Reactors, Orokin Catalysts, Exilus Adapters, weapons, and any weapon part you add from the search box. The World page shows the matching missions in a separate card for them.

`Weapons` has four choices:
- `None`
- `Missing for mastery, outside the usual invasion pool`: weapons you still need for mastery that invasions rarely give
- `Missing for mastery` (default): any weapon you still need for mastery
- `Any`: every weapon and weapon part, whether you need it or not.

## Arbitration Alerts

Notifies about arbitrations that match every group below. An empty configuration group matches everything.

- Mission types, Planets, Factions
- Community tiers (S, A, B, C, D, Special and F). The tiers are from [arbi.guide](https://arbi.guide) and are retrieved once a day, the rotation forecast is from browse.wf.
- Specific nodes
- `Only favourite nodes`

`Advance notice` can notify at rotation start, or 5 to 60 minutes before. `Also notify at rotation start` sends a second notification when the rotation begins.

`Show on the World page` adds a compact Arbitration card beside the cycle timers.

Marking a node as a favourite on the Arbitrations page or setting a reminder on a rotation will also notify.

## Cycle Timers

Notifies once per cycle, before any phase you picked begins. Will work for Earth (Day, Night), Cetus (Day, Night), Orb Vallis (Warm, Cold), Cambion Drift (Fass, Vome), Duviri (Joy, Anger, Envy, Sorrow, Fear) and the Zariman (Corpus, Grineer). "Notify ahead of the phase" changes how early the notification is sent, allowing between 1 and 30 minutes advance notice.

## Discord

Paste a webhook URL under `Mirror to Discord` and pick the types to send. Available types are new conversations, fissure alerts, reward alerts, Arbitration alerts, or cycle timers. The conversation message is a template you can edit, where `{tenno}` is the name of the player that messaged you. The default is:

```
{tenno} started a conversation with you in Warframe.
```
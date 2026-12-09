# Zoom GX1on Sync Pulse Mod

![Zoom GX1on Sync Pulse Mod](photo.jpg)

Syncs the looper in a Zoom GX1on to a drum machine. The sync pulse from a Pocket Operator PO-12 gets counted 8, 16 or 32 times by a Digispark, which then triggers a reed relay that stomps the looper right in time.

A pulldown resistor sits on the analog pin, and the sketch listens for about a volt (analogRead around 200). A switch arms it. Arming it again during the short color fade changes the count to 1, 2 or 4 measures.

## Hardware

Digispark.

## Code

- [`GX1onSyncPulse/GX1onSyncPulse.ino`](GX1onSyncPulse/GX1onSyncPulse.ino)

## Write-Up

Photos, video and the full story are on [woz.lol](https://woz.lol/zoom-gx1on-sync-pulse-mod/).

## License

MIT, see [LICENSE](LICENSE).

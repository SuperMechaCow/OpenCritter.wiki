# Hardware Mods
## Tactile Switch Swap [DevKit1]
The ABC buttons of the first batch of DevKit1 use a flat, small footprint switch that's difficult to press. You can replace these with common 6mm tactile switches. 6mm tacts take less actuation for and have a satisfying click.

With a small pair of lead clippers / diagonal cutters, snip the legs off the buttons on the board. Remove the remaining solder and lead ends with a soldering iron and desolder pump / desolder braid.

Snip the leads of the tactile switches in half, and fold the remaining under the switch body as flat as you can. Solder the folded under leads onto the original button pads on the board.

Power on the device and test!

![](https://imgur.com/PbVw06d.jpg)

## Power Switch Mod [DevKit1]
Due to humans doing human things, a footprint was never placed for a power switch on DevKit1. This caused DevKit1s to be shipped with a simple Male-Female pair of jumpers to cut or provide power from the battery.

You can cut the connector off each jumper and solder each jumper wire to a common SPST switch (I used an SPDT switch). Make sure to isolate the solder joints with electrical tape or shrink tubing.

Flipping the switch should now power the device on and off!

![](https://imgur.com/rrt4Nxa.jpg)
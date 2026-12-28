<img src="icon.png" width="110" alt="">

# Pivot

Find out if the sofa goes through the door, before you pay for it. A native Kotlin app for PICO spatial headsets.

![A full-size sofa standing on its end and tipping under a door frame, with a panel of sizes](screenshot.png)

## Install

1. Download `pivot.apk` from [Releases](../../releases/latest).
2. Start the PICO emulator (tested on 6.3.1).
3. Run `adb install pivot.apk` and open **Pivot**.

## Try it

1. Open it in the living room scene and allow room access. It starts with a 210 × 95 × 85 cm sofa, a 76 cm door and a 100 cm hall, and says "I found no way in".
2. Wait a few seconds for **Use the door I can see** and press it. It says "Only just, tipped on its end", and the sofa moves through the door.
3. Press **Model**, then **Play**, to watch it small.
4. Press **+10** on Hall width twice. The answer turns green.

It treats the sofa as a plain box. It assumes a door in the long side of a straight, empty hall, a door opening 1.98 m high, a ceiling of 2.40 m and a wall 12 cm thick. Measure your own door and hall before you buy.

So far it has been tested in the emulator only, not on a headset.

# Pebble Round 2 watch face

A browser prototype for an analogue watch face with a 24-hour readout, a stacked date and a small recoil on each tick. The time and date shift sideways independently to stay clear of the hour and minute hands.

## Try it

Download the repository and open either HTML file in a browser. Both pages work offline without a build step.

- [Watch simulator](index.html) — Enter `00:30`, then advance one minute to see the date switch sides. Try `00:55` to see the time move close to the edge. Select **Live** to return to local time.
- [Date placement comparison](date-positions.html) — Choose **21:24** and press **Play** to compare horizontal movement with a curved path and a reference layout.

In the simulator, switch between **Direct tick** and **Recoil** at quarter speed to see the seconds hand overshoot and settle. The default 20% overshoot moves the tip about 2.4 pixels past the mark.

## Display model

The dial renders at 260 × 260 pixels with 64 colours and a simulated 48 ms frame interval based on [PebbleOS full-screen timing](https://github.com/coredevices/PebbleOS/blob/3b7142a679c5be1d3d2812b5638b18822fe3f48c/fw/applib/ui/animation.h#L80-L89). Physical contrast, refresh timing and battery use remain untested on the watch. This repository contains the HTML prototypes only.

## References

The design draws on [Thin by Chris Lewis](https://apps.repebble.com/thin_550ccb556caaed4e0100006d) and the seconds-hand motion in the Samsung Galaxy Watch8 Classic reveal. The comparison adapts the [date offsets in Obsidian by Stefan Heule](https://github.com/stefanheule/obsidian/blob/ba9eaa63afa50a3c6faec28323091df242a9c0e6/src/drawing.c#L231-L241) to a three-line date on the larger dial.

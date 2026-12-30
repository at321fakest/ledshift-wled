# Building LEDshift

```bash
npm run build
pio run -e ledshift
```

`ledshift` is `esp32dev` without Alexa, Philips Hue sync, infrared remotes, MQTT and wired DMX input.
Art-Net, E1.31, ESP-NOW and sound input are still in. To get a feature back, remove its flag (and its
library under `lib_ignore`) from `[env:ledshift]` in `platformio.ini`.

## WLED effects

Only the WLED effects in `WLED_KEEP_FX` (numbers from `wled00/FX.h`) are built in: Solid, Chase, Noise 1 and Sunrise. Add a
number to get one back; particle effects, GIF images and the Pixel Forge page work the same way (`WLED_ENABLE_GIF`,
`WLED_DISABLE_PIXELFORGE`). Effect numbers do not move: the others stay reserved, and LEDshift asks for its own numbers
(142, 169 to 171, 223, 224). A saved look with an effect that is not there plays LEDshift Ramp (`WLED_FX_REPLACEMENT`). The Test
controllers read the same list.

## Shared scripts

`tools/cdata.js` joins the scripts in `LS_SCRIPTS` (`wled00/data/lsmap/ls*.js`) into one `ls.js`. The
firmware stores it once and the pages (`/ls`, `/perform`, `/nodes`, `/map`) load it. The page sources keep
one `<script src>` per file, in the head for `lsui.js`; the build swaps them for `ls.js`. A new shared
script must be added to `LS_SCRIPTS` after the ones it uses, or the build stops with an error.

If a controller drops the request for `ls.js`, the page loads itself again after 1.5 seconds.

## Space

A program slot on a 4 MB controller holds 1,572,864 bytes.

| Build | Used | Free |
|---|---|---|
| `esp32dev`, scripts copied into every page | 1,547,344 | 25,520 |
| `ledshift`, scripts shared | 1,420,112 | 152,752 |
| `ledshift` with the sequencer (`sequence.md`) | 1,440,752 | 132,112 |
| `ledshift` with the timeline, all WLED effects | 1,531,135 | 41,729 |
| `ledshift` with four WLED effects | 1,393,295 | 179,569 |

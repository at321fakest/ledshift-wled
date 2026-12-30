# Nanoleaf panels

The Android app plays Nanoleaf panels as one more LEDshift controller, with one pixel for each panel. Add them at the bottom of
its start screen, then link them like any other controller (Layers › *Linked controllers*).

- **It lives in the page.** Panels are a controller of the kind of the Test Ring (`tools/testring/sim.js`, `NANO_SEED`), under the
  address `nanoleaf-<serial>`, which only the app knows. A page of a real controller loads the script for it from the app
  (`NANO_TAG` in `tools/cdata.js`), so panels and real controllers can be linked from either side.
- **Colors** go to the app 20 times a second (`LSApp.nanoFrame`) and from there to the panels (`NanoLink.kt`). The page on the screen
  sends them; without one the panels go back to the effect they had before.
- **Order**: the panels are one line from an end through the nearest neighbors, so a comet runs from panel to panel. The previews draw
  them where they hang (`LSSpots`).
- **Protocol**: the first model (Light Panels, "Aurora", NL22) streams with version 1 of `extControl`, all later ones with version 2.
  Tested against a make-believe server only (`NanoLinkTest.kt`), not yet on real panels.

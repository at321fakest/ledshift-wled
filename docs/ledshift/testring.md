# Test Ring

A LEDshift controller that exists only in the app, to try things without lights around: 230 LEDs in
three pieces like the Ring. The app serves the same pages a controller does from its own files, and
`tools/testring/sim.js` answers their requests and draws the LEDs.

Exact: everything LEDshift makes (steps, drivers, node graphs, looks, blends, opacity), as it runs the
program with the code the node editor's preview and the firmware share. Approximate: WLED's own
effects are recordings (`lsfx.bin`), tinted with the gradient; only their speed follows. Missing:
schedules running, playlists, sync, 2D, outputs, the classic WLED pages.

Sound is the phone's mic when it is on in Settings, else a made-up beat at 120 BPM.

```text
node tools/testring/make.js ../ledshift-android/app/src/main/assets/ring   # before building the app
node tools/testring/serve.js <folder> 8790                                 # http://testring.localhost:8790/ls
```

`ring.json` holds the names and gradients read from the real Ring. Raise `v` in make.js when a change
should make existing Test Rings start over.

# Test Ring and Test Wall

Two LEDshift controllers that exist only in the app, to try things without lights around: the ring has
230 LEDs in three pieces like the Ring, the wall 300 in two halves. The page of one also plays the
other, so they can be linked and played together. The app serves the same pages a controller does from its own files, and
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

The wall is at `http://testwall.localhost:8790/ls`. On a computer each address remembers its own copy
of both; in the app they are shared. `ring.json` holds the names and gradients read from the real Ring. Raise `v` in make.js when a change
should make existing Test Rings start over.

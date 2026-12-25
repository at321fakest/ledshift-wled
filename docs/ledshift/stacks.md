# Stacks

A stack is a layer's effect as a short list of steps: the middle ground between the fixed layer
card (One effect, Brightness + Colour) and the node editor. Layers › a layer's mode switch ›
**Stack**.

## Steps

Steps run top to bottom (`wled00/data/lsmap/lsstack.js`).

| Step | Kind | Sliders (live) | Dropdowns (rebuild) |
|---|---|---|---|
| Ramp | value | Repeat, Speed | Ends: Repeat / Mirror |
| Noise | value | Scale, Speed | Detail |
| Solid | value | Value | |
| Sound | value | Gain, Fall | Band |
| Level | changes the value | Contrast, Offset | Invert |
| Colour | value → colour, one per stack | Repeat, Offset, Speed | Gradient along the LEDs / from brightness |
| Trail | previous frame, one per stack, last | Length, Drift | Blend |

A second value step joins the value so far by its "Blend with above" dropdown (Multiply, Add, Lighten,
Replace, Overlay). Colour uses the layer's own gradient (the segment palette). Without a Colour step the
stack is grey.

A Ramp has a curve (`curve`: up to 8 points `[position, brightness]`, `s.join`: straight, smooth or
steps between them), drawn in the ramp editor. It is built into the program, so the lights follow
when the finger lifts, not during the drag.

Overlay darkens where the picture below is dark and brightens where it is bright. In "Blend with
above" the steps above are the picture; in Trail it is the new frame, with the previous one laid
over it by Length.

## How it runs

`LSStack.build()` turns the stack into an ordinary node graph and `LSGraph.compile()` into a
program, stored in a graph slot of the layer's controller (free slots are taken from 31 down;
the node editor fills from 1):

- `/lsg<slot>.json`: the program the controller runs ("LEDshift Graph", `c3` = slot)
- `/lsg<slot>.src.json`: the graph, with the stack in its `stack` field (what the app reads back)

Two graph features carry the live part (also usable as nodes, see [nodes.md](nodes.md)):

- **Control** (`OP_PARAM`): a value the program reads from RAM. Every stack slider is one.
  `{"ls":{"gp":[slot, k, value, ...]}}` sets control `k` of the cached program, with no file
  write; the program file carries the saved values in `"params"`. The app writes the files 1.5 s
  after the last slider move.
- **Clock** (`OP_ACCUM`, frame program): time that grows by its rate each second. Every Speed
  slider drives one, so changing speed never jumps the pattern. Clocks run per controller: they
  are not kept in step by the UDP clock sync.

A changed program replaces the old one in the main loop (`{"ls":{"reload":true}}`), which keeps
playing until then.

Limits: 24 controls and 16 frame values (Clocks, Sounds, Triggers) per graph; the controller keeps
8 programs in RAM.

## Not built yet

Movers (LFO, sound, trigger or pad on any slider), pinning sliders to Play, opening a stack in
the node editor, copying a stack to another layer.

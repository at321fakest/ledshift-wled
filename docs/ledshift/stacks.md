# Layers as steps

Every layer on the Layers tab is a list of steps, shown as rows that fold: one layer and one step
are open at a time. In the code a layer's steps are a *stack*.

## Steps

Hold a step, then drag it to another place (`holdMove()` in `home.htm`); the step below or above it makes room. Brightness steps stay above
Color steps, so each moves among its own kind. An unfolded step also has Earlier and Later.

Steps run top to bottom (`wled00/data/lsmap/lsstack.js`).

| Step | Kind | Sliders (live) | Dropdowns (rebuild) |
|---|---|---|---|
| Effect | a WLED effect, one per layer, first | the effect's own settings | |
| Group | value and Color steps combined into one | those of its steps | |
| Ramp | value | Repeat, Speed; with Noise displace: Displace, Noise scale, Noise speed | Ends: Repeat / Mirror, Noise displace |
| Noise | value | Scale, Speed | Detail |
| Solid | value | Value | |
| Strobe | value, the same for every LED | Frequency, Attack, Hold, Decay, Random, Noise, Lowest | |
| Sound | value | Gain, Fall | Band |
| Node | your own node graph: value or colors | its Control nodes | Map as: Line / Circle |
| Level | changes the value | Contrast, Offset | Invert |
| Color | value → color; a second one mixes in | Repeat, Offset, Speed, Scale (Noise), Amount (when it mixes) | Mode, Ends: Repeat / Mirror, Detail (Noise) |
| Trail | previous frame, one per stack, last | Length, Drift | Blend |

A second value step joins the value so far by its "Blend with above" dropdown (Multiply, Add, Lighten,
Replace, Overlay). Without a Color step the stack is gray.

**Color** draws the layer's gradient (the segment palette, `pal` -1) or one of its own (`pal` = WLED
palette id, `pn` = its name, used to find it on other controllers). A second Color blends its
gradient into the colors above it: Mix, Multiply, Add, Lighten or Overlay, by Amount. The brightness
of the value steps is kept. A program can blend four fixed gradients besides the layer's. A single
Color is drawn by the controller's own palette code (`OP_OUT_PAL`); blended ones are read as red,
green and blue (`OP_GRAD`, the **Gradient channels** node). `/json/info` has `ls.mix` on firmware
that can do this.

The Mode of a Color step says where on the gradient each LED reads its color: **Ramp** lays the
gradient along the LEDs, **From brightness** uses the value so far, **Noise** uses drifting noise
(patches of the gradient's colors), **Solid** gives every LED the same color, moving through the
gradient at Speed. In all but From brightness the value so far still dims the color. Choosing Noise
or Solid sets a Speed when it was 0, and Solid turns Ends to Mirror so it does not jump from the last
color to the first.

Every slider shows its value in a number box that can be typed in (`numBox` in `home.htm`). A step
keeps the typed number as it is, within the slider's range; dragging the slider gives rounded
values. A redraw of the page waits until the typing is done.

**Strobe** flashes Frequency times a second. Attack, Hold and Decay are shares of one beat; when they
add up to more than a beat they are squeezed to fit. A flash stays on for at least 0.03 s, so frames
do not miss it. Random gives each flash its own brightness and start, Noise fades from flashes to
smooth noise at the same pace, and Lowest is the brightness between flashes. Frequency can be shown in
BPM (`s.bpm`; Pulse does), and **Tap the beat** sets it by tapping: each tap also starts the beat at
that moment (`{"ls":{"beat":[slot, frame value]}}`). Strobe, Pulse, Breathe,
Flicker and Noise are buttons that only set these sliders (`STROBES`).

A Ramp has a curve (`curve`: up to 8 points `[position, brightness]`, `s.join`: straight, smooth or
steps between them), drawn in the ramp editor. It is built into the program, so the lights follow
when the finger lifts, not during the drag.

**Noise displace** (`s.disp`), a switch of the Ramp step and of a Color step in Ramp mode, lets drifting noise
push each LED's place on the ramp by up to Displace (`dAmt`, a share of the layer's length). The noise is read
around a circle, so both ends of a layer move alike and a closed ring has no seam. While it is off the program
is the same as without it. In the node editor the **Noise displace** node does this for any x and y.

Overlay darkens where the picture below is dark and brightens where it is bright. In "Blend with
above" the steps above are the picture; in Trail it is the new frame, with the previous one laid
over it by Length.

**Group**: Combine… puts neighboring value and Color steps into one named step. With a Color inside,
the group brings its own colors (its gradient is fixed when it is made), so two groups with different
gradients can be blended; over other colors it starts as Lighten. They are worked out on their
own first and the result blends in as one, so the picture can change when the first of them is not
the first step of the layer. Groups can hold groups (3 deep). "Save" keeps a copy
in `/lsblocks.json` (`{blocks: [{n, step}]}`) on every controller that is online; layers get their
own copy, so later changes to one do not reach the others.

**Node**: a step made in the node editor (Add step, *Build with nodes*, or a copy of a node effect with
*From a node effect*). `step.graph` holds its `{nodes, links}`, and `build()` copies them into the layer's
graph (`embed` in `lsstack.js`), so the controller needs no newer firmware. It blends in like a Group.
A number into Pixel out makes it a brightness that a Color step can color; a color makes it bring its
own colors, as red, green and blue. **Map as** says where Position (and every x, y or i that reads the
LED's position) is: *Line* is x along the layer with y 0; *Circle* puts the LEDs on a circle, LED 0 at the
top, then clockwise, so a closed ring has no seam. Index still runs along the layer. A layer that the
preview draws as a ring starts as a Circle. **Control** nodes are its sliders, with their name and ends;
they can have drivers and be mapped in Play. **Layer below** is what the steps above made. Feedback and
Color below do not work inside a step. *Edit nodes* opens it again (`ls-nodestep` in localStorage
carries it there and back); *Save* keeps it with the saved groups. A fixed gradient is kept by palette
id, so on another controller it is the gradient with the same id there.

**Effect**: with other steps, the layer is two segments on the same LEDs. The lower one plays the
effect with brightness 1. The upper one plays the graph and covers it; it is marked
`LSUI.STEPS` (`bm` 0, `o3` true, `si` 3) and counts as part of the layer everywhere
(`LSUI.isMask`); its brightness is the layer's opacity. The graph reads the effect's frame through
`Segment::drawnPixel()`: `OP_SRC` is the brightness of the LED below, `OP_OUT_SRC` its color at
another brightness. Segments are drawn in order, so it is this frame's picture. As nodes these are
**Layer below** and **Color below**. Without a Color step the effect keeps its own colors.
`/json/info` has `ls.below` on firmware that can do this.

## Looks: saving a layer, a controller or everything

**Save** and the list of looks ask for one of three kinds:

- **Layer**: what one layer plays, for any layer (`"lsp": ["lfx"]`; also **Layer looks** in an unfolded layer).
- **Controller**: all layers of one controller with its sequences.
- **Global**: the same for all linked controllers, a Controller look on each with the same `lsa` (home.md).

The bar at the top of Layers shows the look the controller plays and whether it was changed since it
was saved. A look is a WLED preset (`"lsp": ["look"]`) with every layer (bounds, name, brightness,
effect, gradient, steps) and the brightness of the controller, so schedules, Play buttons and WLED
can play it too. `lsv` in it is the picture: `[LEDs, palette id]` per layer.

A preset names the slot of a layer's program, not the steps themselves. So a slot that a preset uses
is never written: the first change after saving moves the layer to a free slot (`writeStack` in
`home.htm`). The clocks go on, because the controller only starts them over when the frame program
differs. A replaced or deleted look leaves its slots free for the next layers.

Slots 1 to 31 are custom 3 of the LEDshift Graph effect; option 1 adds 32 and option 2 adds 64, so
there are 127 (`ls.slots` in `/json/info`). The node editor uses 1 to 31. In practice the file
system fills first.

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

Limits: 640 numbers of program, 32 controls and 16 frame values (Clocks, Sounds, Triggers) per graph; the controller keeps
8 programs in RAM.

## Not built yet

Opening a whole layer in the node editor.

## Drivers: what moves a slider

The wave button at the end of a slider opens what can move it instead of the finger. The control
then runs between From and To (`step.d = {control: {t, lo, hi, p, s}}`, `DRIVERS` in lsstack.js):

| Driver | Settings |
|---|---|
| Continuous | Rate, at the end: Start over / Go back |
| LFO | Wave (Sine, Triangle, Saw up, Saw down, Square, Bell, Random), Rate, Phase |
| Noise | Rate, Detail |
| Audio | Band, Gain, Fall |
| Trigger | Fires on Beat (Rate), Sound (Band, Threshold, Gain) or Button; Attack, Hold, Decay |

Names and choices follow the modifiers of Auragen. A Rate is per second or in BPM and can be tapped
(`ls.beat` restarts the driver's clock). The driver is built into the layer's graph from ordinary
nodes, so it runs on the controller without the phone and needs no newer firmware than the steps
themselves. Its settings are live controls; its dropdowns rebuild the program. A program has 32 live
controls and a driver takes 3 to 7 of them, so a layer has room for a handful. The Button of a Trigger
is a live control too (`gate`: 1 while held).

The Opacity of a layer can be driven when the layer is made of steps: `stack.out` holds that driver,
and it dims the finished color. The Opacity slider stays the top end.

The line in an open driver is the driver's own program run on the phone. It shows shape and pace, not
the exact moment on the lights.

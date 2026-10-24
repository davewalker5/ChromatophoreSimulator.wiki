Dynamic displays keep changing the cells' targets over time. The visible pattern comes from the existing cells expanding and contracting to follow those instructions. Both Chromatophore View and Skin View show the same ongoing movement.

## Controls

| Display or action | Key   | What it does                                                  |
| ----------------- | ----- | ------------------------------------------------------------- |
| Travelling wave   | W     | Moves one soft band across the field                          |
| Radial pulse      | P     | Sends an expanding ring out from the centre                   |
| Flash             | F     | Alternates all targets between expanded and contracted        |
| Moving bands      | N     | Moves repeating bands across the field                        |
| Local excitation  | L     | Spreads activation from a central cell through its neighbours |
| Changing mottle   | T     | Continually selects fresh random mottles                      |
| Display speed     | 4     | Cycles through 0.5×, 1×, 2× and 4×                            |
| Hold              | Space | Stops the display and holds current cell sizes                |

Selecting a display starts its sequence again at 1× speed, while preserving the cells' current sizes and pigments. Selecting a static pattern, Expand, Contract or Randomise stops the dynamic display. Switching views keeps it running.

Hold is a stop-and-hold action rather than a resumable pause. Selecting a display afterwards begins a new sequence.

## Travelling wave

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/travelling-wave.gif" alt="Travelling Wave" width="600">

A single band moves from left to right. Cells at its centre are asked to expand fully, while cells towards either edge receive progressively smaller targets. Cells outside the band are asked to contract.

The band begins outside the left edge and finishes outside the right edge before repeating. Its soft edges make cells grow and shrink gradually as it passes. At 1× speed, one crossing takes 16 seconds.

## Radial pulse

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/radial-pulse.gif" alt="Radial Pulse" width="600">

An expanding ring travels outwards from the geometric centre. Cells on the ring receive the strongest targets; those inside or outside it receive smaller targets according to their distance from the ring.

As the ring moves on, cells behind it contract. This produces an outward pulse rather than a permanently expanding filled circle. It repeats every 16 seconds at 1× speed, with an interval after the ring has left the field.

## Flash

All cells are asked to expand for two seconds and contract for two seconds, repeating every four seconds at 1× speed.

Those instructions change immediately, but the organs still need time to respond. At the current default Natural timing and 4/s base rates, a typical organ gets very close to its new target well within each two-second phase. Reduce the response rates or increase the delay to see how a flash can become less complete or lag behind the signal.

## Moving bands

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/moving-bands.gif" alt="Moving Bands" width="600">

Two repeating bands span the field, with a smooth change between strong and weak expansion. The whole arrangement moves to the right.

After moving half the field width, each band occupies the previous band's position and the pattern repeats. This takes 16 seconds at 1× speed. Unlike Travelling Wave, the display has repeating bands rather than one isolated band crossing the field.

## Local excitation

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/local-excitation.gif" alt="Local Excitation" width="600">

The signal begins at one central cell, then passes to its immediate neighbours above, below, left and right. Those neighbours pass it onwards in the same way.

At 1× speed, each neighbour-to-neighbour step takes 0.12 seconds. A cell is asked to expand for four seconds after the signal reaches it, then to contract. Because diagonal movement is not allowed, the spreading front has a diamond shape.

The simulator calculates the earliest arrival at every cell when the display is created. It reuses those arrival times to drive repeated activations. This is a simple model of a spreading signal; the cells' actual sizes do not feed back into its travel time.

A new sequence begins two seconds after the final cell's expansion instruction ends. Actual contraction may take longer if response rates are slow. On even-sized fields, the starting cell is the lower/right member of the central group.

## Changing mottle

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/changing-mottle.gif" alt="Changing Mottle" width="600">

A new Random Mottle target is selected every six seconds at 1× speed. Each target consists of broad random patches formed by blending nearby random samples, just like the [static Random Mottle](Patterns) pattern.

Targets stay fixed between changes. The cells move towards them using the current response rates, then turn towards the next arrangement when it arrives. The display does not replace the field with a sequence of finished images.

At 2× speed, new targets arrive every three seconds; at 0.5×, every twelve seconds. Faster changes may arrive before cells finish their previous movement. Selecting T again starts a fresh random sequence. M selects only one static mottle.

## Display speed versus response speed

Display speed controls how quickly instructions change or travel. Expansion and contraction rates control how quickly cells follow those instructions. They are separate controls.

A fast display with slow cells produces lag, softer shapes or incomplete movement. A slower display gives the cells more time to approach each requested size. Changing display speed preserves the current position in the sequence rather than jumping back to its beginning.

All timings on this page are measured in simulation time. When the application is interrupted for a long time, it limits the next update so the display does not jump ahead by the entire interruption.

## Response delay during a dynamic display

Response delay makes cells follow an earlier point in the signal. For example, a half-second delay means following what the display was requesting half a simulation second ago.

When a display starts, the cells hold their starting sizes until that initial delay expires. Afterwards, they follow the delayed targets. The simulator remembers speed changes so the earlier signal remains correct even after speed adjustments.

This avoids restarting a waiting period every time a moving target changes. Adjusting the delay during a display changes the historical point being followed; current cell sizes still move gradually towards the resulting targets.
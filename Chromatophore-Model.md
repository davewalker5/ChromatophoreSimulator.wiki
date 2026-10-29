The simulator represents a small patch of cephalopod-inspired skin containing thousands of **chromatophores**: pigment organs whose visible area can expand or contract. Each organ keeps the same position and pigment, but its size changes in response to instructions. The combined activity of the organs creates patterns across the patch.

This page explains how the model works, what the two views show, and which aspects of real cephalopod skin it simplifies.

## The field and its cells

The default simulated patch contains **2,500 chromatophores**. To organise them, the simulator divides the patch conceptually into **50 rows and 50 columns**, making a grid of 2,500 locations. Each location corresponds to one chromatophore and gives the simulator a straightforward way to decide which organ should receive which instruction.

For example, a horizontal-band pattern can ask the organs in certain rows to expand and those in the intervening rows to contract. A spot pattern can ask the organs near a particular grid location to expand. A spreading signal can travel from one grid location to its neighbours. **The grid is a map for assigning instructions, not a set of lines drawn on the skin.**

The visible organs are not placed at perfectly regular intervals. Each centre is shifted slightly away from its grid location, and each organ has its own maximum size. These differences are chosen when the field is created, within limits that keep fully expanded organs inside the patch and prevent them from overlapping. Thus, the simulator can use simple, orderly rules to generate patterns while displaying a more irregular arrangement of pigment organs.

Every chromatophore belongs to one of four pigment groups: **Yellow, Red, Brown or Black**. The Black group appears as very dark brown. The pigments are distributed across the patch rather than arranged in repeating stripes or squares; the default field contains **625 organs of each group**.

An organ's position, pigment and maximum size remain fixed. Selecting another pattern does not rearrange the organs: it changes the sizes they are asked to reach. The arrangement is also reproducible, so the same initial layout can be compared across patterns and between the desktop and browser versions.

This is an illustrative arrangement, not a measured map of chromatophores in a real cuttlefish.

## Current expansion and target expansion

Each organ has an **expansion value** between 0 and 1:

| Expansion | Meaning                                    |
| --------- | ------------------------------------------ |
| 0.0       | Fully contracted                           |
| 0.5       | Halfway through the available radius range |
| 1.0       | Fully expanded                             |

The simulator keeps two values for each organ:

- **Current expansion** describes its size at this moment.
- **Target expansion** describes the size it has been instructed to reach.

When a pattern is selected, the simulator calculates a target for every location in the logical grid and passes that target to its corresponding organ. The organs then move towards their targets at the configured rates. The new pattern therefore appears through the movement of the existing organs, rather than through an instantaneous replacement of one image with another.

Expansion changes an organ's visible **radius**. Its area changes more rapidly: doubling a circle's radius makes its area four times as large. In Chromatophore View, fully contracted organs are shown as tiny dots so their positions remain visible.

## Pigment-group levels

The four pigment groups each have an adjustable **target-strength level**, from 0% to 100%. These levels modify the instructions produced by a pattern or moving display.

For example, suppose a pattern asks a Brown organ to expand fully. If the Brown level is 50%, its target becomes half expansion instead. A Brown level of 0% requests contraction, while 100% leaves the original target unchanged. This applies to all organs of that pigment group without changing their pigment, positions or maximum sizes.

The other groups can have different levels. Reducing Brown and Black while retaining Yellow and Red, for example, changes the balance of visible colours even when the underlying pattern remains the same. The levels also work during dynamic displays, allowing the colour balance to be adjusted while a pattern moves.

All four groups begin at 100%. Resetting the levels restores the original pattern strengths; it does not force every organ to expand fully.

## Response timing and rates

Chromatophores do not leap instantly to a new size. Each one moves from its current expansion towards its target, and expansion and contraction can be given different rates.

Both applications start in **Natural timing**. In this mode, an organ moves towards a new target quickly at first and then settles more gently as it approaches it. At the default rates of **4/s**, a typical organ completes about **99% of a target change in 250 milliseconds**, before settling the remaining small amount.

Nearby organs of the same pigment have small, consistent differences in response rate. This means their movements are loosely coordinated without being perfectly synchronised. Those differences are part of the organ's fixed response characteristics, rather than new random delays generated during each frame.

**Uniform timing** provides a comparison. It moves organs at a constant rate, without local variation. At 4/s, moving through the full expansion range takes 250 milliseconds in Uniform mode. In Natural mode, that time instead describes the approximate 99% response. Lowering the chosen rate slows either mode.

Use **9** to switch timing mode. Switching modes preserves the current organ sizes, targets and pending delays, and does not restart a running display. Neither mode allows an organ to move beyond its target.

The response curves and local coordination are biologically inspired approximations, not measurements of particular cuttlefish muscles or nerve connections.

## Response delay

Response delay controls how long a new instruction takes to influence the visible field.

For a **static pattern**, a changed target begins a waiting period. The organ keeps its current size until that delay has elapsed, then starts moving towards the new target. Repeating an unchanged target does not restart the wait.

For a **dynamic display**, such as a travelling wave, the instructions change continuously. Starting a fresh wait after every tiny change could prevent the organs from responding at all. Instead, the display follows an earlier point in the moving signal. With a delay of 0.5 seconds, for instance, an organ responds to the instruction the display was giving half a simulation second earlier.

This makes **display speed**, **organ response speed** and **response delay** three separate things to explore. The available delays are 0, 0.25, 0.5, 1 and 2 seconds; the default is zero. See [Dynamic Displays](Dynamic-Displays) for examples.

## Two views of the same state

The simulator offers two ways to see the **same organs at the same moment**. Switching views changes how they are drawn, not their positions, sizes, instructions or timing.

### Chromatophore View

**Chromatophore View** draws each organ separately as a coloured disc. It is the easiest way to inspect the pigment distribution and watch individual organs expand and contract. Tiny dots show the locations of contracted organs.

### Skin View

**Skin View** asks what the combined organs might look like as a continuous patch of skin. It considers not only the pigment colours and the area they cover, but also light returned from structures beneath them.

The skin is represented with a pale backing inspired by **leucophores**, which scatter light, and a blue-green reflective contribution inspired by **iridophores**, which produce structural colour. In real cephalopods, these structures interact with the pigment organs above them; in the simulator, their combined appearance is represented by a simplified optical calculation.

The pigment organs are not treated as completely opaque. Some light from beneath a pigment organ can pass through its pigment and return to the viewer, with different colours reduced by different amounts. Yellow and Red allow more warm-coloured light through, while Brown and Black reduce the underlying reflection much more strongly. As the organs expand or contract, the proportion of the backing seen directly or through pigment changes.

The viewer combines these contributions across neighbouring organs, taking account of their actual positions and sizes. It then presents the result as a smooth surface rather than a collection of separate discs. That smoothing is a display technique, not a claim that real skin is blurred.

### Viewing and lighting angles

In Skin View, the **camera angle** represents the direction from which the patch is observed, and the **light angle** represents the direction from which it is illuminated. Both are measured relative to a line pointing straight out from the flat patch: **0° means straight on**, while positive and negative angles point to opposite sides.

Different regions of the reflective layer respond differently to those directions. Changing the angles can make the reflection stronger or weaker in different places and can shift its illustrative blue-green colour towards blue or violet. Pigment still filters the reflected light above it.

The patch itself does not rotate or bend, and changing these angles does not move or resize any chromatophore. Try using **Hold** to freeze the organ sizes and then adjusting the angles: the skin's appearance can change even though its pigment organs remain exactly as they were.

These optical effects are intended to illustrate interactions between pigment and structural reflection, not to reproduce measured cuttlefish reflectance spectra.

## Time and limitations

Movement is based on **simulation time**, rather than simply counting displayed frames. The applications limit how much time a single frame can advance, so returning after an interruption does not cause an entire transition to be skipped.

The model focuses on the visible effects of pigment expansion and contraction. It does not simulate the full mechanics of the muscles around chromatophores, fatigue, tissue damage, detailed nervous-system control or changes in pigment thickness. Its local timing groups are illustrative, not a reconstruction of anatomical motor units.

Likewise, Skin View is not a calibrated optical model of *Sepia officinalis*. It does not calculate the complete spectrum of light, polarisation, water-column filtering or three-dimensional skin relief. The patch remains flat, and raised structures such as papillae are not represented.

These limits are deliberate: the model is designed to make it possible to explore **what the pattern asks for, how the organs respond, and how their combined state becomes a visible surface**. Technical implementation details are documented in [Architecture](Architecture).

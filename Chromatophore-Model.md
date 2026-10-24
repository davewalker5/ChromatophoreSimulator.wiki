The simulator treats a chromatophore as a small pigment organ with a fixed position and colour, but a changing visible size. Thousands of these organs form the simulated skin. This page describes their shared behaviour, independently of any particular pattern.

## The field and its cells

The default field contains **2,500 chromatophores**, organised around a logical grid of 50 rows and 50 columns. Each cell has its own current size and target size. Giving many cells the same target does not make them behave as one object: they remain independently updated organs.

The grid organises pattern instructions, but it is not a perfectly regular arrangement of visible discs. Each chromatophore is placed a little away from its nominal grid position and has its own maximum size. The layout is chosen reproducibly when the field is created and is constrained so fully expanded organs stay within the patch and do not overlap.

Yellow, red, brown and black pigment identities are mixed across this layout, with **625 organs of each type** in the default field. Neither the positions nor the pigments change when you select another pattern, alter pigment levels, run a display or switch views. What changes is the area each organ exposes.

This gives the patch a less mechanical appearance while retaining the simple underlying grid needed to describe patterns and spreading signals. The distribution is illustrative, not a measured map of cuttlefish chromatophores.

## Current expansion and target expansion

Expansion is a number between 0 and 1:

| Expansion | Meaning |
| --- | --- |
| 0.0 | Fully contracted |
| 0.5 | Halfway through the available radius range |
| 1.0 | Fully expanded |

**Current expansion** is the cell's size now. **Target expansion** is the size it is trying to reach. A new instruction changes the target without immediately changing the current size.

The visible disc radius grows steadily with expansion. Its area does not grow at the same rate: doubling a circle's radius gives four times its area. A contracted cell retains a tiny dot in the detailed view so that its position remains visible.

## Response timing and rates

Chromatophores do not normally leap instantaneously to a requested size. The simulator distinguishes the **target** (where an organ is trying to get to) from its **current expansion** (where it has actually got to). Expansion and contraction can have different rates.

Both applications begin with **Natural timing**. An organ moves quickly at first, then settles smoothly towards its target. At the default rates of **4/s**, a typical organ completes approximately **99% of a change in 250 milliseconds**. Small, consistent timing differences between nearby groups of the same pigment make the response less perfectly synchronised. These differences remain fixed: the organs do not acquire fresh random delays with each frame.

Switching to **Uniform timing** (key **9**) restores constant-rate movement without those local differences. At 4/s, an organ moving from fully contracted to fully expanded takes 250 milliseconds in Uniform mode; in Natural mode, 250 milliseconds is the *approximate 99% response time*, followed by a small final settling movement. Reducing the selected rate slows either mode.

Neither mode overshoots the target. Switching between them does not reset the organs, their targets, pending delays or a running display. The local coordination and response curves are biologically inspired choices, not measurements of individual muscles or nerve connections.

## Response delay

For a fixed target, response delay is a waiting period before movement begins. The cell holds its current size during that wait.

A changed target starts a new countdown. Repeating the same target does not restart it. If the requested target already equals the current size, there is no movement to wait for. Changing the delay setting affects later target changes rather than rewriting countdowns already underway.

When the wait ends partway through an update, the remaining time is available for movement. For example, an update lasting 0.1 seconds with 0.04 seconds of waiting left allows 0.06 seconds of movement.

For continuously changing signals, delay instead means following an earlier point in the signal's history. This prevents a fresh countdown on every update from keeping the cell waiting indefinitely. See [Dynamic Displays](Dynamic-Displays) for that timing behaviour.

The default delay is zero. The interface offers 0, 0.25, 0.5, 1 and 2 seconds.

## Two views of the same state

**Chromatophore View** shows the pigment organs as separate coloured discs. It makes it easy to see which pigment each organ contains and how its visible size changes. Small dots show where contracted organs are located.

**Skin View** uses those same organs and their actual sizes to estimate a continuous-looking surface. Beneath them is a pale backing, representing some of the contribution of **leucophores**, together with a reflective layer inspired by **iridophores**. The reflection is distributed across the patch rather than confined to a few isolated spots.

The pigment is not treated as completely opaque. Some light from the reflective layer can pass through it and return, changing colour along the way. Yellow and red pigments allow more of the warmer colours through; the darker pigments suppress more of the reflection. As the organs expand, they cover more of the backing, so the skin's appearance changes through both coverage and filtering.

The viewer combines contributions from neighbouring organs, allowing for differences in their positions and sizes, then smooths the result to make the wider pattern visible. This is a rendering technique, not a claim that the skin itself is blurred.

The direction of the **camera** and the **light** also affects the reflective layer. Some regions become more prominent than others, and the reflected blue-green hue can move towards blue or violet. These angles affect the appearance of the reflection only: they do not rotate the patch, illuminate the pale backing differently or alter the organs. At 0°/0°, the reflection has a restrained, broadly distributed sheen.

Both views therefore represent **one simulation state**, not separate populations of chromatophores. Switching views leaves organ sizes, targets and timing unchanged. The colours, light filtering and angular effects are illustrative approximations rather than a calibrated spectral model.

## Time and limitations

The organs respond in **simulation time**. To avoid jumping over a transition when the application has been interrupted, a single display frame can advance the simulation by only a limited amount.

The model concentrates on changes in visible pigment area. It does not simulate the full mechanics of radial muscles, fatigue, damage, changing pigment thickness or the nervous system. Natural timing introduces small, fixed differences in response between local groups but does not reconstruct anatomical motor units.

Likewise, Skin View offers a plausible *illustration* of pigment filtering and structural reflection, not a physically measured model of *Sepia officinalis* skin. The patch stays flat; there is no three-dimensional surface relief, full spectrum of light, polarisation or water-column filtering. More detailed implementation choices are documented in [Architecture](Architecture).
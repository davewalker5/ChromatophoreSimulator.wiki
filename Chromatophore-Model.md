The simulator treats a chromatophore as a small pigment organ with a fixed position and colour, but a changing visible size. Thousands of these organs form the simulated skin. This page describes their shared behaviour, independently of any particular pattern.

## The field and its cells

The default field has 50 rows and 50 columns. Each of its 2,500 cells has an independent current size and target size. Giving several cells the same instruction does not merge them into a single object: each continues to update its own state.

Four pigment classes repeat across the field:

```text
Yellow  Red    Yellow  Red    ...
Brown   Black  Brown   Black  ...
Yellow  Red    Yellow  Red    ...
```

There are 625 cells of each class in the default field. The colours occupy alternating positions rather than overlapping layers. Pigment identity stays unchanged during movement, and the palette is chosen for clarity rather than exact biological accuracy.

## Current expansion and target expansion

Expansion is a number between 0 and 1:

| Expansion | Meaning |
| --- | --- |
| 0.0 | Fully contracted |
| 0.5 | Halfway through the available radius range |
| 1.0 | Fully expanded |

**Current expansion** is the cell's size now. **Target expansion** is the size it is trying to reach. A new instruction changes the target without immediately changing the current size.

The visible disc radius grows steadily with expansion. Its area does not grow at the same rate: doubling a circle's radius gives four times its area. A contracted cell retains a tiny dot in the detailed view so that its position remains visible.

## Expansion and contraction rates

Separate rates govern growth and shrinkage. Both default to **0.25 expansion units per second**.

For example, at 0.25/s, moving from 0 to 1 takes four seconds. Moving from 0.2 to 0.8 takes 2.4 seconds because the change required is only 0.6. These times exclude any response delay.

Each update allows a small change based on the elapsed time. If that change would pass the target, the cell stops exactly at the target instead. This avoids overshoot. Changing a rate affects subsequent movement immediately.

The interface offers 0.25, 0.5, 1, 2 and 4 units per second, independently for expansion and contraction.

## Response delay

For a fixed target, response delay is a waiting period before movement begins. The cell holds its current size during that wait.

A changed target starts a new countdown. Repeating the same target does not restart it. If the requested target already equals the current size, there is no movement to wait for. Changing the delay setting affects later target changes rather than rewriting countdowns already underway.

When the wait ends partway through an update, the remaining time is available for movement. For example, an update lasting 0.1 seconds with 0.04 seconds of waiting left allows 0.06 seconds of movement.

For continuously changing signals, delay instead means following an earlier point in the signal's history. This prevents a fresh countdown on every update from keeping the cell waiting indefinitely. See [Dynamic Displays](Dynamic-Displays) for that timing behaviour.

The default delay is zero. The interface offers 0, 0.25, 0.5, 1 and 2 seconds.

## Two views of the same state

Chromatophore View draws the cells separately. It is useful for inspecting pigment classes, current sizes and transitions.

Skin View estimates how much of each cell's allotted space is covered by pigment, mixes that contribution with the uncovered pale skin, and averages neighbouring groups of up to four cells. It then enlarges and blends those samples to show a continuous surface.

For the default field, 25 × 25 colour samples fill the 550 × 550 pixel area occupied by the cells. The wider panel's pale side margins are unchanged. A fixed contrast boost makes pigment differences easier to see. Coverage is calculated from cell sizes directly to avoid sampling artefacts from shrinking the disc image.

Switching views does not change cell state, response settings or pending movement. The skin rendering is an approximation of combined appearance, not a biological model of light passing through skin.

## Time and limitations

Movement uses simulation time. The application limits how much time a single frame can advance, so returning after a long interruption produces a small step rather than skipping the whole transition.

Cells currently have no fatigue, damage, muscle mechanics or individual response-rate variation. The field shares one pair of response rates, but every cell retains its own size, target and delay countdown.

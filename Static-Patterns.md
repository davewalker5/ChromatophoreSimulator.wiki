A static pattern supplies one target expansion for every cell. The cells then move towards those targets using the current expansion rate, contraction rate and response delay. Once reached, the arrangement stays in place until another command is selected.

The simulator keeps the same population throughout a transition. Cells do not move around or change pigment; their visible sizes change to form the new pattern. Selecting a static pattern stops a running dynamic display.

## Pattern controls

| Pattern          | Key |
| ---------------- | --- |
| Uniform          | U   |
| Checkerboard     | B   |
| Horizontal bands | H   |
| Vertical bands   | V   |
| Spots            | S   |
| Random mottle    | M   |
| Radial gradient  | G   |

The target label identifies the selected arrangement even while the cells are still moving towards it. Pattern sizes are currently fixed rather than adjustable through the interface.

## Uniform

Every cell receives a target of 0.5 before any pigment-group adjustment. With all pigment levels at 100%, the organs eventually reach the same **relative expansion**, producing a broadly even field despite their different maximum sizes.

Uniform does not mean a single colour or identical-looking discs: each pigment keeps its identity and each organ keeps its own maximum size and slightly irregular position. Skin View blends their contributions into a more continuous surface. Pigment-group levels can also make the four groups respond differently to the same Uniform pattern.

Use **E** or **C** for fully expanded or fully contracted uniform fields instead.

## Checkerboard

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/chromatophore/checkerboard.png" alt="Checkerboard Pattern" width="600">

The field is divided into blocks six cells wide and six cells high. One block is fully expanded, its neighbours are contracted, and this alternation continues in both directions.

Changing to the next block in either direction reverses the requested state, forming a checkerboard. The upper-left block is expanded. Blocks at the field's edges may be incomplete where the dimensions are not multiples of six.

## Horizontal bands

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/skin/horizontal-bands.png" alt="Horizontal Bands" width="600">

Rows are grouped into bands six cells high. The first band expands, the next contracts, and the sequence repeats down the field.

Every cell along a row receives the same target, so the bands run horizontally across the full width.

## Vertical bands

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/skin/vertical-bands.png" alt="Vertical Bands" width="600">

Columns are grouped into bands six cells wide. The first band expands, the next contracts, and the sequence repeats across the field.

Every cell down a column receives the same target. This gives the same alternating arrangement as Horizontal Bands, turned through a right angle.

## Spots

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/chromatophore/spots.png" alt="Spots Pattern" width="600">

Regularly spaced circles of expansion appear against a contracted background. Each circle has a radius of 3.5 cell spacings, with centres 12 cell spacings apart horizontally and vertically.

For each cell, the simulator checks whether its position lies inside one of these circles. Inside cells receive full expansion; outside cells receive full contraction. The rounded shapes emerge from many cells rather than being drawn as separate spot images.

## Random mottle

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/skin/random-mottle.png" alt="Random Mottled Pattern" width="600">

The simulator first chooses random expansion levels at widely spaced sample positions, six cell spacings apart. It then fills the gaps by gradually blending between nearby samples.

Cells close together share those surrounding samples, so their targets tend to be similar. This forms broad, irregular patches instead of unrelated speckles. Each press of **M** generates a new arrangement, which remains fixed once the cells reach it.

This differs from **Randomise [R]**, which chooses a separate random target for every cell without relating it to neighbouring targets. For an automatically changing sequence of mottles, use **Changing mottle [T]** under [Dynamic Displays](Dynamic-Displays).

## Radial gradient

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/skin/radial-gradient.png" alt="Radial Gradient" width="600">

Cells nearest the geometric centre receive the strongest expansion targets. Targets decrease steadily with distance from that centre, reaching zero at the corners.

This creates a gradual change rather than a hard boundary. The sides' midpoints are closer to the centre than the corners, so they retain some expansion. On an even-sized field, the exact centre lies between cells; the nearest cells are therefore just below full expansion. A single-cell field is treated as fully expanded.

## Comparing patterns

Try setting both response rates to 0.5/s, then switching between Checkerboard, Spots and Radial Gradient. Cells whose targets increase expand, while those whose targets decrease contract. Press **Tab** during the transition to compare the mechanism with its overall skin appearance.

Re-selecting an unchanged fixed pattern does not restart its cells' delays. Random Mottle is different because each selection generates fresh targets.
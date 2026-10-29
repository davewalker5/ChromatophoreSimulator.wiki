The Chromatophore Simulator is built around a separation between **instructions**, **physical state** and **appearance**. A pattern or dynamic controller determines how far each pigment organ *should* expand. The simulation model determines how far it *has* expanded at a particular time. Finally, a renderer interprets that state, either as individual pigment organs or as a continuous-looking skin surface.

This separation is fundamental to the project. It allows the same population of chromatophores to be used for different patterns, movement behaviours and optical presentations without making the drawing code responsible for the simulation itself.

The desktop application uses Python 3.14 or later and Pygame Community Edition (`pygame-ce`, imported as `pygame`). The model and pattern generators use the Python standard library and can be exercised without opening a graphical window. The browser explorer implements the corresponding model and optical behaviour in JavaScript.

## Architectural Overview

The simulator follows this flow:

```mermaid
flowchart TD
    Input[User controls] --> App[Application and command handling]
    App --> Targets[Static pattern or dynamic controller]
    Targets --> Field[ChromatophoreField]
    App --> Field
    Field --> Cells[Chromatophore state and response]
    Cells --> Snapshot[Current expansion, pigment and geometry]
    Snapshot --> View[FieldView]
    App --> View
    View --> Detail[Chromatophore renderer]
    View --> Skin[Skin renderer]
    Skin --> Optics[Coverage and reflective backing]
    Detail --> Display[Pygame display]
    Optics --> Display
```

The diagram represents the movement of information during execution, not module imports. The field calls the appropriate target generator and advances the cells. `FieldView` selects a rendering approach and supplies view settings, but **rendering never issues targets, advances simulation time or consumes pattern randomness**.

Two independent coordinate systems are worth distinguishing at the outset:

- The **logical field** addresses chromatophores by row and column. The default 50 × 50 field therefore has 2,500 target slots. Pattern generation and dynamic neighbour relationships operate on these slots.
- The **physical layout** places one organ near each slot, with a slightly offset centre, a maximum radius and a pigment assignment. It is generated once and remains fixed as patterns and views change.

The distinction preserves simple, reproducible pattern instructions while avoiding a perfectly regular display of equally sized pigment discs.

## Source Organisation

The desktop modules are under `src/chromatophore_simulator/`. Their responsibilities fall into four groups.

| Area                | Modules                                                    | Responsibility                                                         |
| ------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| Application         | `__main__.py`, `app.py`                                    | Entry point, startup, controls, frame loop and cleanup                 |
| Simulation          | `model.py`, `patterns.py`, `dynamics.py`, `timing.py`      | Cell state, target generation, dynamic clocks and response profiles    |
| Geometry and optics | `morphology.py`, `coverage.py`, `reflection.py`            | Fixed organ layout, analytical covered area and directional reflection |
| Presentation        | `view.py`, `chromatophore_renderer.py`, `skin_renderer.py` | Interface, diagnostic discs and integrated skin appearance             |

`assets/cuttlefish.png` supplies the packaged application/header artwork. `pyproject.toml` declares dependencies, package data and development tools and exposes the `chromatophore-simulator` command, which calls `app.main()`.

This organisation supports proper separation of concerns - changing how a target is generated should not require changes to optical blending; changing how the skin is drawn should not change an organ's state or its response to a target.

## State and Ownership

### Individual Chromatophores

`Pigment` identifies the four pigment classes: Yellow, Red, Brown and Black. The model owns these identities but not their display RGB values. The palette is defined in the rendering layer, in `chromatophore_renderer.py`.

A `Chromatophore` maintains its pigment, current `expansion`, `target_expansion` and a private response-delay countdown. Expansion is normalised to the range 0–1. A new instruction is processed by `set_target()`, which validates the target and starts a delay where required. `update()` consumes any waiting time, moves towards the target using the appropriate expansion or contraction response, and prevents overshoot.

The key distinction is that **changing a target does not immediately change the visible organ**. Each cell retains its own state throughout transitions, including when many cells receive identical instructions.

`ResponseParameters` is an immutable dataclass containing the base expansion rate, contraction rate and response delay. Changing a setting replaces this value object rather than modifying its fields in place.

### The Field

`ChromatophoreField` owns the cell collection, its dimensions, response parameters, current target description and optional dynamic controller. Cells are held in row-major order: the index for `(row, column)` is `row * columns + column`. This provides a stable association between logical target slots and individual organs.

The field also owns parallel immutable data:

- `geometry`: each organ's physical centre, maximum radius ratio and pigment assignment;
- `response_profiles`: the local expansion and contraction multipliers used by Natural timing.

Geometry and timing profiles are established from a layout seed rather than being regenerated whenever a pattern changes. The default `layout_seed` is `314159` (`layoutSeed` in JavaScript), and the generation algorithm uses a matching 32-bit integer sequence in both implementations. Importantly, this does not consume the randomness used by static or dynamic patterns.

The principal field operations have distinct responsibilities:

| Operation                         | Behaviour                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------- |
| `set_targets()`                   | Validate a complete target sequence before changing cells; end dynamic control     |
| `apply_pattern()`                 | Generate and apply one static pattern                                              |
| `set_expansion()` / `randomise()` | Issue global or individual random targets; end dynamic control                     |
| `start_dynamic()`                 | Create a dynamic controller and start a new sequence from current sizes            |
| `hold()`                          | Stop dynamic control and set each target to its current size                       |
| `update()`                        | Advance static responses, or dynamic target generation and cell responses together |

Validation before mutation is important: an invalid target sequence must not leave only part of the field updated.

## Target Generation

A target is a requested expansion, not a drawing instruction. Both static and dynamic generators return values for the logical slots; neither determines the final RGB colour of a pixel.

### Static Patterns

`patterns.py` defines the seven members of `Pattern` and implements `generate_targets()`. The result is a row-major tuple of normalised values. It does not access current cell state or drawing surfaces.

Checkerboards and bands use row/column blocks; Spots uses distance from repeating centres; Radial Gradient uses distance from the geometric centre. Random Mottle begins with a coarse random field and interpolates between samples to produce spatially related targets. The caller supplies a `Random` instance, so a seed can reproduce the same mottle for testing. The other fixed patterns do not consume that generator.

### Dynamic Displays

`DynamicController` owns the selected `DynamicDisplay`, its clocks and any information needed to evaluate a signal at a given phase. Its `targets_at()` method computes targets without updating the cells.

Different displays derive their targets in different ways. Local Excitation, for instance, begins at a central logical cell and uses breadth-first traversal of its four-connected neighbours to establish earliest signal arrival times. Changing Mottle uses a sequence seed and interval index, allowing a particular mottle to be reconstructed even when response delay requires revisiting an earlier moment. Only the latest requested mottle is cached.

A dynamic display has its own notion of **display phase**, which advances according to the selected speed. The controller records speed changes and their associated phases so it can reconstruct the signal at an earlier simulation time. `advance(seconds, delay)` returns `None` before the initial history is available, then returns the targets corresponding to that delayed time.

This is why static and dynamic delays are not implemented identically:

- For a static target, a chromatophore can simply wait before moving.
- For a continuously changing target, repeatedly restarting a cell countdown would risk preventing movement altogether. The controller therefore supplies the signal as it existed `delay` seconds earlier, and the cells receive it without an additional waiting period.

Dynamic motion is integrated in fixed `DYNAMIC_STEP = 1/60` second substeps. `ChromatophoreField.update()` accumulates elapsed time, executes complete steps and carries forward the remainder. Static targets can be advanced using the elapsed time supplied to the field directly.

### Pigment-Group Control

Each field has a normalised target-strength level for each pigment class, initially 1 (100%). These levels change the **amplitude of requested expansion**, not the organ's pigment identity or the spatial arrangement of the pattern.

For static patterns, the field retains the original, unscaled targets. When applying or editing a pigment level, it multiplies those source targets by the level belonging to each cell's pigment. Retaining the source prevents repeated edits from compounding their effects. A change to one group only retargets that group and respects its configured static delay.

For dynamic displays, the current levels are applied to each newly sampled signal. Changing a level does not restart phase, speed or signal-delay history, and it does not add another response delay. `hold()` records actual current sizes as new static source values; subsequent pigment-level edits act on those held values. Resetting all levels to 1 restores the multipliers, not full expansion, and does not stop a running display.

The public levels are exposed as read-only settings in Python and immutable snapshots in JavaScript. This is independent *target-strength* control: the groups still share pattern geometry and base response rates.

## How the Organs Respond

The model offers Uniform and Natural timing. Both use the same current sizes, targets, base rates and delay settings; what differs is the rule for approaching a target.

### Uniform Timing

Uniform timing moves linearly towards the requested expansion. A base rate of 4/s allows an unconstrained change of one expansion unit in 0.25 seconds. The movement is clamped at the target, so it cannot overshoot. This mode is also the default for direct model construction, which retains the compatibility rate of 0.25/s with no delay.

### Natural Timing

Natural timing uses exponential settling: the remaining error shrinks quickly at first, then more gently as the organ approaches its target. The moving part of an update follows:

```text
remaining_error = previous_error × exp(−base_rate × local_scale × ln(100) × moving_seconds)
```

Here `moving_seconds` excludes any time consumed by the response-delay countdown. For a fixed target, this formulation integrates the response exactly regardless of how elapsed time is divided into frames. When the absolute remaining error is no greater than 0.0001 expansion units, the cell snaps to its target. Reversals and rate changes are supported without overshoot.

The `local_scale` provides controlled variation. `timing.generate_response_profiles()` assigns same-pigment organs to square regions three logical spacings wide in physical coordinates. A deterministic hash of pigment, region and layout seed produces group-specific expansion and contraction multipliers in the range 0.85–1.15. Each organ receives a smaller additional factor of 0.97–1.03. These profiles stay fixed over time; they are not frame-by-frame noise or measured anatomical motor units.

The desktop application and browser explorer explicitly start with Natural timing and base rates of 4/s, corresponding to a nominal 99% response in about 250 milliseconds, *plus* any configured delay. `ChromatophoreField.set_natural_timing()` changes the response rule without replacing targets or disturbing current expansion, pending countdowns, dynamic phase or selected rates. Uniform mode disregards the local multipliers while remaining otherwise compatible with those settings.

The 250 ms reference and local variation bounds are illustrative. The model does not resolve radial muscles, inertia, neural motor units or fatigue.

## Fixed Morphology and Area Coverage

`morphology.generate_layout()` creates organ geometry once. It keeps the association with each logical target slot while slightly displacing centres, varying maximum radii and distributing pigment identities evenly. In the default 50 × 50 population there are 625 organs of each pigment. Organ radii are constrained by the field edges and nearby organs to avoid overlap even when fully expanded.

The geometry is fixed during animation, pattern selection, Hold, pigment-level changes and view switching. A pattern therefore describes **which organs should expand**, not where organs should move.

Skin View must account for this geometry more carefully than the diagnostic disc view. `coverage.circle_rectangle_area()` evaluates the area where each circular organ intersects a rectangular skin sample, using analytical circular-arc integration and containment/intersection shortcuts. The sampling code considers organs crossing rectangle boundaries and uses the true area of partial edge samples. This avoids the inaccuracies and grids that could arise from assigning each irregular organ only to its nearest sample.

Because the non-overlapping layout has a different maximum pigment area from a regular layout of reference discs, Skin View uses a fixed morphology correction:

```text
layout_gain = organ_count × 0.45² / sum(maximum_radius_ratio²)
```

This value is calculated from the **fixed maximum radii**, never from current expansion. It therefore restores a reference coverage budget without causing the displayed colour to fluctuate as part of the calibration itself. This correction is a presentation choice, not a statement about measured chromatophore density.

## Rendering: Two Interpretations of One State

`FieldView` owns interface elements, layout, view selection and reflection settings, and coordinates two dedicated renderers. Both read the same `ChromatophoreField`; neither changes it.

### Chromatophore View: inspect the organs

`chromatophore_renderer.draw_chromatophores()` renders antialiased, opaque pigment discs. It owns the shared `PIGMENT_COLOURS` palette and the minimum radius that makes contracted organs visible. Each current expansion is converted into a radius between that minimum and the organ's own maximum:

```text
radius = minimum_radius + expansion × (maximum_radius − minimum_radius)
```

The default logical field is displayed in a centred 550 × 550 pixel square within a 700 × 550 panel. This view deliberately ignores the translucency used by Skin View: its job is to make individual organs, pigments and sizes legible.

### Skin View: Integrate Pigment and Reflected Light

`skin_renderer.draw_skin()` interprets the same organs as contributors to a surface colour. Rather than reducing a picture of individual discs, it measures their actual covered areas within sampling rectangles and combines those areas with a reflective backing.

The backing has a pale leucophore-inspired component and a spatially varying iridophore-inspired reflection. Each pigment has an illustrative effective *round-trip* RGB transmission: it describes the portion of backing light returned through the pigment, not one-way transmission. This means covered regions mix pigment colour with filtered reflection, rather than simply replacing the backing with opaque pigment.

Filtering and sample averaging take place in **linear RGB**; the result is encoded to sRGB for display. For each channel and pigment class, the conceptual mixture is:

```text
covered_light[pigment] = pigment_light × (1 − transmission)
                       + backing_light × transmission
```

The area-weighted skin sample then uses:

```text
weight[pigment] = SKIN_CONTRAST × layout_gain
                × intersected_disc_area[pigment] / sample_area

sample_light = backing_light × max(0, 1 − sum(weights))
             + sum(covered_light[pigment] × weight[pigment])
               / max(1, sum(weights))
```

The formula normalises compensated pigment weights together if their sum exceeds one. This prevents negative backing contributions and avoids making the result depend on which pigment class was processed first. The contrast factor, morphology correction and transmission values are illustrative optical and display parameters, not calibrated tissue measurements.

Both current implementations sample rectangles spanning **four logical spacings per side**, then enlarge the resulting colours smoothly. The desktop uses unsharp-mask strength **0.75** and the explorer **0.4**. Sharpening is applied after optical sampling; cross-implementation comparisons of the optical calculations therefore use the *unsharpened* sample values. Sharpening should not be mistaken for another source of pigment colour or structural reflection.

### Direction-Dependent Structural Reflection

`reflection.py` supplies the angle-dependent part of the backing. Its immutable `ReflectionSettings` contains independently adjustable camera and light angles, each finite and constrained to −60° through +60°. Both angles lie in a common plane through the normal to the flat patch: 0° is straight out from the skin and positive angles point right. `FieldView` owns these settings because they change **how state is presented**, not the state itself.

The reflective layer is represented by **49 overlapping regions on a 7 × 7 arrangement** spanning the skin. The regions have preferred reflection orientations that vary smoothly across the patch. For normalised position `(x, y)`, the illustrative preferred normal is:

```text
normal_degrees = 25 × sin(π × (x − 0.5))
                    × cos(0.6 × π × (y − 0.5))
```

Each region has a Gaussian spatial radius of 0.24. This produces a distributed reflective surface, not discrete spots with abrupt boundaries.

`reflection_responses()` computes a colour and strength response for each region once per Skin View render. It uses the mean of the view and light angles to describe the preferred orientation, and half their difference as an illustrative incidence angle:

```text
half_angle = (view_angle + light_angle) / 2
incidence  = (view_angle − light_angle) / 2
peak_nm    = 500 × sqrt(1 − (1.33 / 1.5 × sin(incidence))²)
```

Trigonometric operations use radians. A Gaussian directional response with a 16° spread and an 8% residual contribution lets differently oriented regions brighten or dim smoothly. Strength is normalised to the zero-angle reference, attenuated by the cosine of the light angle, and faded as the approximate peak moves from 400 towards 360 nm. Relative angular strength is bounded below 2.9, and the reference backing mixing fraction is 0.14.

A small illustrative sRGB ramp maps the nominal 500 nm blue-green reference towards bluer or violet colours at shorter peak wavelengths. This is a qualitative structural-colour approximation, **not** a calibrated interference spectrum or full optical model.

`iridophore_base()` combines the overlapping regions using Gaussian spatial weights normalised by their sum. That avoids excessive brightness where regions overlap, abrupt transitions between dominant regions and pale gaps near the field edges. At 0° camera / 0° light the backing has a restrained, broadly distributed reference sheen. With oblique settings, its colour and strength can change across the skin before the pigment filtering stage is applied.

The explorer adds a deliberate presentation adjustment: its `SkinRenderer.draw()` requests angular contrast **1.7** from `skinSamples()`, using:

```text
adjusted_strength = max(0, 1 + contrast × (strength − 1))
```

The default `skinSamples()` contrast of 1 retains desktop-matching optical samples. The explorer's extra angular contrast makes changes easier to perceive without changing the reference appearance at 0°/0° or the shared wavelength calculations.

Camera changes do **not** rotate or foreshorten the skin. Light changes affect the structural reflection, not the pale backing or opaque discs in Chromatophore View. Angle adjustments — including while Hold is active — preserve organ sizes, targets, timing, phase and randomness. The model does not include polarisation, full multilayer optics or measured reflector orientations.

## Application Lifecycle

`app.main()` initialises Pygame, the display, fonts and packaged icon, then creates the field and view and assigns initial random targets. The event loop separates simulation commands from purely visual changes.

Each frame follows a fixed sequence:

1. `Clock.tick()` limits the target frame rate to 60 FPS and supplies elapsed milliseconds.
2. Elapsed time is converted to seconds and capped at 0.1 seconds, avoiding an abrupt jump after a long interruption.
3. `handle_event()` processes keyboard and mouse input. Model commands pass through `apply_command()`; view selections and optical settings belong to `FieldView`.
4. `field.update()` advances the cells and, if applicable, the dynamic controller.
5. `view.draw()` reads current state and `pygame.display.flip()` presents the completed frame.

A `finally` block ensures Pygame resources are released on exit or exception. The deliberate time cap favours continuity of visible transitions rather than attempting to catch up all the time elapsed while the application was inactive.

## Testing and Extension Points

Install the development dependencies and run the desktop checks with:

```sh
python -m pip install -e ".[dev]"
pytest
ruff check .
ruff format --check src tests
```

Tests exercise state transitions, validation, rates, delays, fixed geometry, pigment assignment, target generation, dynamic phase history, local timing, area coverage and rendering. Graphical checks can use SDL's dummy display driver. Deterministic seeds make morphology, random targets and timing profiles reproducible; Python/JavaScript reference comparisons help keep the model and underlying optical calculations aligned while allowing differences in presentation sharpening and angular contrast.

When extending the simulator, the principal rule is to add behaviour at the layer that owns it:

| Change                        | Where it belongs                                                         |
| ----------------------------- | ------------------------------------------------------------------------ |
| New static pattern            | `Pattern` and `patterns.generate_targets()`, with an interface selection |
| New dynamic signal            | `DynamicDisplay` and `DynamicController`, with an interface selection    |
| New response rule             | `model.py` and, where appropriate, `timing.py`                           |
| Different organ distribution  | `morphology.py`, preserving reproducibility and geometry invariants      |
| Different area sampling       | `coverage.py` and `skin_renderer.py`                                     |
| Different pigment optics      | `skin_renderer.py` and shared rendering tests                            |
| Different reflection response | `reflection.py`, coordinated with skin rendering                         |
| New controls or presentation  | `app.py` and/or `view.py`                                                |

A new feature should have tests for its local behaviour and its interaction with the field. Where behaviour exists in both desktop and explorer, comparisons should cover the shared model or optical result **before** presentation-specific adjustments. The objective is not merely to make a new display look right, but to keep it explainable, reproducible and independent of unrelated parts of the simulation.

## Scope of the Model

The architecture distinguishes biological inspiration from the numerical choices that make a useful interactive illustration. Chromatophores are represented as fixed circular organs with changing radius, not as complete muscle structures. The timing profiles describe controlled local response variation, not a measured neural organisation. Skin View approximates layered pigment filtering and structural reflection, not spectral radiative transfer through actual cuttlefish tissue. The surface is planar, without papillae or other three-dimensional relief.

These limits are intentional boundaries of the current implementation. They allow the simulator to demonstrate how **target patterns, tissue-like responses and viewing conditions** contribute separately to the appearance of a changing skin surface, while keeping the calculations inspectable and the two implementations testable.

The program separates target generation, simulation state and rendering. Controllers specify the desired expansion of each cell. The model advances current expansion towards those targets. The view reads current state and draws it.

The application uses Python 3.14 or later and Pygame Community Edition (`pygame-ce`, imported as `pygame`). The model and target generators use the Python standard library and can run without opening a window.

## Source layout

Paths below are relative to the project root. All application modules are in `src/chromatophore_simulator/`.

| File                        | Responsibility                                                                          |
| --------------------------- | --------------------------------------------------------------------------------------- |
| `__main__.py`               | Supports `python -m chromatophore_simulator`                                            |
| `app.py`                    | Startup, event handling, command dispatch, frame loop and cleanup                       |
| `reflection.py`             | Validated camera/light settings, angular patch lobes and colour shift                   |
| `timing.py`                 | Seeded local response groups, variation bounds and settling constants                   |
| `morphology.py`             | Seeded irregular centres, size bounds and balanced pigment assignment                   |
| `coverage.py`               | Analytical circle/rectangle intersection areas                                          |
| `model.py`                  | Pigment identity, response parameters, cells and field ownership                        |
| `patterns.py`               | Static pattern enumeration and target generation                                        |
| `dynamics.py`               | Dynamic display enumeration, clocks and evolving targets                                |
| `chromatophore_renderer.py` | Diagnostic pigment discs, shared pigment palette and minimum radius                     |
| `skin_renderer.py`          | Reflective backing, pigment filtering, coverage integration, sharpening and enlargement |
| `view.py`                   | Layout, buttons, header icon, status and renderer coordination                          |
| `assets/octopus.png`        | Packaged artwork used for the application and header icons                              |

`pyproject.toml` declares dependencies, package data, development tools and the `chromatophore-simulator` entry point. That entry point calls `app.main()`.

## Data flow

```mermaid
flowchart TD
    Input[Keyboard or mouse] --> App[app.handle_event / apply_command]
    App --> Field[ChromatophoreField]
    App --> Mode[FieldView mode]
    Static[patterns.generate_targets] --> Field
    Dynamic[DynamicController.advance] --> Field
    Field --> Cells[Chromatophore.update]
    Cells --> State[Current expansion and pigment]
    State --> View[FieldView.draw]
    Mode --> View
    View --> Discs[draw_chromatophores]
    View --> Skin[draw_skin]
    Discs --> Screen[Pygame display]
    Skin --> Screen
```

The diagram shows runtime data flow, not Python import relationships. `ChromatophoreField` invokes the selected target generator. Rendering does not advance the simulation, issue targets or consume randomness.

## Model and state ownership

`Pigment` identifies yellow, red, brown and black pigment classes. RGB values live separately in the view's `PIGMENT_COLOURS` mapping.

`ResponseParameters` is an immutable dataclass containing expansion rate, contraction rate and response delay. UI adjustments replace the parameter object. Direct model defaults remain 0.25/s and zero delay for compatibility. Both app
entry points explicitly choose 4/s, zero delay and Natural timing on startup.

`Chromatophore` holds `expansion`, `target_expansion`, `pigment` and a private delay countdown. `set_target()` validates a requested target and starts its delay when appropriate. `update()` consumes waiting time, applies the direction-specific rate to the remaining time, and clamps movement to the target. Pigment identity is not changed by target commands.

`ChromatophoreField` owns a tuple of cells, field dimensions, response parameters, a target description and an optional dynamic controller. A parallel immutable `response_profiles` tuple holds local timing multipliers. Cells are stored row by row; cell `(row, column)` has index `row * columns + column`. Ordering identifies logical target slots. A parallel immutable `geometry` tuple
stores each organ's physical centre, maximum radius ratio and shuffled pigment
index. `morphology.generate_layout()` creates this geometry once, with an isolated
32-bit integer generator matching JavaScript. The optional `layout_seed` argument
(default `314159`; JavaScript `layoutSeed`) selects reproducible geometry without
consuming static or dynamic pattern randomness.

Important field methods include:

- `set_targets()`: validates a full target sequence before modifying any cells and stops a running dynamic controller.
- `apply_pattern()`: generates static targets and passes them through `set_targets()`.
- `set_expansion()` and `randomise()`: issue global or independent random targets and stop dynamic control.
- `start_dynamic()`: creates a controller, holds current sizes and starts the new sequence.
- `hold()`: removes dynamic control and sets each target to its current expansion.
- `update()`: advances static responses directly, or steps dynamic targets and cell responses together.

## Static target generation

`Pattern` names the seven static patterns. `generate_targets()` returns a row-major tuple of normalised expansion values; it has no access to cell state or drawing surfaces.

Checks and bands use block indices. Spots use distance within repeating spatial tiles. The radial gradient uses distance from the geometric centre. `_mottle_targets()` creates a coarse random sample grid and uses bilinear interpolation to fill the intervening cells.

The caller supplies a `Random` instance. Only Random Mottle consumes it. Tests can therefore reproduce random targets by supplying a seeded generator.

## Dynamic target generation

`DynamicController.__init__()` stores the selected display, precomputes spatial coordinates and initialises simulation and display-phase clocks. `_neighbour_arrivals()` uses breadth-first traversal of four-connected neighbours to compute Local Excitation's earliest signal arrivals.

`advance(seconds, delay)` advances simulation time and display phase. Phase advances by `seconds * speed`. A history of speed-change times and starting phases allows the controller to reconstruct the phase at `elapsed - delay`. It returns `None` before the initial delay expires; otherwise it calls `targets_at()` with the reconstructed phase.

`targets_at()` evaluates the selected signal and returns expansion targets. It does not modify current cell expansion. Changing Mottle uses a sequence seed and interval index to reproduce each random target, even when delayed sampling revisits an earlier interval. Only the most recently requested mottle is cached.

Dynamic signal delay is applied in the controller. The field supplies those targets to cells with zero additional target delay, preventing double delay or a countdown that restarts every frame.

Dynamic updates use fixed `DYNAMIC_STEP = 1/60` second substeps. `ChromatophoreField.update()` accumulates elapsed time, executes complete substeps and retains the remainder. Static responses use the supplied elapsed time directly.

## Application lifecycle and timing

`app.main()` initialises display and fonts, loads the packaged icon, creates the window, and constructs the field and view. It gives the initial field random targets.

Each frame:

1. `Clock.tick()` limits the frame rate and supplies elapsed milliseconds.
2. The application converts time to seconds and caps it at 0.1 seconds.
3. `handle_event()` processes input. View selections affect `FieldView`; simulation commands go through `apply_command()`.
4. `field.update()` advances the model.
5. `view.draw()` renders current state, and `pygame.display.flip()` presents it.

The target frame rate is 60 FPS. The elapsed-time cap deliberately favours visible transitions over catching up after long interruptions. A `finally` block releases Pygame resources on normal exit or an exception.

## Rendering

`FieldView` manages controls, labels, button geometry, the selected `ViewMode` and the coordination of two dedicated renderers. Rendering is read-only with respect to `ChromatophoreField`: it neither issues targets nor advances simulation time.

### Chromatophore View

`chromatophore_renderer.draw_chromatophores()` renders the diagnostic, antialiased pigment discs. It owns the shared `PIGMENT_COLOURS` palette and the contracted-disc minimum radius. Each organ's radius is computed from its current expansion and its own geometry:

```text
radius = minimum_radius + expansion × (maximum_radius − minimum_radius)
```

The default grid occupies a centred 550 × 550 pixel square inside the 700 × 550 field panel. Diagnostic discs remain opaque, independently of the simulated transmission used for Skin View.

### Skin View

`skin_renderer.draw_skin()` integrates the actual discs' areas within rectangular samples, rather than shrinking a rendered picture of the discs. `coverage.circle_rectangle_area()` calculates circle/rectangle intersections analytically. Candidate organs include neighbours across sample boundaries; partial rectangles at field edges use their true area.

The backing consists of a pale leucophore-inspired colour and a spatially distributed iridophore-inspired contribution. The reflective contribution depends on camera and light settings (see [Viewing-angle-dependent reflection](#viewing-angle-dependent-reflection)). A pixel under a pigment organ receives a bounded mixture of pigment light and transmitted backing light, with effective round-trip transmissions differing by pigment and RGB channel. Filtering and sample averaging use linear RGB, followed by conversion to sRGB.

```text
covered_light[pigment] = pigment_light × (1 − transmission) + backing_light × transmission
layout_gain = organ_count × 0.45² / sum(maximum_radius_ratio²)
weight[pigment] = SKIN_CONTRAST × layout_gain × intersected_disc_area[pigment] / sample_area
sample_light = backing_light × max(0, 1 − sum(weights))
             + sum(covered_light[pigment] × weight[pigment]) / max(1, sum(weights))
```

Compensated pigment shares are normalised together, avoiding negative backing contributions or order-dependent clipping. `layout_gain` compensates for the smaller, non-overlapping irregular organs relative to the former regular layout. It depends on fixed maximum radii, not current expansion, so the correction cannot pulse with animation. It is a display calibration, not an anatomical density estimate.

Both current skin renderers integrate rectangles spanning **four logical spacings per side**. Their resulting colour samples are enlarged smoothly. Desktop unsharp-mask strength is **0.75**; explorer strength is **0.4**. These presentation settings do not modify optical samples, geometry or state; cross-renderer optical comparisons are performed before sharpening. Pigment transmission, light reflection, sample compensation and sharpening are illustrative rendering choices rather than measured skin optics.

## Tests and extension points

Install development dependencies with `python -m pip install -e ".[dev]"`, then run:

```sh
pytest
ruff check .
ruff format --check src tests
```

Tests cover state transitions, validation, timing, pigment assignment, static geometry, dynamic signals, controls and rendering. Graphical tests use SDL's dummy display driver; random tests use seeded generators. Rendering checks include state preservation and unwanted Skin View grids.

A new static pattern belongs in `Pattern` and `generate_targets()`, with a shortcut entry in the view. A new dynamic display belongs in `DynamicDisplay` and the controller's target generation, again with a corresponding UI entry. Add tests for its geometry, timing and integration rather than changing the renderer to implement behaviour.

Model defaults belong in `model.py`; control presets and the application clock in `app.py`; pattern dimensions in `patterns.py`; display timings in `dynamics.py`; fixed organ morphology in `morphology.py`; circle integration in `coverage.py`; the shared pigment palette and diagnostic discs in `chromatophore_renderer.py`; skin optics and presentation in `skin_renderer.py`; and interface layout and renderer coordination in `view.py`.

## Pigment-group target control

Each field stores four normalised pigment levels, initially 1. Static commands retain unscaled source targets and multiply them by the owning pigment's level when issuing targets. Group edits only retarget that pigment, honour configured static delay, and never compound a previous multiplier. The exposed level mapping is read-only in Python and an immutable snapshot in JavaScript.

Dynamic displays multiply sampled signal targets by current group levels before issuing them to cells. Changing levels preserves phase, speed and signal-delay history; it does not add a second delay. Hold stores actual sizes as a fresh static source and freezes every target, regardless of current levels. Editing a group after Hold scales that group's held sizes and changes the target description to Pigment mix. Reset sets all multipliers to 1; it leaves the display running.

This milestone provides independent amplitude control. Groups still share source pattern geometry and response rates; independent pattern phases, neural motor units and group-specific kinetics remain future scope.

## Natural response timing

`timing.generate_response_profiles()` groups same-pigment organs by three-spacing
squares in physical coordinates. A deterministic 32-bit integer hash of group
coordinates, pigment index and layout seed gives separate expansion/contraction
factors in [0.85, 1.15]. An organ factor in [0.97, 1.03] multiplies both. This
approximates local coordination without anatomical motor-unit claims or frame noise.
The JavaScript implementation generates matching profiles without consuming target RNG.

`Chromatophore.update()` retains linear motion by default. Natural mode uses:

```text
remaining_error = previous_error × exp(−base_rate × local_scale × ln(100) × moving_seconds)
```

`moving_seconds` excludes the existing response-delay countdown. The exact
exponential step is independent of frame partitioning for a fixed target. When
absolute remaining error is at most 0.0001 expansion units, it snaps to the target
so settled patterns stop exactly. No motion occurs while delay consumes all elapsed
time. Both curves support reversals and immediate rate changes without overshoot.

`ChromatophoreField.set_natural_timing()` validates the mode and changes only the
kinetics flag. It does not reissue targets, reset phase, alter countdowns or change
the selected rates. `_advance_cells()` applies the appropriate fixed profile in
Natural mode; Uniform mode uses a scale of 1. Dynamic targets retain their fixed
1/60-second sampling and historical signal delay. There is no additional group
latency or per-frame delay that could prevent following a continuously moving target.

Apps start at 4/s with Natural timing enabled; model constructors retain the previous
0.25/s and Uniform defaults. This deliberately separates app presentation defaults
from backward-compatible model semantics. The desktop header toggle uses key 9;
the browser uses a labelled selector and key 9, respecting native form-key handling.

The 250 ms nominal 99% response and profile bounds are illustrative. They are not
species-calibrated latency measurements, and the response curve does not model
radial-muscle activation, mechanical inertia or fatigue.

## Viewing-angle-dependent reflection

`reflection.ReflectionSettings` is an immutable view configuration containing camera
and light angles in degrees. Both are finite and restricted to [−60, 60]. Positive
angles point right in a shared plane through the flat patch normal; zero points
straight out from the skin. `FieldView.reflection` owns this configuration. Optical
commands are handled as view changes, never as field target commands.

`reflection_responses()` runs once per skin render and returns one colour/strength
response for each fixed iridophore patch. It uses:

```text
half_angle = (view_angle + light_angle) / 2
incidence = (view_angle − light_angle) / 2
peak_nm = 500 × sqrt(1 − (1.33 / 1.5 × sin(incidence))²)
```

Trigonometric inputs are converted to radians. A broad Gaussian lobe around each
preferred region normal (smoothly varying between −25° and +25°, with 16° spread) approximates dispersed
reflector orientations. An 8% residual component avoids a hard cutoff while
allowing more visible directional contrast. Strength is
normalised to its zero-angle value, attenuated by the cosine of the light angle,
and smoothly faded as the peak moves from 400 towards 360 nm.

The reflective layer uses 49 regions on a 7 × 7 grid including the skin edges.
Their normals follow `25 × sin(π × (x − 0.5)) × cos(0.6 × π × (y − 0.5))`,
in degrees, giving coherent lateral variation without changing surface geometry.
Each region has a Gaussian spatial radius of 0.24 in normalised coordinates.
Relative angular strength stays below 2.9. The reference mixing fraction is 0.14,
reduced from the old isolated-patch value of 0.28 to keep full coverage restrained.
These parameters are illustrative, not a fit to measured platelet orientations.

A small illustrative sRGB ramp maps peak wavelength to colour. The 500 nm endpoint
is the previous blue-green reference colour. This is not a measured spectrum,
D65 colour integration, full multilayer solver or polarisation model. Broad normal
distributions are important: camera tilt alone need not produce the same response
for all real cephalopod reflectors.

`iridophore_base()` averages bounded region contributions using Gaussian spatial
weights normalised by their sum. This prevents overlapping regions adding excess
brightness, winner-switch seams and pale gaps at the skin edges. Zero angles give
a restrained uniform reference sheen; oblique angles produce broad, smoothly
varying highlights rather than three isolated spots. The backing then passes
through the existing linear RGB pigment filters and coverage calibration. Camera
angles do not project or foreshorten the skin, and light direction does not relight
the diagnostic discs or pale backing.

Desktop A/I cycle the two directions and O resets them, using the three buttons
under the field controls. Browser selectors use the same presets and shortcuts;
shortcuts respect native form focus. Angle changes preserve held sizes, current
motion, signal history, pigment levels and target randomness.

## Presentation sharpening

The integrated samples are sharpened after optical calculation. Desktop uses an
unsharp-mask strength of 0.75; explorer uses 0.4. Earlier stronger sharpening
(2.0) could exaggerate colour differences and clip RGB channels, creating fringes
that were display artefacts rather than new pigment or iridophore colours. Both
viewers currently sample four logical spacings per side. Comparisons of optical
behaviour use pre-sharpened samples so presentation tuning can differ.


### Explorer angular presentation

The explorer's `SkinRenderer.draw()` requests angular contrast 1.7 from
`skinSamples()`. This scales regional strength departures from the zero-angle
reference: `max(0, 1 + contrast × (strength − 1))`. Colour/wavelength calculations
remain shared; the backing mixture is bounded before overlying pigment filtering.
The default `skinSamples()` contrast of 1 continues to match the desktop optical
samples. This explicit explorer-only presentation adjustment preserves normal
viewing colours and the desktop appearance while making angular changes clearer.

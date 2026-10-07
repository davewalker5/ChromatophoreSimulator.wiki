The program separates target generation, simulation state and rendering. Controllers specify the desired expansion of each cell. The model advances current expansion towards those targets. The view reads current state and draws it.

The application uses Python 3.14 or later and Pygame Community Edition (`pygame-ce`, imported as `pygame`). The model and target generators use the Python standard library and can run without opening a window.

## Source layout

Paths below are relative to the project root. All application modules are in `src/chromatophore_simulator/`.

| File                 | Responsibility                                                    |
| -------------------- | ----------------------------------------------------------------- |
| `__main__.py`        | Supports `python -m chromatophore_simulator`                      |
| `app.py`             | Startup, event handling, command dispatch, frame loop and cleanup |
| `model.py`           | Pigment identity, response parameters, cells and field ownership  |
| `patterns.py`        | Static pattern enumeration and target generation                  |
| `dynamics.py`        | Dynamic display enumeration, clocks and evolving targets          |
| `view.py`            | Layout, buttons, palette, header icon and both rendering modes    |
| `assets/octopus.png` | Packaged artwork used for the application and header icons        |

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
    View --> Screen[Pygame display]
```

The diagram shows runtime data flow, not Python import relationships. `ChromatophoreField` invokes the selected target generator. Rendering does not advance the simulation, issue targets or consume randomness.

## Model and state ownership

`Pigment` identifies yellow, red, brown and black pigment classes. RGB values live separately in the view's `PIGMENT_COLOURS` mapping.

`ResponseParameters` is an immutable dataclass containing expansion rate, contraction rate and response delay. UI adjustments replace the parameter object. The current defaults are 0.25/s in each direction and zero delay.

`Chromatophore` holds `expansion`, `target_expansion`, `pigment` and a private delay countdown. `set_target()` validates a requested target and starts its delay when appropriate. `update()` consumes waiting time, applies the direction-specific rate to the remaining time, and clamps movement to the target. Pigment identity is not changed by target commands.

`ChromatophoreField` owns a tuple of cells, field dimensions, response parameters, a target description and an optional dynamic controller. Cells are stored row by row; cell `(row, column)` has index `row * columns + column`. Position is implicit in this ordering rather than stored on each cell. `PIGMENT_TILE` assigns the repeating 2 × 2 pigment arrangement.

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

`FieldView` owns fonts, button rectangles, a cached header icon and the selected `ViewMode`. Button commands distinguish static patterns, dynamic displays, response controls, dynamic actions and view selections.

Chromatophore View maps expansion to radius:

```text
radius = minimum_radius + expansion × (maximum_radius − minimum_radius)
```

The renderer draws antialiased circles using each cell's pigment colour. The default grid occupies a centred 550 × 550 pixel square inside the 700 × 550 field panel.

For Skin View, `_draw_skin()` calculates coverage analytically:

```text
coverage = π × (radius / spacing)²
cell_colour = skin_colour × (1 − coverage) + pigment_colour × coverage
```

It averages groups of up to 2 × 2 cells into a 25 × 25 sample surface for the default field. Each RGB channel is then contrast-enhanced relative to bare skin and clamped to 0–255:

```text
enhanced = skin_colour + SKIN_CONTRAST × (sample_colour − skin_colour)
```

`SKIN_CONTRAST` defaults to 2.0. Pygame smoothly enlarges the samples to the occupied grid rectangle. Direct coverage calculation avoids raster-reduction artefacts. This display treatment is not a physical model of skin optics.

## Tests and extension points

Install development dependencies with `python -m pip install -e ".[dev]"`, then run:

```sh
pytest
ruff check .
ruff format --check src tests
```

Tests cover state transitions, validation, timing, pigment assignment, static geometry, dynamic signals, controls and rendering. Graphical tests use SDL's dummy display driver; random tests use seeded generators. Rendering checks include state preservation and unwanted Skin View grids.

A new static pattern belongs in `Pattern` and `generate_targets()`, with a shortcut entry in the view. A new dynamic display belongs in `DynamicDisplay` and the controller's target generation, again with a corresponding UI entry. Add tests for its geometry, timing and integration rather than changing the renderer to implement behaviour.

Model defaults belong in `model.py`; control presets and the application clock in `app.py`; pattern dimensions in `patterns.py`; display timings in `dynamics.py`; and palette, layout and skin presentation in `view.py`.

<img src="https://github.com/davewalker5/ChromatophoreSimulator/blob/main/images/gif/changing-mottle.gif" alt="Changing Mottle" width="600">

Chromatophore Simulator explores how thousands of small, individually controlled pigment organs can produce a changing skin surface. It is inspired by the colour changes seen in cephalopods such as octopuses and cuttlefish.

The simulator is an experimental visual model rather than a detailed recreation of animal physiology. Its central idea is simple: each pigment organ can expand or contract, and their combined appearance creates a larger pattern.

## What you can explore

The default skin patch contains **2,500 chromatophores**, arranged in a 50 × 50 grid. Yellow, red, brown and black cells alternate across the field. Each cell retains its own position and pigment while its visible size changes.

You can choose a fixed arrangement, such as spots or bands, and watch the existing cells move towards it. You can also run displays that change continually, including travelling waves, expanding pulses and changing mottles. Expansion speed, contraction speed and response delay are adjustable while the simulator runs.

Two views show the same live simulation:

- **Chromatophore View** shows the individual coloured discs and their sizes.
- **Skin View** blends their contributions into a continuous surface, making the overall pattern easier to see.

Press **Tab**, or use the view buttons, to switch without interrupting the animation.

## A first experiment

1. Start the simulator. The cells gradually expand towards randomly chosen sizes.
2. Press **E** to expand every cell, then **C** to contract them.
3. Select **Spots** or **Checkerboard** and watch the pattern emerge.
4. Press **Tab** to compare the individual cells with the skin appearance.
5. Press **T** for Changing Mottle, which continually selects new mottled arrangements.
6. Press **Space** to hold the current sizes.

The default movement rates are deliberately slow: a complete expansion or contraction takes four seconds. Faster rates make it easier for cells to keep up with a rapidly changing display.

## Main controls

Buttons show their keyboard shortcuts. Settings buttons cycle through their available values.

| Control          | Key   | Purpose                                              |
| ---------------- | ----- | ---------------------------------------------------- |
| Expand all       | E     | Set every target to full expansion                   |
| Contract all     | C     | Set every target to full contraction                 |
| Randomise        | R     | Give each cell an independent random target          |
| Expansion rate   | 1     | Adjust how quickly cells grow                        |
| Contraction rate | 2     | Adjust how quickly cells shrink                      |
| Response delay   | 3     | Adjust how long cells lag behind a command or signal |
| Display speed    | 4     | Adjust the running dynamic display's speed           |
| Hold             | Space | Stop changing targets and hold current sizes         |
| Switch view      | Tab   | Switch between cells and skin                        |
| Exit             | Esc   | Close the simulator                                  |

Selecting a static pattern or using E, C or R stops any running dynamic display. Switching views does not. Settings return to their defaults when the application restarts.

## Running the application

The application requires Python 3.14 or later and a graphical desktop. From the project folder on macOS or Linux:

```sh
python3 -m venv venv
source venv/bin/activate
python -m pip install -e .
chromatophore-simulator
```

Once installed, `python -m chromatophore_simulator` is an alternative launch command. The graphical dependency is Pygame Community Edition, installed automatically with the project.
# Emitter Follower Lab Simulator

An interactive circuit simulator for **Lab Work 6, Work 8: Emitter Follower** (transistor 2SC1815). It runs in a web browser, works offline, and needs no installation.

## How to run

Download `index.html` and open it in a web browser.

## Simulation modes

| Section | Mode | What you can do |
|---|---|---|
| 4.1 | Voltage gain | Compare the input and output waveforms and read the voltage gain |
| 4.2 | Input impedance | Adjust a series resistance until the input voltage halves, then read Zin |
| 4.3 | Output impedance | Adjust the load until the output falls to 95%, then read Zout = R/19 (RG = 50 Ω or 2.25 kΩ) |
| 4.4 | CE and follower | Compare a CE amplifier with and without the follower, for loads of 10 Ω, 100 Ω, 1 kΩ and 10 kΩ |

## Features

- Clickable schematic with animated current flow and live voltages
- Oscilloscope with AC and DC coupling, overlay and split views, and adjustable voltage and time scales
- Sliders and number inputs for the component values, with immediate recalculation
- Detection of cutoff, forward-active operation and saturation, including waveform clipping
- Worksheet equations shown next to the simulated values
- Start, Pause and Reset controls

## Simulated results at the default values

β = 100, vs = 1.00 Vpp, f = 1 kHz, VCC = 6 V

| Quantity | Simulated | Worksheet equations |
|---|---|---|
| Voltage gain (4.1) | 0.984 | 0.985 |
| Zin, half-voltage method (4.2) | 6.11 kΩ | 6.05 kΩ |
| Zout, RG = 50 Ω (4.3) | 11.8 Ω | 8.02 Ω |
| Zout, RG = 2.25 kΩ (4.3) | 24.7 Ω | 24.0 Ω |
| Gain at RL = 100 Ω, CE only (4.4) | 3.7 | 4.5 |
| Gain at RL = 100 Ω, CE with follower (4.4) | 63.7 | 76.1 |

With RG = 50 Ω, a 1 Vpp input is a large signal for the 95% method, so the reading is high. At 0.1 Vpp the same method gives 8.56 Ω.

## How it works

The simulator uses nodal analysis with an Ebers-Moll transistor model. It finds the DC operating point first, then the settled waveform over one signal period. All waveforms come from these calculations.

## Limitations

- The values are simulated, not laboratory measurements.
- β = 100 is a demonstration value. Enter the measured β of your own transistor before comparing results.
- Heating, the Early effect, breakdown, junction capacitance and noise are not modelled.
- The settling of the capacitors after a change is not shown.

The full list of assumptions is at the bottom of the simulator page.

## Built with

HTML, CSS, JavaScript, SVG and Canvas, with no external libraries.

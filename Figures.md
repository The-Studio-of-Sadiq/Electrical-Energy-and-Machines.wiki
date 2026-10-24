# Figures

The book has **174 figures**. Every one is specified by a `<!-- FIGURE ... -->` marker at the point it belongs in its chapter and drawn by a Python script, `figures/scripts/chNN.py`, from the same numbers the text uses (numpy, scipy, matplotlib; circuits with schemdraw). The full plan, with what each figure shows, is [`FIGURES.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/FIGURES.md).

## Regenerating

```bash
pip install -r requirements.txt
python scripts/build-figures.py          # all chapters
python scripts/build-figures.py ch14     # one chapter
node scripts/insert-figures.mjs          # place newly drawn figures below their markers
npm run figures:plan                     # rebuild FIGURES.md
```

CI runs every figure script on each push.

## By kind

| Kind | Count |
|---|---|
| plot | 103 |
| single-line | 18 |
| schematic | 12 |
| cross-section | 12 |
| block-diagram | 12 |
| circuit | 11 |
| phasor | 3 |
| flowchart | 3 |

## By chapter

| Ch. | Title | Figures |
|---|---|---|
| 1 | Magnetic Circuit Fundamentals | 5 |
| 2 | Electromagnetic Induction | 5 |
| 3 | Energy Conversion Principles | 6 |
| 4 | Transformers | 6 |
| 5 | DC Machines | 6 |
| 6 | Induction Machines | 6 |
| 7 | Synchronous Machines | 6 |
| 8 | Special Electrical Machines | 6 |
| 9 | Electrical Machine Design and Performance | 6 |
| 10 | Drive-System Fundamentals | 6 |
| 11 | DC Motor Drives | 5 |
| 12 | AC Motor Drives | 6 |
| 13 | Power-System Structure | 6 |
| 14 | Conventional Generation | 6 |
| 15 | Renewable Energy Systems | 6 |
| 16 | Energy Storage | 6 |
| 17 | Per-Unit Systems and Network Modeling | 5 |
| 18 | Power-Flow Analysis | 6 |
| 19 | Fault Analysis | 6 |
| 20 | Power-System Stability | 6 |
| 21 | Transmission Lines | 6 |
| 22 | Distribution Systems | 6 |
| 23 | Power-System Protection | 6 |
| 24 | High-Voltage Engineering | 6 |
| 25 | Power Quality | 5 |
| 26 | Smart Grids | 5 |
| 27 | Grid Integration of Renewable Energy | 6 |
| 28 | Energy Efficiency and Management | 6 |
| 29 | Electrical Safety | 6 |
| 30 | Electrical System Design | 6 |

## Gallery

### Figure 3.2

![Figure 3.2](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch03/fig-3-2-srm-energy-conversion-loop.png)

*Energy-conversion loop of one phase of a 12/8 switched-reluctance motor between its unaligned and aligned magnetisation curves.*

### Figure 7.3

![Figure 7.3](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch07/fig-7-3-occ-scc.png)

*Open-circuit and short-circuit characteristics of the 20 MVA, 11 kV generator, with the air-gap line and the field currents that define the short-circuit ratio.*

### Figure 13.3

![Figure 13.3](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch13/fig-13-3-breaker-and-a-half-substation.png)

*A 400 kV breaker-and-a-half switchyard with three diameters serving two generators, two lines and two transformers.*

### Figure 14.4

![Figure 14.4](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch14/fig-14-4-hydro-turbine-selection.png)

*Turbine-type application ranges by net head and flow, with lines of constant unit power.*

### Figure 19.1

![Figure 19.1](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch19/fig-19-1-generator-fault-current.png)

*Phase current of a 12.5 MVA generator for a three-phase terminal fault at the instant of maximum DC offset, showing the subtransient, transient and steady-state envelopes.*

### Figure 22.4

![Figure 22.4](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch22/fig-22-4-feeder-voltage-profile.png)

*Voltage profile along an 8 km, 11 kV feeder carrying 3 MW at power factor 0.9, with the load lumped at the end and uniformly distributed.*

### Figure 27.5

![Figure 27.5](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch27/fig-27-5-volt-var-curve.png)

*Default IEEE 1547-2018 Category B volt-var characteristic and a volt-watt characteristic.*

### Figure 30.2

![Figure 30.2](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/figures/ch30/fig-30-2-facility-single-line.png)

*Single-line diagram of the cold-storage facility.*

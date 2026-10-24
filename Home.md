![Electrical Energy and Machines](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/main/docs/social-preview.png)

# Electrical Energy and Machines

**Book 5 — The Electrical Energy & Machines Core.** Electrical energy conversion, electromechanical systems, power generation and delivery, and modern energy technologies: magnetic circuits, transformers and machines, drives, generation and storage, power-system analysis, transmission, distribution and protection, power quality, smart grids, safety and design. It extends *Engineering Physics* and *Circuits, Signals and Communications* into hardware and power systems.

## At a glance

| | |
|---|---|
| **Parts** | 8: Magnetic Circuits and Energy Conversion → Transformers and Electrical Machines → Motor Drives → Power Generation → Power-System Analysis → Transmission, Distribution, and Protection → Power Quality and Grid Modernization → Electrical Safety and Engineering Practice |
| **Chapters** | 30, about 245k words, each starting from an engineering problem |
| **Figures** | 174, each computed from the chapter's own numbers by a reproducible Python script |
| **Formats** | Markdown with LaTeX math (reads on GitHub and in Obsidian) and a typeset [PDF](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/pdf/Electrical-Energy-and-Machines.pdf) (600 pages) |
| **Tooling** | One-command PDF build, book checks in CI, and an MCP server for reading and searching the book with an AI client |
| **License** | MIT |

## Where to start

- **New reader:** read on, then open the [[Chapter Guide]] and begin at Chapter 1.
- **Looking for a topic:** the [[Chapter Guide]] lists every chapter's opening questions and sections.
- **Want the PDF:** download it [here](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/pdf/Electrical-Energy-and-Machines.pdf) or from the [latest release](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/releases/latest), or build your own ([[Tooling]]).
- **Using Claude or another AI client:** the book ships an MCP server ([[Tooling]]).
- **Found an error or want to help:** see [[Contributing and House Style]].

## The backbone

**magnetic circuits → energy conversion → transformers and machines → drives → generation and storage → power-system analysis → transmission, distribution and protection → power quality and the modern grid → safety and design practice.**

One idea runs through all of it: energy stored in a magnetic field or carried through a network is converted with losses, and those losses set efficiency, temperature and rating. The co-energy of Part I becomes the torque of Part II, the drive control of Part III, the generator of Part IV, the swing equation of Part V, the fault duty of Part VI, the grid-code requirement of Part VII and the protective-device rating of Part VIII.

## The method

Each chapter starts from an **engineering problem** (a transformer that runs hot at light load, a motor that will not start a loaded conveyor, a generator that loses synchronism after a fault, a feeder whose voltage rises at noon, an arc-flash label on a switchboard), builds a **model with stated assumptions**, solves it, and takes it to a **measurable consequence**. Real numbers come in tables with units and in worked examples recomputed in full; each chapter closes with a *What remains open* table. There are no exercises.

After every important law, theorem or rule a box states what kind of truth it is:

| Label | Meaning | Examples |
|---|---|---|
| **Fundamental** | Follows from physical law | Faraday's and Ampère's laws, energy conservation in the electromechanical energy balance |
| **Derived** | A mathematical consequence of more basic results | The transformer EMF equation, force from co-energy, the power-angle equation, symmetrical components |
| **Approximate** | Valid under stated assumptions | Linear magnetics, the approximate equivalent circuit, constant-flux V/f control, the short-line model, the equal-area criterion |
| **Empirical** | Fitted to observation | Steinmetz core loss, Peek's corona formula, the 10 K insulation-life rule, arc-flash incident-energy equations |

## Boundaries with the other books

| Topic | Where it lives |

## FAQ

**What do I need to know first?** Calculus, complex numbers, linear algebra and differential equations; electromagnetism and thermodynamics as in *Engineering Physics*; circuit analysis, AC power and three-phase circuits as in *Circuits, Signals and Communications*. Results from those books are cited with links where they are used.

**Can I read it in Obsidian?** Yes: open the repository folder as a vault; math and links work.

**Can I reuse it?** Yes, under the MIT License. Please credit the book; [`CITATION.cff`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/CITATION.cff) gives a citation.

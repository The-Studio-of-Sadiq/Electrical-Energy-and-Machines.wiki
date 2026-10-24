# Chapter Guide

Every chapter with the questions it opens with and its sections. Click a chapter to read it on GitHub.

## Part I — Magnetic Circuits and Energy Conversion

Almost every kilowatt-hour generated, transmitted or used in industry passes through a magnetic field at least twice: once in a generator, once or more in a transformer, and usually again in a motor. Part I builds the engineering tools for that field. It starts where *Engineering Physics: Top Down* stops, with quasi-static, lumped Maxwell equations and the motor as an ideal gyrator, and carries that physics into hardware: iron cores with air gaps that fringe and leak, steels that saturate and dissipate energy, windings whose flux linkage depends on current and on the position of a rotor, forces and torques computed from stored energy, a rotating field produced by stationary windings, and losses that set efficiency, temperature and rating. The examples, from data-centre filter reactors and refinery pump motors to lifting magnets and electric-vehicle traction motors, show the same principles at work across the energy field.

*Part opener:* [`part-1-magnetic-circuits-and-energy-conversion/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-1-magnetic-circuits-and-energy-conversion/README.md)

### 1. [Magnetic Circuit Fundamentals](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-1-magnetic-circuits-and-energy-conversion/01-magnetic-circuit-fundamentals.md)

> How do you predict the flux, the inductance and the required ampere-turns of an iron core with air gaps, from its dimensions and material data, without solving a field problem?
>
> Where does the linear reluctance model stop working (leakage, fringing, saturation), and how large are the errors in real devices?

<details><summary>10 sections · 5 figures</summary>

- **1.1** Magnetic flux
- **1.2** Magnetic field intensity
- **1.3** Flux density
- **1.4** Permeability
- **1.5** Magnetomotive force
- **1.6** Reluctance
- **1.7** Series and parallel magnetic paths
- **1.8** Air gaps
- **1.9** Fringing
- **1.10** Magnetic saturation

</details>

### 2. [Electromagnetic Induction](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-1-magnetic-circuits-and-energy-conversion/02-electromagnetic-induction.md)

> How does a changing flux linkage, caused by changing current or by motion, produce the voltages that every transformer, generator and motor depends on, and how large are they in real equipment?
>
> When a winding or a rotor moves, where does the electrical energy go, and how does the energy balance of a lossless coupling field yield electromagnetic torque?

<details><summary>9 sections · 5 figures</summary>

- **2.1** Faraday's law
- **2.2** Lenz's law
- **2.3** Motional EMF
- **2.4** Induced voltage
- **2.5** Self-inductance
- **2.6** Mutual inductance
- **2.7** Energy conversion
- **2.8** Electromagnetic torque
- **2.9** Electromechanical energy balance

</details>

### 3. [Energy Conversion Principles](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-1-magnetic-circuits-and-energy-conversion/03-energy-conversion-principles.md)

> How do electromagnetic devices convert energy in either direction, and how are force and torque computed from co-energy in real, saturating geometries?
>
> Where do the losses come from, and how do they set efficiency, temperature rise and the rating of a machine?

<details><summary>9 sections · 6 figures</summary>

- **3.1** Electrical-to-mechanical conversion
- **3.2** Mechanical-to-electrical conversion
- **3.3** Magnetic co-energy
- **3.4** Force and torque production
- **3.5** Energy balance
- **3.6** Rotating magnetic fields
- **3.7** Loss mechanisms
- **3.8** Efficiency
- **3.9** Thermal constraints

</details>

## Part II — Transformers and Electrical Machines

Part I established the physics of conversion in its engineering form: magnetic circuits with air gaps and saturation, induced EMF and inductance in real windings, force and torque from co-energy, the rotating magnetic field, and the losses and heat that set every rating. Part II applies that physics to the devices that carry almost all electrical energy from generation to use. Every kilowatt-hour from a power station passes through a synchronous generator and four or five transformers before it reaches a load, and most of it ends up in a motor. This part builds the model engineers use for each machine: an equivalent circuit whose parameters come from standard tests, a set of characteristics that show how the machine behaves under load, and the numbers (impedances, slips, efficiencies, temperature rises) that decide how it is specified, connected, started, controlled and protected. Each device is described by a model with stated assumptions, solved for its running performance, and followed to where the model fails: inrush, commutation, deep-bar effects, stability limits, demagnetisation, and heat in all of them.

*Part opener:* [`part-2-transformers-and-electrical-machines/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/README.md)

### 4. [Transformers](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/04-transformers.md)

> How does a real transformer differ from the ideal one, and how are its losses, impedance and regulation measured and used?
>
> What decides whether transformers can share load, how three-phase windings are connected, and when an autotransformer or an instrument transformer is the right device?

<details><summary>13 sections · 6 figures</summary>

- **4.1** Transformer operating principle
- **4.2** Ideal transformer
- **4.3** EMF equation
- **4.4** Equivalent circuit
- **4.5** Open-circuit and short-circuit tests
- **4.6** Phasor diagrams
- **4.7** Losses and efficiency
- **4.8** Voltage regulation
- **4.9** Transformer polarity
- **4.10** Parallel operation
- **4.11** Three-phase transformers
- **4.12** Autotransformers
- **4.13** Instrument transformers

</details>

### 5. [DC Machines](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/05-dc-machines.md)

> How does a commutator turn the alternating EMF of a rotating coil into DC, and what fixes the EMF and torque of a real machine?
>
> How do the field connections (separate, shunt, series, compound) shape a machine's characteristics, and how is it started, controlled and braked without destroying its commutator?

<details><summary>12 sections · 6 figures</summary>

- **5.1** DC machine construction
- **5.2** Armature windings
- **5.3** EMF generation
- **5.4** Torque production
- **5.5** Separately excited machines
- **5.6** Shunt and series machines
- **5.7** Compound machines
- **5.8** Characteristics
- **5.9** Speed control
- **5.10** Starting
- **5.11** Braking
- **5.12** Losses and efficiency

</details>

### 6. [Induction Machines](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/06-induction-machines.md)

> How does a short-circuited rotor produce torque from a rotating field, and what does the slip tell us about the machine's currents, losses and efficiency?
>
> How is an induction motor started without disturbing the supply, controlled in speed without wasting energy, and selected for its load?

<details><summary>10 sections · 6 figures</summary>

- **6.1** Three-phase induction principle
- **6.2** Rotating magnetic field
- **6.3** Slip
- **6.4** Equivalent circuit
- **6.5** Torque–speed characteristics
- **6.6** Starting methods
- **6.7** Speed control
- **6.8** Losses and efficiency
- **6.9** Single-phase induction motors
- **6.10** Motor selection

</details>

### 7. [Synchronous Machines](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/07-synchronous-machines.md)

> How does a synchronous machine produce a sinusoidal EMF at exactly grid frequency, and what sets its terminal voltage, its active power and its reactive power?
>
> How is it connected to a live grid, how do several machines share load, and how much power can it carry before it falls out of step?

<details><summary>11 sections · 6 figures</summary>

- **7.1** Synchronous-machine construction
- **7.2** Alternator operation
- **7.3** EMF generation
- **7.4** Phasor diagrams
- **7.5** Voltage regulation
- **7.6** Power-angle relationships
- **7.7** Synchronization
- **7.8** Parallel operation
- **7.9** Synchronous motors
- **7.10** Excitation and reactive power
- **7.11** Stability fundamentals

</details>

### 8. [Special Electrical Machines](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/08-special-electrical-machines.md)

> How do permanent magnets, electronic commutation and variable reluctance change what a motor can do, and where does each design reach its limits?
>
> How are these machines matched to traction, motion control, appliances, transport and wind generation?

<details><summary>9 sections · 6 figures</summary>

- **8.1** Permanent-magnet synchronous motors
- **8.2** Brushless DC motors
- **8.3** Switched-reluctance motors
- **8.4** Stepper motors
- **8.5** Universal motors
- **8.6** Linear motors
- **8.7** Servo motors
- **8.8** Specialized generators
- **8.9** Selection and application trade-offs

</details>

### 9. [Electrical Machine Design and Performance](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-2-transformers-and-electrical-machines/09-electrical-machine-design-and-performance.md)

> What sets the rating of an electrical machine, and how do losses, temperature and insulation life connect to it?
>
> How are machines cooled, wound, built from which materials, tested, and kept running?

<details><summary>10 sections · 6 figures</summary>

- **9.1** Rating and duty cycles
- **9.2** Loss calculations
- **9.3** Thermal limits
- **9.4** Efficiency
- **9.5** Insulation systems
- **9.6** Cooling
- **9.7** Winding design fundamentals
- **9.8** Material selection
- **9.9** Performance testing
- **9.10** Reliability and maintenance

</details>

## Part III — Motor Drives

Part II treated electrical machines as they would behave on a fixed supply: a transformer on a constant-voltage bus, an induction motor started direct-on-line, a synchronous machine locked to the grid frequency. Almost no modern motor of any importance runs that way. Pumps and fans, conveyors and mills, hoists and lifts, machine tools and robots, ship propellers, trains and electric cars all run their motors through power converters that set voltage, current and frequency continuously, under a controller that closes loops on current, speed or position. Motor-driven systems use roughly 45 % of the world's electricity, and the drive decides most of their energy use, dynamics and failure modes. This part treats the motor, its converter, its controller and its mechanical load as one system: how to match them, how to control them, and what each type of drive can and cannot do.

*Part opener:* [`part-3-motor-drives/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-3-motor-drives/README.md)

### 10. [Drive-System Fundamentals](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-3-motor-drives/10-drive-system-fundamentals.md)

> How do we match a motor to the torque and speed its load actually demands, during starting, running and braking?
>
> How do we decide how many quadrants a drive needs, how efficient the whole chain is, how it is protected, and which drive to buy?

<details><summary>8 sections · 6 figures</summary>

- **10.1** Motor-load matching
- **10.2** Torque and speed requirements
- **10.3** Load characteristics
- **10.4** Four-quadrant operation
- **10.5** Starting and braking
- **10.6** Drive efficiency
- **10.7** Protection
- **10.8** Drive selection

</details>

### 11. [DC Motor Drives](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-3-motor-drives/11-dc-motor-drives.md)

> How are the speed and torque of a DC motor controlled through its armature voltage and its field, and what converter supplies each?
>
> How do chopper and thyristor drives regulate speed, control torque, recover braking energy, and what does a practical DC drive look like?

<details><summary>7 sections · 5 figures</summary>

- **11.1** Armature control
- **11.2** Field control
- **11.3** Chopper-fed drives
- **11.4** Speed regulation
- **11.5** Torque control
- **11.6** Regenerative braking
- **11.7** Practical drive architecture

</details>

### 12. [AC Motor Drives](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-3-motor-drives/12-ac-motor-drives.md)

> How does a variable-frequency drive synthesise the voltages an AC motor needs, and when is simple V/f control enough?
>
> How do field-oriented and direct torque control decouple flux and torque in induction and permanent-magnet motors, and how is such a drive commissioned?

<details><summary>9 sections · 6 figures</summary>

- **12.1** Variable-frequency drives
- **12.2** PWM inverters
- **12.3** Scalar control
- **12.4** Induction motor speed control
- **12.5** Vector control fundamentals
- **12.6** Field-oriented control
- **12.7** Direct torque control
- **12.8** PMSM control fundamentals
- **12.9** Drive commissioning

</details>

## Part IV — Power Generation

Parts I–III built the converters one at a time: the magnetic circuit, the transformer, the induction, synchronous and special machines, and the drives that control them. Part IV puts them to work at the scale of a nation. It begins with the structure of the power system as a whole, then follows energy into it from every source: conventional plant through steam and gas turbines and hydro runners, renewable plant often through power electronics rather than a rotating generator, and storage that moves energy in time. In every case the questions are the same: how much energy is available, how efficiently it is converted, how fast and how predictably the plant can respond, what it costs and what it emits, and what the plant looks like to the network it connects to.

*Part opener:* [`part-4-power-generation/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-4-power-generation/README.md)

### 13. [Power-System Structure](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-4-power-generation/13-power-system-structure.md)

> How is a power system organised from generator to socket, and why is it built at the voltages, in the topologies and with the components it has?
>
> How are demand, energy flow, reliability and future growth quantified, and how do those numbers drive what gets built?

<details><summary>8 sections · 6 figures</summary>

- **13.1** Generation, transmission, and distribution
- **13.2** Grid architecture
- **13.3** Power-system components
- **13.4** AC versus DC systems
- **13.5** Energy flow
- **13.6** Load demand
- **13.7** Reliability and resilience
- **13.8** Power-system planning

</details>

### 14. [Conventional Generation](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-4-power-generation/14-conventional-generation.md)

> How do steam, gas-turbine, combined-cycle, hydro and nuclear plants turn a primary resource into electrical power, and what sets their efficiency, flexibility and rating?
>
> What does the electrical system of a power station consist of, how much of the output does the station consume itself, and what does conventional generation cost the environment?

<details><summary>9 sections · 6 figures</summary>

- **14.1** Steam power plants
- **14.2** Gas-turbine plants
- **14.3** Combined-cycle plants
- **14.4** Hydroelectric generation
- **14.5** Nuclear generation
- **14.6** Generator systems
- **14.7** Plant efficiency
- **14.8** Auxiliary loads
- **14.9** Environmental considerations

</details>

### 15. [Renewable Energy Systems](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-4-power-generation/15-renewable-energy-systems.md)

> How are sunlight, wind, flowing water, biomass and the Earth's heat converted into grid electricity, and where are the losses in each chain?
>
> How is a renewable resource measured and turned into a bankable energy estimate, and how do capacity factor, variability and forecast error shape the role of these plants in the power system?

<details><summary>9 sections · 6 figures</summary>

- **15.1** Solar photovoltaic generation
- **15.2** Wind generation
- **15.3** Hydroelectric systems
- **15.4** Biomass generation
- **15.5** Geothermal energy
- **15.6** Renewable-resource assessment
- **15.7** Energy conversion
- **15.8** Capacity factor
- **15.9** Variability and forecasting

</details>

### 16. [Energy Storage](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-4-power-generation/16-energy-storage.md)

> How are storage devices rated, and why do energy rating, power rating, efficiency and lifetime have to be specified separately?
>
> How does a battery management system know how full and how worn a battery is, and keep it safe?
>
> When is a battery the right answer, and when do supercapacitors, flywheels, pumped hydro, thermal stores or hydrogen win?

<details><summary>11 sections · 6 figures</summary>

- **16.1** Battery technologies
- **16.2** Battery energy and power ratings
- **16.3** Battery management systems
- **16.4** State of charge
- **16.5** State of health
- **16.6** Supercapacitors
- **16.7** Flywheels
- **16.8** Pumped hydro
- **16.9** Thermal storage
- **16.10** Hydrogen energy storage
- **16.11** Storage economics and safety

</details>

## Part V — Power-System Analysis

Part IV described the sources of electrical energy one plant at a time. Part V treats the power system as what it really is: one large, interconnected circuit in which a generator in one region, a battery plant in another and a factory load hundreds of kilometres away all interact through the network. The engineer's questions now concern the whole: what voltages and flows result from a given pattern of generation and load, what currents flow when something short-circuits, and whether the system survives the disturbance and settles into a new steady state. Answering them requires a common language, the per-unit system and the bus-and-branch network model, and a set of calculations built on it: power flow for the normal state, fault analysis for the abnormal state, and stability analysis for the transition between them. These are the studies behind every connection agreement, switchgear rating, protection setting and operating limit in a modern grid.

*Part opener:* [`part-5-power-system-analysis/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-5-power-system-analysis/README.md)

### 17. [Per-Unit Systems and Network Modeling](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-5-power-system-analysis/17-per-unit-systems-and-network-modeling.md)

> Why do power engineers work in per unit, and how are base values chosen so that transformers disappear from the network?
>
> How is each piece of equipment represented, and how is a whole system reduced to the bus-and-branch model a computer can solve?

<details><summary>8 sections · 5 figures</summary>

- **17.1** Per-unit quantities
- **17.2** Base values
- **17.3** Impedance conversion
- **17.4** Single-line diagrams
- **17.5** Equipment models
- **17.6** Network reduction
- **17.7** Bus and branch representation
- **17.8** System-data preparation

</details>

### 18. [Power-Flow Analysis](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-5-power-system-analysis/18-power-flow-analysis.md)

> What is specified and what is unknown at each bus, and why does specifying power make the network equations nonlinear?
>
> How do the Gauss–Seidel, Newton–Raphson and fast-decoupled methods solve them, and how fast?
>
> How are voltage profiles and reactive power read from the solution and managed in practice?

<details><summary>9 sections · 6 figures</summary>

- **18.1** Bus classifications
- **18.2** Power-balance equations
- **18.3** Load-flow formulation
- **18.4** Gauss–Seidel method
- **18.5** Newton–Raphson method
- **18.6** Fast-decoupled load flow
- **18.7** Voltage profiles
- **18.8** Reactive-power management
- **18.9** Convergence and interpretation

</details>

### 19. [Fault Analysis](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-5-power-system-analysis/19-fault-analysis.md)

> How large is the current when a network is short-circuited, and how does it change in the first few cycles?
>
> How are unbalanced faults (one phase to earth, two phases together) calculated with balanced-network tools?
>
> What ratings must breakers, cables and switchgear have to survive the worst fault, and how is a fault found after it has been cleared?

<details><summary>8 sections · 6 figures</summary>

- **19.1** Short-circuit fundamentals
- **19.2** Symmetrical faults
- **19.3** Symmetrical components
- **19.4** Sequence networks
- **19.5** Unsymmetrical faults
- **19.6** Fault-current calculation
- **19.7** Equipment fault ratings
- **19.8** Fault-location concepts

</details>

### 20. [Power-System Stability](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-5-power-system-analysis/20-power-system-stability.md)

> Will the generators stay in synchronism after a fault, and how fast must the fault be cleared?
>
> How much more load can a network carry before its voltage collapses, and how far can the frequency fall after losing a large generator?
>
> How are stability margins measured, improved and checked by simulation?

<details><summary>9 sections · 6 figures</summary>

- **20.1** Rotor-angle stability
- **20.2** Small-signal stability
- **20.3** Transient stability
- **20.4** Voltage stability
- **20.5** Frequency stability
- **20.6** Disturbance response
- **20.7** Stability margins
- **20.8** Stability improvement
- **20.9** Simulation and interpretation

</details>

## Part VI — Transmission, Distribution, and Protection

Part V treated the power system as a network of per-unit impedances. Part VI looks at the hardware those impedances stand for and the equipment that keeps it safe. A transmission line is a set of conductors on towers whose geometry fixes its reactance, charging and corona. A distribution feeder is a radial chain of cables, transformers and loads whose end voltage sags every evening and, increasingly, rises at noon when rooftop solar exports. Protection is the system of instrument transformers, relays, breakers and fuses that must find a fault within tens of milliseconds and remove only the faulted part. High-voltage engineering is the discipline that keeps insulation intact against lightning, switching surges and decades of electrical stress. One idea links the four chapters: every component must carry normal power efficiently and survive its abnormal duty (fault current, overvoltage, lightning) without endangering people or the network.

*Part opener:* [`part-6-transmission-distribution-and-protection/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-6-transmission-distribution-and-protection/README.md)

### 21. [Transmission Lines](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-6-transmission-distribution-and-protection/21-transmission-lines.md)

> How do the conductors and the tower geometry fix a line's resistance, inductance and capacitance?
>
> How much power can a line of given length carry, at what voltage regulation and efficiency, and how is it compensated?
>
> When should power be transmitted as high-voltage AC, and when as HVDC?

<details><summary>10 sections · 6 figures</summary>

- **21.1** Line parameters
- **21.2** Resistance, inductance, and capacitance
- **21.3** Short, medium, and long line models
- **21.4** Voltage regulation
- **21.5** Efficiency
- **21.6** Ferranti effect
- **21.7** Corona
- **21.8** Compensation
- **21.9** High-voltage AC transmission
- **21.10** HVDC fundamentals

</details>

### 22. [Distribution Systems](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-6-transmission-distribution-and-protection/22-distribution-systems.md)

> How are distribution networks laid out, and why does a utility choose radial, ring or meshed operation for a given load?
>
> How much voltage and energy is lost along a feeder, how is the voltage held inside its statutory band, and what changes when distributed generation reverses the power flow?

<details><summary>9 sections · 6 figures</summary>

- **22.1** Distribution architectures
- **22.2** Radial and ring systems
- **22.3** Distribution transformers
- **22.4** Feeder analysis
- **22.5** Voltage drop
- **22.6** Distribution losses
- **22.7** Voltage regulation
- **22.8** Distributed generation
- **22.9** Distribution planning

</details>

### 23. [Power-System Protection](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-6-transmission-distribution-and-protection/23-power-system-protection.md)

> How does a protection system detect a fault, decide whether it is inside its own zone, and remove it without tripping anything healthy?
>
> How are relays, fuses, circuit breakers and instrument transformers chosen and set so that protection is fast, sensitive and selective at the same time?

<details><summary>10 sections · 6 figures</summary>

- **23.1** Protection principles
- **23.2** Overcurrent protection
- **23.3** Differential protection
- **23.4** Distance protection
- **23.5** Earth-fault protection
- **23.6** Circuit breakers
- **23.7** Fuses and relays
- **23.8** Instrument transformers
- **23.9** Protection coordination
- **23.10** Selectivity and sensitivity

</details>

### 24. [High-Voltage Engineering](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-6-transmission-distribution-and-protection/24-high-voltage-engineering.md)

> Why does insulation fail, and how are the overvoltages from lightning and switching matched to the strength of every piece of equipment?
>
> How are high voltages generated, measured and applied in tests, and how is high-voltage work made safe?

<details><summary>9 sections · 6 figures</summary>

- **24.1** Dielectric breakdown
- **24.2** Partial discharge
- **24.3** Lightning and switching surges
- **24.4** Insulation coordination
- **24.5** Surge arresters
- **24.6** Grounding
- **24.7** High-voltage generation and measurement
- **24.8** High-voltage testing
- **24.9** Safety procedures

</details>

## Part VII — Power Quality and Grid Modernization

Parts IV to VI built the power system of the twentieth century: large synchronous generators, transmission, one-way distribution to passive customers, and protection. This part deals with what has changed. Customers' loads are now dominated by power electronics that distort current and are sensitive to brief disturbances; generation is moving to inverter-connected wind, solar and storage, much of it on distribution feeders and behind customers' meters; the network is wrapped in sensors, communication links and software that let it observe and control itself; and energy use itself has become something to be measured, managed and reduced. The common thread is that delivering energy is no longer enough. The quality of the voltage waveform, the behaviour of inverters in the first second after a fault, the flexibility of demand and the efficiency of use are now engineering quantities with limits, standards, measurements and costs of their own.

*Part opener:* [`part-7-power-quality-and-grid-modernization/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-7-power-quality-and-grid-modernization/README.md)

### 25. [Power Quality](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-7-power-quality-and-grid-modernization/25-power-quality.md)

> What are the standard ways in which supply voltage departs from the ideal sinusoid, and what limits do standards set on each?
>
> How are disturbances such as harmonics, sags, flicker and unbalance predicted from network data, and how are they measured and mitigated at the source, in the network or at the sensitive load?

<details><summary>9 sections · 5 figures</summary>

- **25.1** Voltage variation
- **25.2** Frequency variation
- **25.3** Harmonics
- **25.4** Flicker
- **25.5** Transients
- **25.6** Voltage sags and swells
- **25.7** Unbalance
- **25.8** Power-factor correction
- **25.9** Measurement and mitigation

</details>

### 26. [Smart Grids](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-7-power-quality-and-grid-modernization/26-smart-grids.md)

> What does it take, in sensors, communications and software, for a power network to observe and control itself down to the customer level?
>
> How do distributed resources, microgrids and flexible demand change the way the grid is operated, and what new risks, from cyberattack to loss of observability, come with that change?

<details><summary>10 sections · 5 figures</summary>

- **26.1** Smart-metering systems
- **26.2** Grid communication
- **26.3** Distributed energy resources
- **26.4** Microgrids
- **26.5** Demand response
- **26.6** Grid automation
- **26.7** Grid observability
- **26.8** Energy management systems
- **26.9** Cybersecurity fundamentals
- **26.10** Resilience

</details>

### 27. [Grid Integration of Renewable Energy](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-7-power-quality-and-grid-modernization/27-grid-integration-of-renewable-energy.md)

> How does a grid-connected inverter synchronise to the grid and control the active and reactive power it delivers, and what do grid codes require it to do in normal operation and during disturbances?
>
> What limits the share of inverter-based generation a power system can accept, and how do frequency support, voltage support, storage and forecasting push that limit back?

<details><summary>10 sections · 6 figures</summary>

- **27.1** Grid-connected inverters
- **27.2** Synchronization
- **27.3** Active and reactive power control
- **27.4** Grid-code fundamentals
- **27.5** Anti-islanding
- **27.6** Frequency support
- **27.7** Voltage support
- **27.8** Storage coordination
- **27.9** Forecasting
- **27.10** Renewable penetration limits

</details>

### 28. [Energy Efficiency and Management](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-7-power-quality-and-grid-modernization/28-energy-efficiency-and-management.md)

> How do we find out where the energy in a plant, building or network actually goes, and which of the losses are worth removing?
>
> How are savings measured, valued over the life of the equipment and sustained once the project team has gone home?

<details><summary>10 sections · 6 figures</summary>

- **28.1** Energy auditing
- **28.2** Load profiles
- **28.3** Demand management
- **28.4** Industrial energy efficiency
- **28.5** Motor efficiency
- **28.6** Power-factor correction
- **28.7** Energy monitoring
- **28.8** Loss reduction
- **28.9** Life-cycle energy cost
- **28.10** Efficiency improvement strategies

</details>

## Part VIII — Electrical Safety and Engineering Practice

The first seven parts of this book followed energy from the magnetic field of a machine, through generators, storage, networks and protection, to the quality and management of the supply. Part VIII answers the questions of the engineer who must put a real installation into service and keep it there: will anyone be hurt by it, and will it do what it was designed to do for the next thirty years? Every result of the earlier parts reappears here as a design input or a safety limit. The fault current of Chapter 19 sets the arc-flash energy at a switchboard and the breaking capacity of the breaker in front of it. The protection characteristics of Chapter 23 set how long a person is exposed to a touch voltage and how long an arc burns. The grounding of Chapter 24 decides whether a fault becomes a shock. The losses of Chapter 28 decide which cable size is economic. Safety and design are the two places where the whole book is applied at once.

*Part opener:* [`part-8-electrical-safety-and-engineering-practice/README.md`](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-8-electrical-safety-and-engineering-practice/README.md)

### 29. [Electrical Safety](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-8-electrical-safety-and-engineering-practice/29-electrical-safety.md)

> How much current, for how long, injures a person, and how much arc energy burns one?
>
> Which installation measures and working practices keep those quantities below their limits, and how is the remaining risk assessed?

<details><summary>9 sections · 6 figures</summary>

- **29.1** Shock hazards
- **29.2** Arc-flash hazards
- **29.3** Grounding and bonding
- **29.4** Protective devices
- **29.5** Overcurrent protection
- **29.6** Isolation and lockout
- **29.7** Safe testing
- **29.8** Electrical installation safety
- **29.9** Hazard assessment

</details>

### 30. [Electrical System Design](https://github.com/The-Studio-of-Sadiq/Electrical-Energy-and-Machines/blob/main/part-8-electrical-safety-and-engineering-practice/30-electrical-system-design.md)

> How is a complete installation designed from a list of loads: which transformer, which generator, which cables, which protective devices, which earthing?
>
> How does the designer prove — to a client, an inspector and a future engineer — that every one of those choices is safe, economical and compliant?

<details><summary>10 sections · 6 figures</summary>

- **30.1** Load estimation
- **30.2** Transformer selection
- **30.3** Generator selection
- **30.4** Equipment ratings
- **30.5** Cable sizing
- **30.6** Voltage-drop calculations
- **30.7** Protection selection
- **30.8** Grounding design
- **30.9** Design documentation
- **30.10** Standards and compliance

</details>

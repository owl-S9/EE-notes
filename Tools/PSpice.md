# PSpice Cheat Sheet
> A practical reference for schematic design and circuit simulation using OrCAD Capture / PSpice.

- [🔄 General Workflow](#general-workflow)
- [⌨️ General Shortcuts](#general-shortcuts)
- [📐 Schematic](#schematic)
- [📊 Simulation Profile](#simulation-profile)
- [🔍 PSpice Probe](#pspice-probe)
- [⚠️ Common Problems](#common-problems)
- [💡 Keep in Mind](#keep-in-mind)

<br>

<a id="general-workflow"></a>
# 🔄 General Workflow

### Circuit Design & Simulation

1. **Create Project**
   - File → New → Project
   - Select `Analog or Mixed A/D`.
   - Choose project name and location.

2. **Create Schematic**
   - Place components.
   - Connect components using wires.
   - Add Ground.
   - Set component values.
   - Add required simulation markers.

3. **Check the Circuit**
   - Check for missing connections.
   - Verify component values and polarities.
   - Make sure the circuit has a valid ground reference.

4. **Create Simulation Profile**
   - PSpice → New Simulation Profile.
   - Select the analysis type.
   - Configure simulation parameters.

5. **Run Simulation**
   - PSpice → Run.
   - View the results in Probe.

6. **Analyze Results**
   - Add traces.
   - Examine voltage and current waveforms.
   - Use cursors to measure values.
   - Compare simulation results with theoretical calculations.

<br>

<a id="general-shortcuts"></a>
# ⌨️ General Shortcuts

| Shortcut | Function |
|---|---|
| `Ctrl + N` | New |
| `Ctrl + O` | Open |
| `Ctrl + S` | Save |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` | Redo |
| `Ctrl + C` | Copy |
| `Ctrl + V` | Paste |
| `Ctrl + X` | Cut |
| `Delete` | Delete selected object |
| `Esc` | Cancel current operation |
| `R` | Rotate selected component (in placement context) |
| `F4` | Repeat last command (where supported) |

> Some shortcuts are context-dependent. You can check or customize them through the application's menu and keyboard shortcut settings.

<br>

<a id="schematic"></a>
# 📐 Schematic

## 1. Place Components

- `Place → Part`
- Search for a component by name.
- Select the required library and component.
- Place it on the schematic.

Common components:

| Component | Description |
|---|---|
| R | Resistor |
| C | Capacitor |
| L | Inductor |
| D | Diode |
| Q | BJT |
| M | MOSFET |
| VDC | DC Voltage Source |
| VAC | AC Voltage Source |
| VSIN | Sinusoidal Voltage Source |
| IDC | DC Current Source |
| GND | Ground |

## 2. Connect Components

- `Place → Wire`
- Connect component pins.
- Press `Esc` to finish wiring.

**Important:**
- A wire connection must reach the component pin.
- Connected wires should form a valid electrical junction.
- Crossing wires are not necessarily connected.
- Check junction dots when wires intersect.

## 3. Ground

- `Place → Ground`
- Select the appropriate ground symbol.
- Connect it to the reference node.

**Important:**
- PSpice requires a reference ground.
- The usual simulation reference is `0` (often shown as `0/GND_ANALOG` in the library).
- A circuit without a valid reference node may fail to simulate.

## 4. Component Properties

- Double-click a component to open its properties.
- Set values such as:
  - Resistance
  - Capacitance
  - Inductance
  - Source voltage
  - Frequency
  - Transistor model parameters

### Common Value Notation

| Suffix | Meaning | Example |
|---|---|---|
| `T` | Tera | 1T |
| `G` | Giga | 1G |
| `MEG` | Mega | 1MEG |
| `K` | Kilo | 1K |
| `M` | Milli | 1m |
| `U` | Micro | 1u |
| `N` | Nano | 1n |
| `P` | Pico | 1p |

> Important: In SPICE, `M` means milli, not mega. Use `MEG` for mega.

## 5. Net Alias

- `Place → Net Alias`
- Assign a name to a wire.
- Useful for identifying important nodes.

Examples:
- `Vin`
- `Vout`
- `Vcc`
- `Base`
- `Collector`

## 6. Simulation Markers

Markers help you observe circuit variables in Probe.

Common markers:

| Marker | Function |
|---|---|
| Voltage Level | Measure node voltage |
| Current into Pin | Measure current through a component pin |
| Voltage Differential | Measure voltage difference between two nodes |

Usually accessible through:

`PSpice → Markers`

**Tip:** Place voltage markers on nodes and current markers on the appropriate component pins.

<br>

<a id="simulation-profile"></a>
# 📊 Simulation Profile

A Simulation Profile defines how PSpice analyzes the circuit.

Create one using:

`PSpice → New Simulation Profile`

You can edit it later through:

`PSpice → Edit Simulation Profile`

## 1. Bias Point

**Purpose:** Calculate the DC operating point of the circuit.

- Calculates node voltages.
- Calculates branch currents.
- Determines the operating point of nonlinear components.
- Does not produce a time-dependent waveform.

**Use cases:**
- DC circuit analysis.
- Transistor biasing.
- Finding the operating point of a BJT or MOSFET.

## 2. Time Domain (Transient)

**Purpose:** Analyze how circuit variables change over time.

Important settings:

| Parameter | Description |
|---|---|
| Run to time | Total simulation duration |
| Start saving data after | Time after which results are saved |
| Maximum step size | Maximum time interval between simulation points |

Example:

```text
Run to time:       10ms
Start saving:      0
Maximum step size: 10us
```

**Use cases:**
- Capacitor charging and discharging.
- RC and RL circuits.
- RLC transient response.
- Rectifiers.
- Amplifier waveforms.
- Sinusoidal signals.

## 3. AC Sweep / Noise

**Purpose:** Analyze the frequency response of a circuit using small-signal AC analysis.

Important settings:

| Parameter | Description |
|---|---|
| Sweep Type | Linear, Logarithmic or Decade/Octave |
| Start Frequency | Initial frequency |
| End Frequency | Final frequency |
| Points per Decade | Number of points per frequency decade |

Example:

```text
Sweep Type:       Decade
Start Frequency:  10Hz
End Frequency:   1MHz
Points/Decade:    100
```

**Use cases:**
- Frequency response.
- Bode plots.
- Filter analysis.
- Gain and phase response.
- Cutoff frequency.

> AC Sweep uses the AC magnitude and phase specified in the source's AC properties. A transient `VSIN` amplitude alone does not define the AC analysis input.

## 4. DC Sweep

**Purpose:** Analyze how circuit behavior changes when a DC source or parameter is varied.

Important settings:

| Parameter | Description |
|---|---|
| Sweep Variable | Voltage source, current source or supported parameter |
| Sweep Type | Linear, Logarithmic or other supported sweep |
| Start Value | Initial value |
| End Value | Final value |
| Increment | Step size |

Example:

```text
Sweep Variable: V1
Start Value:    0V
End Value:      10V
Increment:      0.1V
```

**Use cases:**
- Diode I-V characteristics.
- Transistor characteristic curves.
- Transfer characteristics.
- Finding operating regions.

## 5. Monte Carlo / Worst Case

These analyses are used to investigate how component tolerances and variations affect circuit behavior.

- **Monte Carlo:** Repeats simulations using randomized component variations.
- **Worst Case:** Evaluates circuit behavior under specified worst-case component variations.

Useful for:
- Tolerance analysis.
- Robustness testing.
- Checking whether a circuit still meets its specifications.

<br>

<a id="pspice-probe"></a>
# 🔍 PSpice Probe

After running a simulation, the Probe window displays the results.

### Common Operations

| Operation | Function |
|---|---|
| Add Trace | Add a voltage or current waveform |
| Delete Trace | Remove a waveform |
| Cursor | Measure values on a waveform |
| Zoom | Zoom into a selected region |
| Trace → Add Trace | Select variables to display |

### Common Expressions

| Expression | Meaning |
|---|---|
| `V(OUT)` | Voltage at node OUT |
| `V(IN)` | Voltage at node IN |
| `V(OUT,IN)` | Voltage difference between OUT and IN |
| `I(R1)` | Current through resistor R1 |
| `DB(V(OUT))` | Voltage magnitude in dB |
| `P(R1)` | Power associated with resistor R1 (where supported) |

### Important Notes

- Voltage is measured relative to ground unless two nodes are specified.
- Current direction depends on the reference direction defined by the component.
- A negative current does not necessarily mean an error.
- Always check the units and scale of the graph.

<br>

<a id="common-problems"></a>
# ⚠️ Common Problems


| Problem | Possible Cause |
|---|---|
| No ground reference | Missing or incorrect PSpice ground |
| Floating node | Unconnected circuit node |
| No simulation results | Incorrect profile or simulation setup |
| Convergence error | Difficult nonlinear operating point |
| Missing model | Component model unavailable |
| Unexpected voltage | Incorrect wiring or component value |
| No current waveform | Incorrect current marker placement |
| AC Sweep gives unexpected results | Incorrect AC source magnitude or phase |

### Before Running a Simulation

- [ ] All components are connected correctly.
- [ ] A valid ground reference exists.
- [ ] Component values are correct.
- [ ] Source properties are configured.
- [ ] Simulation profile is appropriate.
- [ ] Required markers are placed.
- [ ] No important simulation errors remain.

<br>

<a id="keep-in-mind"></a>
# 💡 Keep in Mind

- **Bias Point:** What is the DC operating point?
- **Transient:** How does the circuit change over time?
- **AC Sweep:** How does the circuit behave at different frequencies?
- **DC Sweep:** How does the circuit respond when a DC value changes?
- **Monte Carlo:** How do component variations affect the circuit?

### Remember

| Analysis | Main Question |
|---|---|
| Bias Point | What are the DC voltages and currents? |
| Transient | What happens over time? |
| AC Sweep | What happens across frequency? |
| DC Sweep | What happens when an input changes? |
| Monte Carlo | How do tolerances affect the results? |

**Design → Configure → Simulate → Observe → Analyze**

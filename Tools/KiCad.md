# KiCad Cheat Sheet
> A practical cheat sheet for KiCad schematic and PCB design.

- [[1] 🔄 General Workflow](#1--general-workflow)
- [[2] 🔥 Shortcuts](#2--shortcuts)
- [[3] 🐞 ERC & DRC](#3--erc--drc)
- [[4] 🧠 Concepts — Schematic](#4--concepts--schematic)
- [[5] 🧠 Concepts — PCB](#5--concepts--pcb)
  
<br>

# [1] 🔄 General Workflow

```text
Idea / Circuit
      ↓
Schematic
      ↓
Assign Footprints
      ↓
     ERC
      ↓
PCB Setup
      ↓
Board Edge
      ↓
Component Placement
      ↓
   Routing
      ↓
Copper Zones / Ground Plane
      ↓
     DRC
      ↓
3D Check
      ↓
BOM + Gerber + Drill Files
      ↓
PCB Manufacturing
```

## Schematic

```text
Place Symbols
     ↓
Wire Components
     ↓
Add Power Symbols
     ↓
Add Labels
     ↓
Check Connections
     ↓
    ERC
     ↓
Assign Footprints
```

## PCB

```text
Update PCB from Schematic
     ↓
Set Board Stackup / Design Rules
     ↓
Draw Board Edge
     ↓
Place Components
     ↓
Route Tracks
     ↓
Add Vias / Copper Zones
     ↓
    DRC
     ↓
 3D Check
     ↓
Generate Gerbers
```

<br>

# [2] 🔥 Shortcuts

## 2.1 Schematic

| Key | Function |
|---|---|
| `A` | Place Symbol |
| `W` | Start Wire |
| `P` | Place Power Symbol |
| `L` | Place Local Net Label |
| `Ctrl + L` | Place Global Label |
| `Q` | Place No Connect |
| `M` | Move |
| `G` | Drag |
| `R` | Rotate |
| `X` | Break Wire |
| `Delete` | Delete |
| `E` | Edit Properties |
| `C` | Copy |
| `Ctrl + D` | Duplicate |
| `Esc` | Cancel current operation |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo |
| `F` | Flip |
| `B` | Place Bus |
| `Z` | Place Bus Entry |
| `K` | Place Junction |

> Shortcuts can vary depending on KiCad version, platform, and custom key bindings.

<br>

## 2.2 PCB Editor

| Key | Function |
|---|---|
| `A` | Add Footprint |
| `X` | Route Track |
| `V` | Place Via while routing |
| `M` | Move |
| `G` | Drag |
| `R` | Rotate |
| `E` | Properties |
| `F` | Flip |
| `Delete` | Delete |
| `B` | Refill Copper Zones |
| `Esc` | Cancel current operation |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo |

> PCB shortcuts are context-sensitive and may vary by KiCad version and custom key bindings.

<br>

# [3] 🐞 ERC & DRC

## ERC — Electrical Rules Check

> ERC checks the electrical logic and connections of the schematic.

ERC mainly checks whether the **types of electrical pins and their connections make sense**.

### ERC Can Detect

```text
Unconnected pins
       ↓
Unexpected connections
       ↓
Power input without a power source
       ↓
Output connected to output
       ↓
Missing / suspicious connections
       ↓
Other electrical rule violations
```

note: A `PWR_FLAG` can tell ERC that the Net is being driven by a power source.

### Important

```text
ERC ≠ Simulation
```

ERC does not prove that the circuit works electrically.

It checks the **electrical structure and pin relationships** of the schematic.

### ERC Checklist

- [ ] All required pins are connected
- [ ] Intentionally unused pins have `No Connect`
- [ ] Power pins are correctly connected
- [ ] Power sources are correctly represented
- [ ] `PWR_FLAG` is used only when appropriate
- [ ] No unintended output-to-output connections
- [ ] No accidental floating inputs
- [ ] Warnings are understood, not blindly ignored

<br>

## DRC — Design Rules Check

> DRC checks whether the PCB layout follows the physical and manufacturing rules.

### DRC Can Detect

```text
Track too close to another track
       ↓
Track too close to board edge
       ↓
Clearance violations
       ↓
Unconnected Nets
       ↓
Incorrect / incomplete routing
       ↓
Footprint issues
       ↓
Manufacturing rule violations
```

### DRC Checklist

- [ ] Board Edge is correctly defined
- [ ] Track widths are valid
- [ ] Clearances are valid
- [ ] Vias follow design rules
- [ ] Copper zones are valid
- [ ] No unintended shorts
- [ ] No unrouted connections
- [ ] Silkscreen does not overlap important pads
- [ ] Manufacturing constraints are respected
- [ ] All DRC violations are understood

<br>

# [4] 🧠 Concepts — Schematic

## Net Label

A Net Label gives a name to a Net.

KiCad can treat both part of network as the same Net when they are within the appropriate scope.

<br>

## Global Label

A Global Label gives a Net a project-wide scope.

Useful when signals need to connect across different schematic sheets.

```text
Sheet A
────────
SDA


Sheet B
────────
SDA
```

Global Labels can establish the intended connection between them.

```text
Net Label
    ↓
Local scope

Global Label
    ↓
Project-wide scope
```

<br>

## Power Symbol / Power Port

A Power Symbol represents a power Net such as GND, +5V, +3V3, VCC, etc.

Examples:

```text
GND
+5V
+3V3
VCC
VBAT
```

Power symbols also carry electrical information used by ERC.

<br>

## PWR_FLAG

PWR_FLAG tells ERC that a Power Net is being driven by a power source.

note:

- PWR_FLAG does not generate voltage
- PWR_FLAG does not provide current
- PWR_FLAG is not a physical component
- PWR_FLAG mainly provides information to ERC

<br>

## No Connect

No Connect means a pin is intentionally left unconnected.

Use it when a pin is intentionally unused.

Do not use `No Connect` to hide a connection that should actually exist.

<br>

## Junction

A Junction indicates that wires at an intersection are electrically connected.

<br>

## Bus

A Bus is a graphical way to group multiple related Nets.

A Bus is **not normally one electrical Net**.

It represents a group of Nets.

Bus ≠ Electrical short

The individual Nets remain separate.

You should add entry wire bus to connected wires to bus.

To label Bus wire, press net label and call it `D[1..6]` (it's bus format label).

Notice that you should label wires connected to bus like D1, D2, D3 ...

Then you can unfold wire from bus by right clicking on bus wire.

<br>

## Connector

A Connector is an interface between the PCB and external components or systems.

<br>

## Symbol vs Footprint

### Symbol

Represents the component electrically.

```text
Schematic
   ↓
Symbol
```

### Footprint

Represents the physical dimensions and pads of the component.

```text
PCB
 ↓
Footprint

Example:
Resistor Symbol
      ↓
0805 Footprint
```

<br>

# [5] 🧠 Concepts — PCB

## Layer

A PCB layer is a physical or logical layer used to construct and document the PCB.

Common layers include:

```text
F.Cu          → Front Copper
B.Cu          → Back Copper

F.Silkscreen  → Front Silkscreen
B.Silkscreen  → Back Silkscreen

F.Mask        → Front Solder Mask
B.Mask        → Back Solder Mask

Edge.Cuts     → Board outline
```

<br>

## F.Cu

Front copper layer.

Used for:
- Tracks
- Copper pours
- Pads

<br>

## B.Cu

Back copper layer.

Used for routing on the back side of the PCB.

<br>

## Edge.Cuts

Edge.Cuts defines the physical boundary of the PCB.

The boundary should normally be a **closed shape**.

<br>

## Track

A copper trace that electrically connects PCB pads and vias.

Track width is an important design parameter.

It depends on factors such as:
- Current
- Copper thickness
- Temperature rise
- Manufacturer capabilities
- Signal requirements

<br>

## Via

> A via electrically connects copper layers.

```text
F.Cu
──────●──────
      │
      │ Via
      │
──────●──────
B.Cu
```

Vias are especially useful when routing between F.Cu and B.Cu

<br>

## Copper Zone

A Copper Zone is a large area of copper assigned to a Net.

Common example is GND Zone

A GND zone can create a large ground plane.

After creating or changing a zone, refill it with `B`

<br>

## Ground Plane

A large copper area connected to GND.

Benefits can include:

- Lower ground impedance
- Easier grounding
- Better return-current paths
- Reduced routing complexity
- Potentially improved EMI behavior

For many 2-layer boards:

```text
F.Cu → Signals + Power
B.Cu → Mostly GND plane

A common approach, not a universal rule.
```

<br>

## Clearance

Minimum allowed distance between PCB objects.

Clearance rules are normally defined in the PCB Design Rules.

<br>

## Design Rules

Rules that define what the PCB layout is allowed to contain.

Examples:

```text
Minimum Track Width
Minimum Clearance
Minimum Via Size
Minimum Drill Size
Copper-to-Edge Clearance
```

Design rules should match the requirements of the PCB manufacturer.

<br>

## Pad

A copper area on a footprint used to electrically and/or mechanically connect a component.

Pads can be:

```text
SMD
Through-Hole
```

<br>

## Silkscreen

Printed markings on the PCB used for identification and assembly information.

Common examples:

```text
Component reference
Pin 1 indicator
Polarity indicator
Logo
Labels
```

<br>

## 3D Viewer

KiCad's 3D Viewer allows visual inspection of the physical PCB.

Useful for checking:

- Component orientation
- Mechanical placement
- Board shape
- Connector positions
- Component collisions

3D inspection does **not replace DRC**.


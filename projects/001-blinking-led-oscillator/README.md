# Project 001 — Blinking LED oscillator

## Overview

A transistor-based blinking LED oscillating circuit built on a breadboard.

## Components

- NPN Transistors
- Resistors
- Capacitors
- LEDs
- Tactile push buttons
- Breadboard
- Jumper wires

No component values or measurements have been supplied for this document.

## Schematic

- Schematic file: [View Schematic](https://github.com/EELPC/EELPC-Portfolio/blob/main/projects/001-blinking-led-oscillator/Oscillating%20LED%20Circuit%20Schematic.kicad_sch)
- Notes: Only the oscillating LED circuit with tactile buttons was implemented. The file also includes an oscillating circuit with a capacitor, which was not implemented.

## Simulation

- Simulator and version: [Add if used]
- Simulation files: [Add file or link if available]
- Setup and results: [Document verified outcomes]

## Build

The project was built on a breadboard using the components listed above.

- Build notes:
The construction of the transistor-based LED switching circuit was carried out in stages to ensure that each section functioned correctly before proceeding to the next.

***Step 1: Construction of the First LED Circuit;***

We began by assembling a single LED circuit on the breadboard using an NPN transistor, an LED, resistors and connecting wires.
After completing the connections, power was applied to verify the circuit's operation.

**Observation:** The LED circuit worked successfully.

***Step 2: Replication of the Circuit;***

After confirming that the first circuit worked, we replicated the same arrangement on the other side of the breadboard.
This produced two separate LED switching circuits, each with its own transistor, LED and associated resistors.
Both circuits were powered and verified.

**Observation:** Both LED circuits worked successfully.

***Step 3: Integration of Push-Button Switches;***

Two tactile push-button switches were introduced into the circuit and connected to the transistor control sections.
The switches were incorporated to control the switching behaviour of the corresponding transistors.

***Step 4: Completion of the Circuit;***

After integrating the switches, we completed the circuit connections and prepared the assembled prototype for functional testing.

- Build photos: [Build image 1](https://github.com/EELPC/EELPC-Portfolio/blob/main/projects/001-blinking-led-oscillator/Build%20Image%201.jpeg)
- Changes from the schematic or simulation: The Oscillating LED circuit that uses a capacitor was not implemented, only the circuit using tactile buttons was built

## Testing

- Test video: [Test video 1](https://github.com/EELPC/EELPC-Portfolio/blob/main/projects/001-blinking-led-oscillator/Test%20Video%201.mp4)
- Observations:
  
  i) Both LED circuits operated successfully when powered.

  ii) Each push button controlled its corresponding transistor switching section.

  iii) Applying a control signal to a transistor base caused the associated LED to switch OFF.
  
- Measurements and equipment:

  Multimeter, 
  Supply Voltage - 5V

- Result: 

  Successful construction of two functional LED circuits.

  Successful integration of two push-button switches.

  Demonstrated transistor-based LED switching.

  Overall circuit functionality verified.

## Lessons learned

[Add lessons confirmed by the project contributors.]

## Challenges

[Add challenges and how they were addressed.]

## PCB design

**NOT APPLICABLE** — this project was built on a breadboard.

## 3D models

**NOT APPLICABLE** — no 3D model is part of this project.

## Fabrication

**NOT APPLICABLE** — no PCB or other fabricated part is part of this project.

## Contributors

| Member | Contribution |
| --- | --- |
| Lucas Abena | Schematic diagram, Build documentation and Build media |

## Status

Completed ✅

## Supporting folders

- [Shared assets](../../assets/README.md)
- [Shared resources](../../resources/README.md)

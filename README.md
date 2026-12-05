# 5V to 3.3V Voltage Regulator

A custom-designed 5V to 3.3V linear voltage regulator PCB developed using KiCad. The board uses the AP2112K-3.3 low-dropout (LDO) regulator to provide a regulated 3.3V supply from a 5V input.

The project covers schematic design, component selection, PCB layout, manufacturing, SMD assembly, and hardware testing.

## Project Overview

The purpose of this project was to design and manufacture a compact voltage regulator module capable of converting a 5V supply into a stable 3.3V output.

The PCB was designed as a two-layer board, using surface-mount components and a ground copper plane to provide a compact layout and low-impedance ground connection.

## Features

- 5V DC input
- Regulated 3.3V output
- AP2112K-3.3 LDO voltage regulator
- USB-C power input
- Surface-mount component design
- Two-layer PCB
- Ground copper plane
- Input and output filtering
- Hand-assembled and hardware-tested

## Technical Specifications

| Parameter | Specification |
|---|---|
| Input Voltage | 5V DC |
| Output Voltage | 3.3V DC |
| Regulator IC | AP2112K-3.3 |
| Regulator Package | SOT-23-5 |
| Regulation Type | Linear LDO |
| Input Connector | USB-C |
| PCB Layers | 2 |
| Component Type | SMD |
| Passive Component Sizes | 0603–0805 |
| Design Software | KiCad |
| PCB Manufacturer | JLCPCB |
| Output Voltage (Measured) | 3.302V |

## Hardware Design

### Voltage Regulation

The circuit uses the AP2112K-3.3 low-dropout linear voltage regulator.

The regulator converts the 5V input supply into a regulated 3.3V output.

As a linear regulator, the voltage difference between input and output is dissipated as heat.

The approximate power dissipation is:

\[
P_{D}=(V_{IN}-V_{OUT})\times I_{OUT}
\]

For a 5V input and 3.3V output:

| Output Current | Power Dissipation |
|---|---|
| 50mA | 0.085W |
| 100mA | 0.17W |
| 300mA | 0.51W |
| 600mA | 1.02W |

Thermal performance depends on PCB copper area, ambient temperature, and operating conditions. The maximum usable output current of the assembled board has not yet been characterized.

### PCB Layout

The PCB uses a two-layer construction:

- Top layer: Component placement and signal routing.
- Bottom layer: Ground copper plane.

The design uses surface-mount components to reduce board size and keep connections compact.

The ground plane provides a common return path and helps reduce ground impedance.

## PCB Design

### Schematic

![PCB Front](Images/schematic.png)

### PCB Layout

| PCB Front | PCB Back |
|---|---|
| ![PCB Front](Images/pcv_front.png) | ![PCB Back](Images/pcb_back.png) |

### 3D Visualization

![PCB Front](Images/pcb_3d.png)

## Bill of Materials (BOM)

| Component | Description | Part Number |
|---|---|---|
| U1 | 3.3V LDO Regulator | AP2112K-3.3TRG1 |
| C1–C* | Input/Output Capacitors | Refer to schematic |
| J1 | USB-C Connector | Refer to schematic |

Refer to the KiCad schematic for the complete component values and connections.

## Manufacturing and Assembly

The PCB was manufactured by JLCPCB.

Components were assembled manually using:

- Pinecil V2 soldering iron
- Lead-free solder
- 0603–0805 SMD components

The board was assembled and inspected before electrical testing.

![PCB Front](Images/pcb_test1.jpg) ![PCB Back](Images/pcb_test2.jpg)

## Testing and Validation

The assembled PCB was tested using a multimeter.

![PCB Front](Images/pcb_test3.jpg)

### Output Voltage Measurement

| Parameter | Value |
|---|---|
| Input Voltage | 5V |
| Expected Output | 3.3V |
| Measured Output | 3.302V |
| Deviation | +0.002V |
| Result | Pass |

The measured output voltage was 3.302V, which is very close to the nominal 3.3V output.

### Load Testing

An LED with a 1kΩ series resistor was connected to the regulator output to verify basic operation under load.

The output remained operational during this test.

Further testing under different load conditions is required to characterize load regulation, output ripple, and thermal performance.

## Repository Contents

| File | Description |
|---|---|
| `.kicad_pro` | KiCad project configuration |
| `.kicad_sch` | Electrical schematic |
| `.kicad_pcb` | PCB layout |

## Future Improvements

- Characterize maximum continuous output current.
- Measure output ripple under different load conditions.
- Evaluate thermal performance at higher output currents.
- Perform load and line regulation measurements.
- Add more comprehensive test documentation.
- Document PCB revisions and improvements.

## Tools and Equipment

| Tool | Purpose |
|---|---|
| KiCad | Schematic and PCB design |
| JLCPCB | PCB manufacturing |
| Pinecil V2 | SMD soldering |
| FNIRSI 2C53T | Electrical measurements |

## Project Status

PCB manufactured, assembled, and basic output voltage verified.

Additional electrical and thermal characterization remains to be completed.

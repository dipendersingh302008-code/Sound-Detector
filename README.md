# Sound Detector — Custom PCB Design

A custom-designed sound detector PCB built around a microphone and an LM393 comparator circuit. The board is designed to detect sound signals and provide an output indication when the detected signal crosses a configured threshold.

## Demo Video

▶️ [Watch Project Demo](https://www.youtube.com/watch?v=PWUpOuOhq_U)

## Project Timelapse

▶️ [View Hack Club Timelapse](https://lapse.hackclub.com/timelapse/wapTY940EzJC)

## About the Project

Sound Detector is a custom PCB project designed to detect sound using a microphone and a comparator-based electronic circuit.

The PCB integrates a microphone, LM393 comparator, resistors, an LED indicator and connectors into a single board.

The project demonstrates practical PCB design, electronic component selection, circuit development and hardware assembly.

## Why I Built This Project

I wanted to build a sound detection circuit and learn how to design a custom PCB for a practical electronics application.

Through this project, I explored microphone interfacing, comparator circuits, component selection, PCB layout and the hardware manufacturing process.

## Working

1. The microphone receives sound from the surrounding environment.
2. It converts sound waves into an electrical signal.
3. The circuit processes the microphone signal.
4. The LM393 comparator compares the signal against a configured threshold.
5. The output indication depends on the circuit configuration and detected sound level.


## Hardware Components

- Electret microphone (GMI9767P-52DB)
- LM393 comparator
- 10kΩ adjustable trimmer resistor
- 10kΩ resistors
- 150Ω resistor
- 3mm LED
- 2-pin terminal connectors

## Bill of Materials (BOM)

The following table lists the components used in the PCB design with reference prices from LCSC.

| No. | Component | Quantity | LCSC Part Number | Unit Price (USD) | Total (USD) |
|---|---|---:|---|---:|---:|
| 1 | 3mm LED | 1 | Not specified | Pending | Pending |
| 2 | Microphone GMI9767P-52DB | 1 | [C234023](https://www.lcsc.com/product-detail/C234023.html) | 0.2198 | 0.2198 |
| 3 | 10kΩ Trimmer | 1 | [C118954](https://www.lcsc.com/product-detail/C118954.html) | 0.1908 | 0.1908 |
| 4 | 10kΩ Resistor | 4 | [C25804](https://www.lcsc.com/product-detail/C25804.html) | 0.0027 | 0.0108 |
| 5 | 150Ω Resistor | 1 | [C2907103](https://www.lcsc.com/product-detail/C2907103.html) | 0.0017 | 0.0017 |
| 6 | LM393 Comparator | 1 | [C2878752](https://www.lcsc.com/product-detail/C2878752.html) | Pending | Pending |
| 7 | 2-Pin Connector | 2 | [C424693](https://www.lcsc.com/product-detail/C424693.html) | 0.1853 | 0.3706 |

**Verified component subtotal: $0.7937 USD**

## How to Build Physically

1. Download the project files from this repository.
2. Open `BOM.csv` and identify the required components.
3. Purchase the components according to the BOM.
4. Upload the Gerber files to a PCB manufacturer.
5. Order the fabricated PCB.
6. Solder the components according to the schematic and PCB layout.
7. Inspect the assembled board and test the sound detection circuit.

## Project Preview

### 3D PCB Model

![Sound Detector 3D PCB](Images/3D.png)

### PCB Layout

![Sound Detector PCB Layout](Images/PCB_layout.png)

### Circuit Schematic

![Sound Detector Schematic](Images/sehematic.png)

## Repository Contents

- `BOM.csv` — Bill of Materials in CSV format.
- PCB design files — Editable PCB source files.
- Gerber files — PCB manufacturing files.
- Images — PCB layout, schematic and 3D preview.


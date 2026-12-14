# Automatic Ambient Light-Based LED Brightness Controller

An analog light-responsive hardware project using an LDR, BC547 NPN transistor, resistors, LED and DC supply. Academic electronics project at IIITDM Kurnool.

## Objective
Convert ambient light into a change in LED current without firmware or a microcontroller.

## Circuit and operation
The supplied reference schematic places the LDR between +9 V and the transistor base node, and R1 (50 kΩ) between that node and ground. R2 (500 Ω) and the LED are in series between +9 V and the collector. The emitter connects to ground. Increasing illumination reduces LDR resistance, increasing base drive and generally increasing LED current. In darkness the LED tends to dim or turn off. This is light-activated, not a dark-activated street lamp.

The unloaded divider voltage is V = 9 × R1 / (R1 + R_LDR). Actual base voltage is affected by transistor loading. With an assumed LED drop of 2 V and saturated VCE of 0.2 V, estimated LED current is (9 − 2 − 0.2)/500 = 13.6 mA. This is a calculation, not a measurement. Verify base current and add a suitable series base resistor before building; check BC547 pinout and LED polarity.

## Hardware evidence
![Original laboratory breadboard](hardware/Original_Photos/breadboard_testing.jpg)

![Laboratory instruments](hardware/Original_Photos/lab_setup.jpg)

## Illustrative reconstruction
![AI-generated conceptual breadboard](hardware/Illustrative_Prototype/annotated_breadboard.png)

The image above is AI-generated, not an actual photograph or a verified wiring guide. Its component placement and labels may differ from the reference. Use the connection table instead.

## Repository contents
- `hardware/`: six original lab/component photographs, converted to JPEG and oriented for viewing.
- `design/`: connection table and bill of materials.
- `hardware/Illustrative_Prototype/`: eight generated reference images; not wiring guides.
- `demonstration/`: two generated MP4 videos, not experimental evidence.
- `docs/`: technical project report.
- `testing/`: measurement template; no fabricated experimental values.

## Verification status
Photos document laboratory activity, but do not establish exact wiring, measured brightness, or successful end-to-end performance. No simulation or measured results were supplied. The original schematic was supplied as a third-party screenshot; its source URL is unknown. The screenshot is omitted from this public-release package; the report includes a redrawn topology.

## Applications and extensions
Light-responsive indicators, optical sensing demonstrations and analog lighting control. A future extension could use an ESP32, ADC and PWM for calibrated brightness regulation; this is not part of the documented implementation.

## Skills
Analog electronics, LDR sensing, BJT biasing, circuit analysis, breadboard prototyping and laboratory instrumentation.

## Documentation and demonstrations
- [Complete technical report](docs/Project_Report.pdf)
- [Design connections](design/connections.md)
- [Brightness adjustment video](demonstration/illustrative_brightness_adjustment.mp4) (generated)
- [Circuit testing video](demonstration/illustrative_circuit_testing.mp4) (generated)

## Functional block diagram
```mermaid
flowchart LR
 A[Ambient light] --> B[LDR and bias network] --> C[BC547 transistor] --> D[LED current and brightness]
```

# Automatic-Brightness-Controller-Using-LDR-BJT
An analog electronics project demonstrating automatic LED brightness control using an LDR, BC547 transistor and passive components. Includes circuit design, hardware prototype, theoretical calculations, demonstration media and project documentation.



# Automatic Brightness Controller Using LDR and BJT

Academic Engineering Project | Department of Electronics and Communication Engineering | Indian Institute of Information Technology, Design and Manufacturing (IIITDM) Kurnool.

| Parameter | Details |
|---|---|
| Developer | Sumit Kumar (124EC0014) |
| Institute | IIITDM Kurnool |
| Department | Electronics and Communication Engineering |
| Project Domain | Analog Electronics and Hardware Design |
| Project Type | Automatic Light Intensity Control |
| Sensor | Light Dependent Resistor (LDR) |
| Transistor | BC547 NPN BJT |
| Power Supply | 9V DC |
| Output | LED Brightness Control |
| Implementation | Breadboard-Based Prototype |
| Control Method | Analog Transistor-Based Control |

## What this project does

This project presents an automatic LED brightness controller using a Light Dependent Resistor (LDR), a BC547 NPN bipolar junction transistor and passive electronic components. The circuit is designed to adjust LED brightness in response to changes in ambient light intensity without requiring a microcontroller or software programming.

The LDR acts as a light-sensitive input device, while the transistor controls the current flowing through the LED. Changes in surrounding illumination affect the resistance of the LDR, which changes the transistor base drive and consequently influences the LED brightness.

The project demonstrates the practical application of analog electronics, transistor biasing, voltage divider circuits, optical sensing and hardware prototyping. It provides a foundation for developing light-responsive electronic systems and automatic lighting applications.

## Objectives

The primary objective of this project is to understand and implement automatic brightness control using fundamental electronic components and analog circuit design techniques.

- Design a light-responsive electronic circuit using an LDR.
- Understand the operating characteristics of the BC547 NPN transistor.
- Study the relationship between ambient light intensity and LDR resistance.
- Implement transistor-based LED current control.
- Understand voltage divider and transistor biasing circuits.
- Develop a breadboard-based hardware prototype.
- Perform theoretical circuit calculations.
- Study automatic lighting control without a microcontroller.
- Develop practical knowledge of analog electronics and hardware implementation.

## Components Required

| Component | Specification | Function |
|---|---|---|
| LDR | Light Dependent Resistor | Detects ambient light intensity |
| Transistor | BC547 NPN | Controls LED current |
| Resistor R1 | 50 kΩ | Forms the transistor bias network |
| Resistor R2 | 500 Ω | Limits LED current |
| LED | Light Emitting Diode | Provides the visual output |
| Battery | 9V DC | Supplies electrical power |
| Breadboard | Solderless breadboard | Supports circuit prototyping |
| Connecting Wires | Jumper wires | Establish electrical connections |

The component values correspond to the documented reference circuit. A suitable additional base-current-limiting resistor should be considered before rebuilding the circuit.

## Working Principle

The automatic brightness controller operates on the principle of photoconductivity and transistor-based current control. The resistance of an LDR decreases when the incident light intensity increases and increases when the surrounding light intensity decreases.

The LDR and the 50 kΩ resistor form a voltage divider network connected to the transistor base. The voltage developed at this junction influences the base current of the BC547 transistor.

When the ambient light intensity increases, the LDR resistance decreases, resulting in stronger transistor base drive. This generally increases the collector current and produces greater LED brightness until the circuit reaches its operating limits.

When the ambient light intensity decreases, the LDR resistance increases, reducing the transistor base drive. Consequently, the LED current decreases, causing the LED to become dimmer or turn off.

The circuit therefore demonstrates light-activated brightness control rather than conventional dark-activated street lighting.

### Functional Block Diagram

    Ambient Light Intensity
              |
              v
    Light Dependent Resistor
              |
              v
    Voltage Divider and Bias Network
              |
              v
    BC547 NPN Transistor
              |
              v
    LED Current Control
              |
              v
    Automatic LED Brightness

### Operating Conditions

| Ambient Light Condition | LDR Resistance | Transistor Base Drive | Expected LED Output |
|---|---|---|---|
| Darkness | High | Low | Dim or OFF |
| Low Light | Relatively High | Reduced | Low Brightness |
| Moderate Light | Moderate | Intermediate | Intermediate Brightness |
| Bright Light | Low | Increased | Higher Brightness |

The exact brightness depends on component characteristics, transistor loading and the available supply voltage.

## Circuit Analysis and Theoretical Calculations

### 1. Voltage Divider Calculation

The LDR and resistor R1 form a voltage divider network.

The theoretical unloaded divider voltage is:

**Vdivider = VCC × R1 / (R1 + RLDR)**

Where:

- VCC = Supply voltage
- R1 = Fixed resistance of 50 kΩ
- RLDR = Resistance of the LDR
- Vdivider = Unloaded voltage divider output

For example, assuming an LDR resistance of 100 kΩ:

    Vdivider = 9 × 50 / (50 + 100)

    Vdivider = 450 / 150

    Vdivider = 3 V

This is the theoretical unloaded divider voltage. The actual transistor base voltage is affected by the base-emitter junction and transistor loading.

### 2. LED Current Calculation

The LED current-limiting resistor restricts the current flowing through the LED and transistor collector.

Assuming:

- Supply voltage = 9V
- LED forward voltage = 2V
- Transistor saturation voltage = 0.2V
- Current-limiting resistance = 500 Ω

The estimated LED current is:

**ILED = (VCC - VLED - VCE) / R2**

    ILED = (9 - 2 - 0.2) / 500

    ILED = 6.8 / 500

    ILED = 0.0136 A

    ILED = 13.6 mA

The theoretical LED current under the assumed saturation conditions is approximately 13.6 mA.

This value is calculated rather than experimentally measured.

### 3. Current-Limiting Resistor Power Dissipation

The theoretical resistor power dissipation is calculated using:

**P = I² × R**

    P = (0.0136)² × 500

    P = 0.09248 W

    P = 92.48 mW

Under these assumptions, a standard 0.25 W resistor provides sufficient nominal power capacity.

## Key Results

The project documents a light-responsive LED controller based on an LDR and a BC547 transistor. The theoretical circuit analysis demonstrates how changes in sensor resistance influence transistor base drive and LED current.

The available laboratory photographs document hardware and component-related activity. The repository also contains design documentation, illustrative prototype images and demonstration media.

| Parameter | Result |
|---|---|
| Supply Voltage | 9V DC |
| Sensor Type | Light Dependent Resistor |
| Switching Device | BC547 NPN Transistor |
| Bias Resistance | 50 kΩ |
| LED Current-Limiting Resistance | 500 Ω |
| Assumed LED Forward Voltage | 2V |
| Estimated Saturated LED Current | 13.6 mA |
| Estimated Resistor Power Dissipation | 92.48 mW |
| Control Method | Analog Light-Responsive Control |
| Microcontroller Required | No |
| Programming Required | No |
| Hardware Implementation | Breadboard-based project |

### Verification Status

The theoretical calculations establish the expected circuit behavior under specified assumptions.

Original laboratory photographs are available in the repository. However, quantitative measurements of LED current, light intensity, response time and power consumption have not been documented.

The generated prototype illustrations and demonstration videos are provided for educational visualization and are not experimental evidence or verified wiring guides.

## Names Used in This Repository

| Name | Description |
|---|---|
| LDR | Light Dependent Resistor |
| BJT | Bipolar Junction Transistor |
| BC547 | NPN transistor used for current control |
| LED | Light Emitting Diode |
| VCC | DC supply voltage |
| R1 | Fixed bias resistor |
| R2 | LED current-limiting resistor |
| RLDR | Light-dependent resistance |
| ILED | Current flowing through the LED |
| VCE | Transistor collector-emitter voltage |
| BOM | Bill of Materials |

## Repository Layout

The repository is organized into dedicated directories containing circuit design information, technical documentation, hardware photographs, testing resources and demonstration media.

    Automatic-Brightness-Controller-Using-LDR-BJT/
    |
    |-- design/
    |   Circuit connection details and component information
    |
    |-- hardware/
    |   Original laboratory and component photographs
    |
    |   |-- Illustrative_Prototype/
    |       Generated educational reference images
    |
    |-- demonstration/
    |   Generated project demonstration videos
    |
    |-- docs/
    |   Detailed technical project report
    |
    |-- testing/
    |   Testing procedure and measurement template
    |
    |-- .gitignore
    |
    |-- READM_1.md
    |
    |-- README.md

### Directory Description

| Directory | Description |
|---|---|
| [design/](design/) | Circuit connections and bill of materials |
| [hardware/](hardware/) | Original hardware photographs and illustrative images |
| [demonstration/](demonstration/) | Educational demonstration media |
| [docs/](docs/) | Technical report and project documentation |
| [testing/](testing/) | Testing resources and measurement template |

## How to Reproduce

The project can be reproduced using basic electronic components, a breadboard and a suitable DC power supply. The design documentation and component information available in this repository provide the reference for constructing and reviewing the circuit.

| Step | Component or Tool | Description |
|---|---|---|
| 1 | GitHub | Download the project files |
| 2 | Design Documentation | Review the circuit connection details |
| 3 | Breadboard | Prepare the circuit implementation |
| 4 | BC547 Transistor | Verify pin configuration and place the transistor |
| 5 | LDR and Resistors | Construct the light-sensitive bias network |
| 6 | LED and Resistor | Construct the output current-control circuit |
| 7 | 9V DC Supply | Power the circuit after checking connections |
| 8 | Light Source | Change the illumination falling on the LDR |
| 9 | Multimeter | Measure circuit voltage and current |
| 10 | Testing Template | Record and compare the observed results |

### Step 1 – Clone the Repository

    git clone https://github.com/Sumitk7800/Automatic-Brightness-Controller-Using-LDR-BJT.git

### Step 2 – Review the Circuit Design

Open the design directory and review the component list and circuit connection table.

Verify the transistor pin configuration, LED polarity, resistor values and power supply connections.

### Step 3 – Construct the Circuit

Place the components on the breadboard according to the verified circuit connections.

Connect the LDR and resistor network to the transistor base through an appropriately selected base-current-limiting resistor. Connect the LED and its current-limiting resistor to the collector circuit.

### Step 4 – Connect the Power Supply

After verifying the electrical connections, connect the 9V DC supply to the circuit.

Check for incorrect connections, excessive current and unexpected component heating.

### Step 5 – Test the Brightness Controller

Change the amount of light falling on the LDR using a suitable light source.

Observe the variation in LED brightness under dark, low-light, moderate-light and bright-light conditions.

### Step 6 – Record the Results

Use a multimeter to measure the transistor base voltage, LED current and relevant circuit voltages.

Record the measured values using the testing template and compare them with the theoretical calculations.

## Project Demonstration

The repository includes original laboratory photographs, illustrative prototype images and generated demonstration videos to explain the intended operation of the automatic brightness controller.

- [Hardware Photographs](hardware/)
- [Circuit Design Documentation](design/)
- [Project Demonstration Media](demonstration/)
- [Complete Technical Report](docs/)
- [Testing and Measurement Resources](testing/)

The generated images and videos are educational illustrations and should not be interpreted as recordings of verified experimental performance.

## Applications

The circuit demonstrates fundamental light-sensing and analog control concepts that can be extended to several practical electronic applications.

- Ambient light sensing systems
- Light-responsive LED indicators
- Automatic brightness adjustment
- Optical sensing circuits
- Analog lighting control
- Electronic instrumentation
- Educational electronics prototypes
- Sensor-based hardware automation
- Energy-aware lighting systems

Applications requiring dark-activated operation would need an appropriately modified sensing or control circuit.

## Skills Demonstrated by the Project

This project demonstrates practical knowledge of analog electronics, semiconductor devices, sensor interfacing and electronic circuit implementation. It establishes a foundation for more advanced hardware design and embedded system development.

### Analog Electronics

- Analog circuit design
- Voltage divider circuits
- Transistor biasing
- BJT operating characteristics
- Current and voltage calculations
- LED current control
- Resistor power dissipation

### Sensor and Hardware Design

- LDR-based light sensing
- Optical sensor interfacing
- Electronic component selection
- Breadboard prototyping
- Hardware circuit development
- Automatic analog control

### Circuit Analysis and Verification

- Ohm's law
- Circuit current estimation
- Voltage analysis
- Component specification analysis
- Theoretical performance evaluation
- Hardware testing methodology
- Multimeter-based measurement techniques

### Engineering Documentation

- Circuit connection documentation
- Bill of Materials preparation
- Technical report development
- Hardware project organization
- Git and GitHub version control
- Engineering design documentation

## Future Improvements

The current project can be extended into a more advanced and reliable automatic lighting control system through additional circuit development and experimental verification.

- Optimize the transistor biasing circuit.
- Introduce suitable base-current protection.
- Add adjustable sensitivity control using a potentiometer.
- Develop a dedicated PCB using Altium Designer.
- Perform calibrated light intensity measurements.
- Measure LED current under different illumination conditions.
- Implement PWM-based brightness control.
- Integrate Arduino or ESP32 for digital brightness regulation.
- Introduce energy consumption monitoring.
- Develop a compact and enclosed hardware prototype.

These improvements represent future development opportunities and are not part of the documented implementation.

## Acknowledgement

I would like to acknowledge the Department of Electronics and Communication Engineering, IIITDM Kurnool, for providing the academic environment and learning resources that supported my understanding of analog electronics and practical circuit development.

This project represents an important stage in my engineering learning journey, helping me understand the practical relationship between semiconductor devices, light-sensitive components, electronic circuit analysis and automatic hardware control.

The project also provides a foundation for pursuing more advanced work in hardware engineering, PCB design, embedded systems and electronic product development.

## Author

**Sumit Kumar**

B.Tech – Electronics and Communication Engineering

Indian Institute of Information Technology, Design and Manufacturing (IIITDM) Kurnool.

Technical Interests: VLSI Design, Analog Electronics, PCB Design, Hardware Engineering, RTL Design and Embedded Systems.

[GitHub Profile](https://github.com/Sumitk7800)

## License

No open-source license is currently declared for this repository.

The project documentation and original materials remain subject to their respective ownership and usage rights. Third-party circuit references and component documentation are governed by their applicable rights.

Generated illustrations and demonstration media are identified separately from original laboratory photographs.

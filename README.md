
<p align="center">
  <img src="IMAGE.png" alt="Tank Filling System - Factory I/O" width="100%">
</p>

---

# Tank Filling System | Factory I/O + Siemens TIA Portal

> **PLC Automation Project** — A practical industrial automation project focused on controlling and monitoring a tank filling system using Siemens PLC and ladder logic.

![Project Status](https://img.shields.io/badge/Project-Educational-DF806A?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-PLC%20%7C%20Industrial%20Automation-26313B?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-Factory%20I%2FO%20%7C%20TIA%20Portal-526B66?style=flat-square)

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Description](#system-description)
- [Project Requirements](#project-requirements)
- [Repository Contents](#repository-contents)
- [Getting Started](#getting-started)
- [System Architecture](#system-architecture)
- [I/O Address Map](#io-address-map)
- [Operating Sequence](#operating-sequence)
- [PLC Program and Ladder Logic](#plc-program-and-ladder-logic)
- [Monitoring and Control](#monitoring-and-control)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)
- [Industrial Applications](#industrial-applications)
- [Safety Note](#safety-note)
- [Author and License](#author-and-license)

---

## Project Overview

This project focuses on designing and simulating an automated **Tank Filling System** using Factory I/O and Siemens TIA Portal.

The main objective is to develop a PLC-based control system capable of managing the tank filling process through sensors, actuators, and ladder logic programming.

The project demonstrates the fundamental concepts of industrial process automation, including liquid level monitoring, actuator control, and automatic process sequencing.

## System Description

The simulated system consists of an industrial tank equipped with filling and discharge connections, a level indication system, and an operator control panel.

The system is designed to demonstrate how a PLC can monitor the tank level and control the filling process automatically.

**Main system components:**

- Industrial storage tank.
- Liquid level measurement indicator.
- Filling line and control valve.
- Discharge line and valve.
- Electric actuator or pump, according to the actual scene configuration.
- Operator control panel.
- PLC-based control system.

## Project Requirements

| Component | Description |
|---|---|
| Factory I/O | Industrial process simulation |
| Siemens TIA Portal | PLC programming environment |
| PLC | Compatible Siemens PLC |
| PLC Simulator | PLCSIM / PLCSIM Advanced |
| Factory I/O Driver | Compatible Siemens PLC driver |
| Operating System | Windows 10/11 (64-bit) |

*Software versions and PLC model should be added according to the actual working setup.*

## Repository Contents

| Path | Purpose |
|---|---|
| `IMAGE.png` | Main project cover image |
| `Tank Filling.factoryio` | Factory I/O simulation scene |
| `Tank Filling/` | Siemens TIA Portal project files |
| `docs/images/` | Project screenshots and documentation images |
| `README.md` | Project documentation |
| `LICENSE` | License terms |

## Getting Started

Follow these steps to run the project:

1. Open the Siemens TIA Portal project from the `Tank Filling/` folder.
2. Compile the PLC program and check for errors.
3. Load the program into the PLC or PLCSIM.
4. Set the PLC operating mode to **RUN**.
5. Open the `Tank Filling.factoryio` scene in Factory I/O.
6. Navigate to **File → Drivers**.
7. Select the appropriate Siemens PLC driver.
8. Configure the communication settings and connect.
9. Verify that the communication status is active.
10. Start the Factory I/O simulation and test the system.

**Important:** Make sure that the Factory I/O tags match the PLC tag table before running the simulation.

## System Architecture

The system operates through communication between Factory I/O and the Siemens PLC.

Factory I/O provides the simulated process and sensor feedback, while the PLC processes the signals and controls the connected actuators.

```mermaid
flowchart LR
    A[Operator Controls] --> B[Factory I/O]

    subgraph SIM[FACTORY I/O - SIMULATION]
        B --> C[Tank Filling System]
        C --> D[Level Sensors]
        C --> E[Valves and Actuators]
    end

    subgraph PLC[SIEMENS TIA PORTAL]
        D --> F[PLC Inputs]
        F --> G[Ladder Logic]
        G --> H[PLC Outputs]
    end

    H --> E

    style SIM fill:#E8F0EF,stroke:#557C78,color:#202A32
    style PLC fill:#EAF0F4,stroke:#718895,color:#202A32
```

### Signal Flow

1. The operator initiates the filling process.
2. Sensors provide the current tank level information.
3. The PLC evaluates the input signals.
4. Ladder logic determines the required control actions.
5. PLC outputs control the filling actuators.
6. The tank level changes and the sensors update the PLC.

## I/O Address Map

The following table is a template for documenting the actual PLC input and output configuration.

### Inputs (Factory I/O → PLC)

| Signal | Description | Factory I/O Tag | PLC Address | Type |
|---|---|---|---|---|
| Start | Start push button | `<tag>` | `<address>` | BOOL |
| Stop | Stop push button | `<tag>` | `<address>` | BOOL |
| Reset | Reset push button | `<tag>` | `<address>` | BOOL |
| Low Level | Low liquid level signal | `<tag>` | `<address>` | BOOL |
| High Level | High liquid level signal | `<tag>` | `<address>` | BOOL |
| Emergency Stop | Emergency stop signal | `<tag>` | `<address>` | BOOL |

### Outputs (PLC → Factory I/O)

| Signal | Description | Factory I/O Tag | PLC Address | Type |
|---|---|---|---|---|
| Filling Valve | Controls liquid inlet | `<tag>` | `<address>` | BOOL |
| Discharge Valve | Controls liquid outlet | `<tag>` | `<address>` | BOOL |
| Pump | Controls filling pump, if used | `<tag>` | `<address>` | BOOL |
| Run Lamp | Indicates system operation | `<tag>` | `<address>` | BOOL |
| Alarm | Indicates an abnormal condition | `<tag>` | `<address>` | BOOL |

**Note:** These are suggested signal names, not verified project addresses. Update the table using the actual Factory I/O scene and TIA Portal tag table.

## Operating Sequence

The following sequence describes a typical automatic tank filling operation. The actual sequence should be adjusted to match the implemented PLC program.

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Filling: Start Command

    Filling --> Full: High Level Reached

    Full --> Idle: Filling Completed

    Filling --> Stopped: Stop Command

    Stopped --> Idle: Reset Command
```

### Sequence Description

| Step | State | Description |
|---|---|---|
| 1 | Idle | System is waiting for a start command. |
| 2 | Filling | Filling actuator is activated. |
| 3 | Level Monitoring | PLC monitors the liquid level. |
| 4 | Full | Target level is reached and filling is stopped. |
| 5 | Completed | System returns to the ready state. |

*The sequence above is a proposed operating concept and must be checked against the actual PLC logic.*

## PLC Program and Ladder Logic

The control program is developed using **Ladder Diagram (LAD)** in Siemens TIA Portal.

The PLC program is responsible for:

- Processing operator commands.
- Monitoring liquid level signals.
- Controlling filling and discharge actuators.
- Managing the automatic filling sequence.
- Handling stop and reset commands.
- Monitoring system operating conditions.

### Program Structure

| Block / Table | Purpose |
|---|---|
| `OB1` | Main cyclic PLC program |
| `<FC/FB>` | Tank filling control logic |
| `<PLC Tag Table>` | Input, output, and internal tag configuration |

Add screenshots of the actual ladder logic networks here.

## Monitoring and Control

The system provides a simulated environment for observing the tank filling process and monitoring its operating conditions.

Important parameters to monitor include:

- Current liquid level.
- Filling valve status.
- Discharge valve status.
- Pump operating status, if used.
- System running condition.
- High-level and low-level sensor states.

## Troubleshooting

| Problem | Possible Check |
|---|---|
| Factory I/O driver does not connect | PLC RUN status, driver selection, and communication settings |
| Level sensors do not respond | Sensor configuration and PLC input mapping |
| Filling valve does not operate | PLC output address and actuator mapping |
| Tank level does not increase | Filling line configuration and actuator operation |
| PLC inputs remain inactive | Factory I/O tags and simulator connection |
| Program does not download | PLC interface and PLCSIM configuration |

## Learning Outcomes

By completing this project, you will gain practical experience in:

- Understanding industrial tank filling systems.
- Working with simulated process equipment.
- Identifying level sensors and control actuators.
- Configuring PLC inputs and outputs.
- Developing ladder logic for process control.
- Implementing automatic filling sequences.
- Connecting Siemens PLC with Factory I/O.
- Monitoring and troubleshooting industrial automation systems.

## Industrial Applications

Tank filling systems are widely used in different industrial sectors.

### Water Treatment

Controlling water storage tanks and maintaining required liquid levels.

### Chemical Processing

Managing liquid storage and transfer operations.

### Food and Beverage Industry

Controlling liquid filling and storage processes in production facilities.

### Industrial Manufacturing

Automating liquid supply systems and process tanks.

## Safety Note

This project is an educational simulation and is not a validated production control design.

Real industrial installations require appropriate risk assessment, machine guarding, emergency stop systems, overflow protection, safety interlocks, and professional commissioning.

## Author and License

- **Author:** `<Your Name>`
- **GitHub:** `<Your GitHub Profile>`
- **LinkedIn:** `<Your LinkedIn Profile>`
- **Contributions:** Issues and pull requests are welcome.
- **License:** MIT License — see [`LICENSE`](LICENSE).

---

<p align="center">
  <strong>Tank Filling System | Factory I/O + Siemens TIA Portal</strong>
</p>

<p align="center">
  Industrial Automation | PLC Programming | Process Control
</p>

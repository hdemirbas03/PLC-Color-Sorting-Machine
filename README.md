# PLC Color Sorting Machine

An automated conveyor-based color sorting system developed using Siemens TIA Portal V17. The system detects red and blue parts, sorts them using a pneumatic cylinder, and monitors the process through a WinCC HMI.

## Technologies

- Siemens SIMATIC S7-1200
- TIA Portal V17
- LAD & SCL Programming
- WinCC HMI
- S7-PLCSIM
- EPLAN Education 2027

## Features

- Automatic and manual operating modes
- CASE-based state machine
- Conveyor and pneumatic cylinder control
- Motor feedback monitoring and interlocks
- Red, blue and total part counters
- Timeout and fault management
- 16 discrete alarms
- Real-time diagnostics

## HMI Screenshots

### Main Screen
![Main Screen](Screenshots/overview.png)

<details>
<summary>View All HMI Screens</summary>

### Manual Control
![Manual Control](Screenshots/manual.png)

### Diagnostics
![Diagnostics](Screenshots/diagnostics.png)

### Normal Operation
![Normal Operation](Screenshots/nofault.png)

### Alarm & Fault Monitoring
![Fault 1](Screenshots/fault1.png)
![Fault 2](Screenshots/fault2.png)

</details>

## Project Files

- TIA Portal V17 project archive
- PLC source code and Ladder diagrams
- PLC tag list
- HMI screenshots

## Electrical & Pneumatic Design

The electrical and pneumatic documentation was developed using EPLAN Education 2027.

- Motor power and control circuits
- 24 V DC power distribution
- PLC I/O and HMI wiring
- Emergency stop and safety relay circuit design
- Pneumatic circuit
- Terminal diagrams, cable list and bill of materials

[View EPLAN Schematics (PDF)](EPLAN/Color_Sorting_Conveyor_EPLAN.pdf)

*This project was developed for educational and portfolio purposes and has not been validated for industrial commissioning.*

## Testing

The project was developed and functionally tested using S7-PLCSIM and WinCC Runtime Simulator. No physical hardware validation was performed.

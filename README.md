Siemens S7-300 PLC-Based Industrial Motor Control System

Project 01 | Industrial Automation Engineering Portfolio

1. Project Overview

This project demonstrates the design, programming, simulation and functional testing of an industrial motor control system using Siemens S7-300 PLC concepts.

The control logic was developed in SIMATIC Manager STEP 7 V5.5 using Ladder Logic (LAD) and tested with S7-PLCSIM V5.4 SP8.

The system implements forward and reverse motor commands, electrical control interlocking, motor permissive conditions, fault detection, fault memory and manual fault reset.

2. Project Objectives

* Develop PLC-based forward and reverse motor control.
* Implement direction interlocking to prevent simultaneous commands.
* Establish motor permissive conditions.
* Monitor overload, VFD readiness, VFD fault and emergency-stop status signals.
* Implement fault latching and manual reset logic.
* Verify system behaviour through PLC simulation.

3. Development Environment

Component	Configuration
PLC family	Siemens S7-300
CPU	CPU 315-2 DP
CPU order number	6ES7 315-2AG10-0AB0
Digital I/O module	SM323
Module order number	6ES7 323-1BL00-0AA0
Programming software	SIMATIC Manager STEP 7 V5.5
Programming language	Ladder Logic (LAD)
Simulation	S7-PLCSIM V5.4 SP8
VFD interface	Simulated digital command outputs

4. System Functions

1. Motor permissive logic.
2. Forward motor start and holding circuit.
3. Reverse motor start and holding circuit.
4. Forward VFD command output.
5. Reverse VFD command output.
6. Fault detection and memory.
7. Manual fault reset with healthy-condition verification.
8. Fault indicator output.

5. I/O Allocation

Digital Inputs

Address	Symbol	Description
I0.0	START_PB	Forward start pushbutton
I0.1	STOP_OK	Stop circuit healthy status
I0.2	REV_START_PB	Reverse start pushbutton
I0.4	OVERLOAD_OK	Overload healthy status
I0.5	VFD_READY	VFD ready status
I0.6	VFD_FAULT_OK	VFD fault-free status
I0.7	ESTOP_OK	Emergency-stop healthy status
I1.0	RESET_PB	Fault reset pushbutton

Digital Outputs

Address	Symbol	Description
Q0.0	FWD_VFD_OUTPUT	Forward command
Q0.1	REV_VFD_OUTPUT	Reverse command
Q0.2	FAULT_LAMP	Fault indicator

6. PLC Program Architecture

The OB1 program contains eight Ladder Logic networks:

* Network 1: Motor permissive.
* Network 2: Forward run latch.
* Network 3: Reverse run latch.
* Network 4: Forward output.
* Network 5: Reverse output.
* Network 6: Fault detection and memory.
* Network 7: Fault reset.
* Network 8: Fault indicator.

7. Simulation and Functional Testing

The following behaviours were tested using S7-PLCSIM:

* Forward and reverse motor command operation.
* Forward/reverse interlocking.
* Stop response.
* Motor permissive inhibition.
* Overload and VFD fault detection.
* Emergency-stop status monitoring.
* Fault memory latching.
* Fault indication.
* Reset operation when all monitored conditions are healthy.
* Prevention of fault reset while a monitored fault remains active.

The project compiled successfully and was downloaded to the simulated PLC. Functional tests were performed in simulation; no physical motor or VFD commissioning was carried out.

8. Engineering Safety Considerations

The emergency-stop input in this project represents a standard PLC status signal. It is not a safety-rated emergency-stop function.

A real industrial installation requires an appropriately designed and validated safety system, such as a safety relay or safety PLC, with suitable independent torque-removal arrangements such as validated Safe Torque Off (STO) or contactor-based isolation.

The simulated PLC outputs are not evidence of a physically commissioned motor control installation.

9. Repository Contents

* PLC_Project/ — STEP 7 project archive.
* Documentation/ — Engineering project report.
* Screenshots/ — Ladder Logic screenshots covering Networks 1–8.

10. Engineering Skills Demonstrated

* Siemens S7-300 PLC programming.
* STEP 7 hardware configuration.
* Ladder Logic development.
* Digital input/output addressing.
* Motor control logic.
* Forward/reverse interlocking.
* Fault monitoring and memory.
* Industrial control troubleshooting.
* PLC simulation and functional verification.

11. Author

Electrical & Electronics Engineering | Industrial Automation

This project was developed as part of my practical engineering portfolio to demonstrate applied knowledge of PLC-based industrial control systems and automation principles.

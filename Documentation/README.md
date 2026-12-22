ENGINEERING PROJECT REPORT

Siemens PLC-Based Industrial Motor Control and VFD Interface with Fault Monitoring and Protection Logic

Project: Project 01 – Motor Control
Software: SIMATIC Manager STEP 7 V5.5
PLC Platform: Siemens S7-300, CPU 315-2 DP
Simulation: S7-PLCSIM V5.4 SP8
Programming Language: Ladder Diagram (LAD)
Project Version: 1.1

Author: Owolabi Success

Discipline: Electrical and Electronics Engineering



1. Abstract

This project presents the design, programming and simulation-based verification of a Siemens PLC motor-control system with forward and reverse operation, operational interlocking, fault detection, fault memory, reset functionality and fault indication.

The system was developed using Siemens SIMATIC Manager STEP 7 V5.5 and programmed in Ladder Diagram (LAD). An S7-300 CPU 315-2 DP was configured with a digital input/output module and tested using S7-PLCSIM.

The control logic incorporates motor permissive conditions, forward and reverse start/stop latching, direction interlocking, overload and VFD fault monitoring, emergency-stop status monitoring, and fault-memory management.

Simulation results demonstrated the intended control behaviour, including prevention of simultaneous forward and reverse commands, motor inhibition during detected faults, persistent fault indication and controlled fault resetting.

The project provides a practical demonstration of PLC-based industrial control principles and establishes a foundation for further development involving physical PLC hardware, VFD integration and industrial safety systems.

2. Introduction

Industrial motor-control systems require reliable control logic to manage motor operation, prevent conflicting commands and respond appropriately to abnormal operating conditions.

Programmable Logic Controllers (PLCs) provide a flexible and structured approach to industrial automation. They allow engineers to implement control sequences, monitor equipment status and integrate protective interlocks.

This project focuses on developing a PLC-based motor-control system capable of operating a motor in forward and reverse directions through a Variable Frequency Drive (VFD) command interface.

The project also introduces fault-management functionality to improve operational reliability and demonstrate practical industrial automation concepts.

3. Project Objectives

The main objectives were to:

1. Configure a Siemens S7-300 PLC hardware environment.
2. Develop motor forward and reverse control logic using LAD.
3. Implement start/stop latching functionality.
4. Prevent simultaneous forward and reverse commands.
5. Implement motor permissive conditions.
6. Monitor overload, VFD readiness, VFD fault and emergency-stop status signals.
7. Develop fault detection and latching logic.
8. Implement a fault reset mechanism.
9. Provide fault indication through a digital output.
10. Verify the control sequence using S7-PLCSIM.

4. System Architecture

The control system consists of the following functional components:

* Siemens S7-300 CPU 315-2 DP.
* SM 323 digital input/output module.
* Operator start, stop, reverse and reset commands.
* Overload and VFD status feedback signals.
* PLC ladder-logic control program.
* Forward and reverse VFD command outputs.
* Fault indicator output.
* S7-PLCSIM simulation environment.

The PLC processes operator commands and equipment feedback, evaluates the operating conditions and generates the appropriate control outputs.

The VFD interface is represented by digital command and status signals in the simulation. Physical VFD communication and motor operation were not commissioned.


5. Hardware Configuration

Component	Specification
PLC family	Siemens S7-300
CPU	CPU 315-2 DP
Order number	6ES7 315-2AG10-0AB0
Firmware	V2.6
Digital I/O module	SM 323
Module order number	6ES7 323-1BL00-0AA0
Digital inputs	16
Digital outputs	16
Input address range	I0.0–I1.7
Output address range	Q0.0–Q1.7
Programming software	STEP 7 V5.5
Simulation software	S7-PLCSIM V5.4 SP8

Hardware configuration was compiled successfully and downloaded to the simulation environment.

6. Input and Output Address Allocation

6.1 Digital Inputs

Address	Symbol	Function
I0.0	START_PB	Forward start command
I0.1	STOP_OK	Stop circuit healthy
I0.2	REV_START_PB	Reverse start command
I0.4	OVERLOAD_OK	Overload protection healthy
I0.5	VFD_READY	VFD ready feedback
I0.6	VFD_FAULT_OK	VFD fault status healthy
I0.7	ESTOP_OK	Emergency-stop circuit status healthy
I1.0	RESET_PB	Fault reset command

6.2 Digital Outputs

Address	Symbol	Function
Q0.0	FWD_VFD_OUTPUT	Forward VFD command
Q0.1	REV_VFD_OUTPUT	Reverse VFD command
Q0.2	FAULT_LAMP	Fault indication

6.3 Internal Markers

Address	Symbol	Function
M0.0	MOTOR_PERMISSIVE	Overall motor operating permission
M0.1	FWD_RUN_CMD	Forward run memory
M0.2	REV_RUN_CMD	Reverse run memory
M0.3	FAULT_MEMORY	Latched fault status

7. Control Logic Design

The PLC program was developed in eight LAD networks.

Network 1: Motor Permissive

This network evaluates the conditions required for motor operation.

The permissive signal becomes TRUE when:

* Stop circuit status is healthy.
* Overload protection is healthy.
* VFD is ready.
* VFD fault status is healthy.
* Emergency-stop status is healthy.
* No latched fault is present.

Boolean expression:

M0.0 = I0.1 AND I0.4 AND I0.5 AND I0.6 AND I0.7 AND NOT M0.3

Network 2: Forward Motor Control

This network implements forward start/stop latching.

The forward command is activated when the forward start button is pressed and the motor permissive conditions are satisfied.

A holding contact maintains the command after the start button is released.

The reverse command interlock prevents forward operation while reverse operation is active.

Boolean expression:

M0.1 = I0.1 AND M0.0 AND NOT M0.2 AND (I0.0 OR M0.1)

Network 3: Reverse Motor Control

This network implements reverse start/stop latching.

The reverse command operates in a similar manner to the forward command but incorporates a forward-command interlock.

Boolean expression:

M0.2 = I0.1 AND M0.0 AND NOT M0.1 AND (I0.2 OR M0.2)

Network 4: Forward Output

The forward run marker controls the forward VFD digital command output.

M0.1 → Q0.0

Network 5: Reverse Output

The reverse run marker controls the reverse VFD digital command output.

M0.2 → Q0.1

Network 6: Fault Detection and Memory

This network monitors abnormal equipment conditions.

Normally closed LAD contacts are used to detect unhealthy conditions from:

* Overload feedback.
* VFD readiness feedback.
* VFD fault status.
* Emergency-stop status.

When any monitored condition becomes unhealthy, the Set instruction activates M0.3.

This creates a latched fault condition that remains active even when the original fault input returns to a healthy state.

Network 7: Fault Reset

The reset network uses the Reset instruction to clear M0.3.

Reset is permitted only when:

* Reset pushbutton is activated.
* Overload status is healthy.
* VFD is ready.
* VFD fault status is healthy.
* Emergency-stop status is healthy.

This prevents the stored fault condition from being cleared while a monitored fault remains active.

Network 8: Fault Indication

The fault-memory marker drives the fault-lamp output.

M0.3 → Q0.2

When fault memory is active, the fault lamp output is activated.

8. Simulation and Testing Methodology

The system was tested using Siemens S7-PLCSIM.

The configured hardware was compiled and downloaded successfully. The CPU was operated in RUN-P mode during testing.

Variable tables were used to monitor input conditions, internal markers and output states.

The following functional tests were performed:

Test	Expected behaviour	Result
Healthy motor permissive	M0.0 activates	Passed
Forward start	Forward command latches	Passed
Forward stop	Forward command clears	Passed
Reverse start	Reverse command latches	Passed
Direction interlocking	Opposite direction blocked	Passed
Overload fault	Motor commands inhibited	Passed
VFD fault	Motor commands inhibited	Passed
Emergency-stop status	Motor commands inhibited	Passed
Fault detection	M0.3 becomes TRUE	Passed
Fault indication	Q0.2 activates	Passed
Fault latching	Fault remains stored after input recovery	Passed
Fault reset	M0.3 clears under healthy conditions	Passed
Reset during active fault	Fault memory remains active	Passed
Motor inhibition	Both direction outputs remain OFF during fault	Passed

These results were obtained from the reported simulation tests.

9. Results and Discussion

The simulation demonstrated that the developed control logic performed the intended motor-control and fault-management functions.

The forward and reverse control networks maintained direction exclusivity through internal interlocking.

The motor permissive network prevented operation when monitored operating conditions were unhealthy or fault memory was active.

The fault-management section demonstrated successful fault detection, latching, indication and reset functionality.

A cross-reference examination of M0.3 confirmed the intended access structure:

* Network 6: Set operation.
* Network 7: Reset operation.
* Network 1: Motor permissive interlock.
* Network 8: Fault indication.

The program was successfully compiled and downloaded after the final corrections. The completed project was archived as PROJECT_01_MOTOR_CONTROL_V1.1.

10. Engineering Limitations and Safety Considerations

The project was developed and tested in a software simulation environment. Consequently, the results establish functional behaviour of the programmed logic but do not demonstrate physical commissioning.

The following activities remain outside the scope of this implementation:

* Physical PLC wiring and commissioning.
* Actual VFD parameter configuration.
* Physical motor operation and direction verification.
* Electrical noise and signal-integrity testing.
* Hardware fault-injection testing.
* Communication testing between a physical PLC and VFD.

An important safety consideration is that the emergency-stop input in this project represents a monitored status signal only.

A real industrial installation must use an appropriately engineered safety system, such as a safety relay or safety PLC, with an independent safety-rated means of removing hazardous motion, such as suitable contactor isolation or VFD Safe Torque Off (STO). The standard PLC logic must not be treated as the sole emergency-stop protection.

11. Recommendations for Further Development

Future development could extend the project through:

1. Implementation on a physical Siemens S7-300 or S7-1200 PLC.
2. Integration with a Siemens SINAMICS V20 VFD.
3. Addition of analogue speed-reference control.
4. Development of an HMI for operator monitoring.
5. Integration of motor running-hour monitoring.
6. Addition of maintenance and fault-history logging.
7. Implementation of safety-rated hardware and validated safety functions.
8. Development of advanced diagnostics and predictive maintenance features.

12. Conclusion

This project demonstrates the application of Siemens PLC programming principles to industrial motor control and fault management.

Through the development of forward and reverse motor-control logic, operational interlocks, motor permissive conditions and fault-memory functionality, the project provided practical exposure to industrial automation design.

The successful simulation tests demonstrated the intended behaviour of the control system and provided a foundation for further development involving physical PLC hardware, VFD integration and industrial monitoring systems.

The project also strengthened practical understanding of LAD programming, internal memory management, Boolean control logic, fault handling and systematic simulation-based troubleshooting.

Project status: Version 1.1 archived; simulation-based functional verification completed.

# Automatism :Full Elevator System (PLC-Based Elevator Control)
📌 Project Description

This project focuses on the design, modeling, programming, and validation of a fully automated multi-floor elevator system using an industrial Programmable Logic Controller (PLC). The objective is to implement a reliable, safe, and sequential control system that reflects real-world industrial elevator operation.

The control logic is developed on a Schneider Electric TM221CE24R PLC using EcoStruxure Machine Expert – Basic. The system behavior is modeled using GRAFCET (Sequential Function Charts) and implemented in Ladder Diagram (LD), ensuring clarity, modularity, and maintainability of the automation logic.

⚙️ System Functionalities

The automated elevator system provides the following features:

Automatic upward and downward movement of the cabin

Multi-floor management with accurate positioning using sensors

Automatic door opening and closing at each floor

Timed stops to allow passenger entry and exit

Visual signaling via indicator lights for cabin presence and user calls

Safety interlocks preventing movement when doors are open

Emergency stop handling for immediate system shutdown

Fully cyclic and autonomous operation with return to standby mode

All movements and actions are governed by sensor feedback and logical conditions to ensure safe and deterministic behavior.

🧠 Control Architecture

The system control is based on a sequential automation approach, structured as follows:

GRAFCET modeling to define:

Operating states (idle, moving, door handling)

Transitions based on sensors and user inputs

Safety and interlocking conditions

Ladder Diagram implementation:

Each GRAFCET step mapped to PLC memory bits

Transitions implemented using logical expressions

Actions linked to physical outputs (motors, doors, indicators)

Timers (TON) used to:

Introduce delays before door opening/closing

Control stop duration at each floor

Prevent abrupt or unsafe transitions

This architecture ensures readability, robustness, and ease of maintenance.

🔌 Hardware Configuration

PLC: Schneider Electric TM221CE24R

Power Supply: 24V DC

Inputs:

Floor position sensors

Door open/close sensors

Call buttons (up/down)

Emergency stop button

Outputs:

Cabin motor (up/down)

Door motors (open/close)

Indicator lights (floor presence and calls)

🧪 Simulation and Validation

The project was:

Simulated using EcoStruxure Machine Expert – Basic to verify:

Correct sequence execution

Timing accuracy

Safety conditions

Tested on a physical elevator mock-up, confirming:

Proper synchronization between movement and doors

Accurate floor detection

Reliable response to emergency conditions

🎯 Learning Outcomes

This project demonstrates practical skills in:

Industrial PLC programming

GRAFCET-based sequential control design

Ladder Diagram implementation

Safety-oriented automation logic

Integration of sensors, actuators, and timers

It reflects a real-world industrial automation workflow applied to vertical transportation systems.

🛠️ Tools & Technologies

*) PLC: Schneider Electric TM221CE24R
*) PLC Software: EcoStruxure Machine Expert – Basic



# On-board System Requirements

These requirements describe one truck’s on-board system. They follow the EARS format and cover [UC-01 to UC-10](../use_cases/use-cases.md). See also [System Scope and Roles](system-scope-and-roles.md) and [On-board State Machines](../behaviour/system-behaviour.md).

## Contents

1. [General System Operation](#1-general-system-operation)
2. [Platoon Membership and Coordination](#2-platoon-membership-and-coordination)
3. [Communication and Data Exchange](#3-communication-and-data-exchange)
4. [Longitudinal Control](#4-longitudinal-control)
5. [Lateral Control](#5-lateral-control)
6. [Driver Interaction](#6-driver-interaction)
7. [Exceptional Driving Situations](#7-exceptional-driving-situations)
8. [Failure Handling and Minimum Risk Manoeuvres](#8-failure-handling-and-minimum-risk-manoeuvres)
9. [Non-functional Requirements](#9-non-functional-requirements)

## 1. General System Operation

### TPS-GEN-001 Initial state

When the on-board system starts, it shall set the membership state to Standalone and both control modes to Manual.

### TPS-GEN-002 Vehicle roles

The on-board system shall support standalone operation and both platoon roles. While the truck is a platoon member, the system shall assign it the leader role if it is first in the roster and the follower role otherwise.

### TPS-GEN-003 Independent control modes

The on-board system shall allow longitudinal and lateral control modes to change independently. A change in either mode shall leave platoon membership unchanged. Joining a platoon alone shall not activate automated control.

## 2. Platoon Membership and Coordination

### TPS-PLT-007 Formation

When the driver requests a new platoon, the on-board system shall enter Candidate and coordinate formation with the other truck. The system shall complete formation only after both trucks agree on the platoon ID, initial membership and order.

### TPS-PLT-005 Rear admission

When a candidate requests admission, only the last member (the tail) shall decide whether to admit it. The tail shall admit only authorised candidates and only at the rear. The tail shall inform the candidate of its decision. Upon admission, the new member shall receive up-to-date information about platoon membership and truck order.

### TPS-PLT-008 Joining an existing platoon

When the driver requests to join an existing platoon, the on-board system shall enter Candidate and request admission from the tail.

### TPS-PLT-010 Candidate outcome

When the tail confirms admission or the two trucks complete formation, the on-board system shall enter Member. If the request is cancelled, the tail rejects it or the procedure fails or times out, then the system shall return to Standalone.

### TPS-PLT-002 Planned departure

When the driver requests departure, the on-board system shall notify the other members and enter Leaving. The truck shall remain a member until departure is complete. If contact is lost following a departure notification, then the departing truck and its neighbours shall apply shorter membership timeouts than for an unannounced loss of contact.

### TPS-PLT-003 Local roster

While the truck is a platoon member, the on-board system shall maintain a local roster identifying each member’s position and role. When membership changes, the system shall preserve the relative order of the remaining members and communicate the change to ensure consistent membership information among reachable members.

### TPS-PLT-009 Separation and isolation

When contact with an immediate neighbour is lost for longer than the configured timeout, the on-board system shall identify and remove the unreachable member or group of members in that direction from its local roster. When a neighbouring truck explicitly rejects the truck’s membership, the on-board system shall immediately separate from the platoon members on that side. If no other member remains, then the system shall enter Standalone. When radio contact resumes, the system shall keep the groups separate and require each returning truck to join individually.

## 3. Communication and Data Exchange

### TPS-COM-007 Connection establishment

When the driver initiates formation or joining, the on-board system shall establish vehicle-to-vehicle (V2V) communication with the relevant trucks to exchange identification and admission information.

### TPS-COM-008 Periodic vehicle updates

While the truck is a platoon member, the on-board system shall periodically share its current motion and intended changes in longitudinal motion with other platoon members. The exchanged data shall allow recipients to determine its freshness and validity.

### TPS-COM-002 Incoming-message validation

When a V2V message arrives, the on-board system shall verify its validity, origin, relevance and freshness before using its contents. When receiving a membership change, the system shall verify that the original decision maker was authorised to make that change.

### TPS-COM-003 Local control authority

The on-board system shall use remote motion information only as input to local control decisions and shall never forward it directly to an actuator as a command.

### TPS-COM-009 Reliable membership updates

When platoon membership changes, the on-board system shall ensure reliable delivery of the change to reachable members and preserve the order of dependent changes. The system shall prevent duplicate messages from causing repeated membership changes.

### TPS-COM-004 Communication recovery

When a required communication link is lost, the on-board system shall attempt to restore it. While recovery is in progress, the system shall continue local monitoring and all available control functions without delaying a control response or driver intervention.

## 4. Longitudinal Control

### TPS-LON-001 Adaptive Cruise Control (ACC)

When the ACC operating conditions are met, the on-board system shall make ACC available to standalone trucks, leaders and followers. While ACC is active, the system shall use local measurements to maintain a safe gap to the vehicle ahead or, on a clear road, regulate speed towards the set speed.

### TPS-LON-002 Cooperative Adaptive Cruise Control (CACC)

The on-board system shall permit CACC only for a confirmed follower with valid local measurements and valid cooperative data from trucks ahead. While CACC is active, the system shall use these inputs to regulate speed and following distance.

### TPS-LON-003 Fallback to ACC

If CACC becomes unavailable while ACC remains available, then the on-board system shall switch to ACC without waiting for communication recovery or a membership timeout.

### TPS-LON-004 Automatic restoration

When the conditions required for CACC operation are consistently met following a temporary fallback to ACC, the on-board system shall automatically restore CACC if the truck has remained in ACC and retained platoon membership throughout the fallback. When longitudinal control switches to Manual or membership changes to Standalone, the system shall cancel automatic restoration until the driver requests CACC again.

## 5. Lateral Control

### TPS-LAT-001 Lane Following Assist (LFA) availability

When the required local measurements, a reliable path and steering capability are available, the on-board system shall permit LFA regardless of platoon membership or longitudinal control mode.

### TPS-LAT-002 Path following

While LFA is active, the on-board system shall determine a path using lane markings or the locally observed position of a suitable vehicle ahead and generate steering commands to follow that path.

## 6. Driver Interaction

### TPS-DRV-007 Mode activation

When the driver requests ACC, CACC or LFA, the on-board system shall check the operating conditions for that mode. The system shall activate the mode only if all conditions are met and a usable control result is available. If the requested mode cannot be activated, then the system shall inform the driver and keep the current mode if it remains available.

### TPS-DRV-002 Driver information

The on-board system shall display the membership state, platoon role where applicable, and both active control modes. It shall notify the driver of mode changes, membership request outcomes and faults requiring attention.

### TPS-DRV-004 Resuming manual control

When the driver intervenes with the pedals, the steering wheel or both, the on-board system shall immediately return the corresponding control functions to the driver, even during a minimum risk manoeuvre. The system shall continue unaffected functions and platoon data exchange.

## 7. Exceptional Driving Situations

### TPS-GAP-003 Vehicle cut-in

When another vehicle cuts in between the truck and its platoon predecessor during automated following, the on-board system shall respond to the new vehicle ahead and suspend cooperative following of the platoon predecessor. The system shall verify the current predecessor and reassess control readiness before resuming cooperative following. The system shall retain platoon membership unless a separate condition for leaving or removal applies.

### TPS-EXC-001 Coordinated emergency braking

When the on-board system detects a need for emergency braking, it shall alert the other members without delaying the local response. When the system detects a hazard or receives a valid emergency braking alert, it shall independently determine the required braking response based on the current driving conditions.

## 8. Failure Handling and Minimum Risk Manoeuvres

### TPS-MRM-001 Loss of capability

While an automated control function is active, the on-board system shall monitor the availability and validity of its required inputs and compare the vehicle’s actual response with the commanded motion to detect loss of control capability.

### TPS-MRM-002 Immediate intervention

If automated longitudinal control is active and neither ACC nor CACC can continue, then the on-board system shall immediately start a Longitudinal Minimum Risk Manoeuvre (LoMRM). If active LFA cannot continue, then the system shall immediately start a Lateral Minimum Risk Manoeuvre (LaMRM). When either manoeuvre starts, the system shall simultaneously ask the driver to resume control of the affected function.

### TPS-MRM-003 Continued control

While a minimum risk manoeuvre is active, the on-board system shall use the remaining measurements and capabilities to reduce risk. It shall continue to control each affected function until the driver resumes that function. Possible responses include restricted driving, deceleration and a controlled stop.

## 9. Non-functional Requirements

Quantitative verification requires agreed values for the timing limits and maximum platoon size.

### TPS-NFR-001 Timing

The on-board system shall publish required vehicle updates within the configured maximum update interval and issue control commands within the configured response deadline for each active function.

### TPS-GAP-002 Safety over efficiency

When meeting a fuel-efficiency target would violate a safe following limit, the on-board system shall observe the configured limit.

### TPS-NFR-002 Message protection

The on-board system shall authenticate the origin of V2V messages, verify their integrity and prevent replayed messages from causing a repeated action.

### TPS-NFR-003 Capacity

While the platoon is at its configured maximum size, the on-board system shall meet the same timing and message processing requirements as at smaller supported sizes.

### TPS-NFR-004 Diagnostics

When a control mode or membership state changes or a required link fails, the on-board system shall record the event time, previous and resulting state, cause and relevant vehicle identifiers.

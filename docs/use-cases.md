# Use Cases

## Use Case List

| ID | Use case | Description |
|---|---|---|
| UC-01 | [Join a Platoon](#UC-01) | Join an existing platoon, establish stable exchange of the required data, and transfer vehicle control to the on-board system. |
| UC-02 | [Follow in a Platoon](#UC-02) | Control a follower truck using local measurements and required platoon data to maintain the target distance during travel. |
| UC-03 | Leave a Platoon | Carry out a driver-requested, planned departure with advance notification, preparation for manual control, and an organised end to platoon participation. |
| UC-04 | [Handle a Vehicle Cut-in](#UC-04) | Handle a non-platoon vehicle entering the gap while retaining platoon membership, communication, the platoon ID, and data exchange. Sub-platoon generation and Platoon reassembly are parts of this behaviour, not separate use cases. Each sub-platoon controls its movement independently; the driver takes control of the first truck in the rear group. The intended outcome is automatic restoration of the original platoon after the intervening vehicle leaves, without creating the platoon again or making every member rejoin. Failure to reassemble is an alternative outcome. |
| UC-05 | [Recover from Communication Loss](#UC-05) | Attempt to restore required communication within a defined waiting period instead of immediately removing the truck from the platoon. Account for unavailable current data when controlling distances, and provide a defined outcome if recovery fails. |
| UC-06 | Handle Invalid Required Data | Handle missing or invalid required local data or data received from another truck while communication may still be available. Distinguish the affected sources, adapt operation, allow recovery where possible, and determine whether continued participation remains possible. |
| UC-07 | Take Over Vehicle Control | Allow the driver to regain control directly through the vehicle controls without first requesting a planned departure. A temporary takeover need not end communication or membership; subsequent resumption or departure remains to be specified. |
| UC-08 | Respond to a Collision | Collision-response behaviour(?); the scope and response have not yet been discussed. |
| UC-09 | Perform Coordinated Emergency Braking | Coordinate the truck's braking response with other platoon participants and local observations in an emergency. The activation criterion remains to be defined; a complete stop is a possible outcome, not the definition of emergency braking. |
| UC-10 | Split a Platoon | **Future functionality; implementation is not committed.** Organise a planned division into independent platoons. This is distinct from an unsuccessful attempt to reassemble after a cut-in. |
| UC-11 | Create a Platoon | Initialise a platoon with the initiating truck as its leader and make it ready to accept follower trucks. The leader remains under manual control. The initial group may contain only the leader; a joining truck uses the same joining concept regardless of the existing member count. |
| UC-12 | Transfer Vehicle Control to the Driver | Prepare and request a system-managed handover, maintain the available control while awaiting a response, and confirm actual driver takeover. An unanswered request leads to the applicable response, potentially an MRM, rather than an assumed transfer. |
| UC-13 | Perform a Minimum Risk Manoeuvre | Reduce risk when normal operation or a control handover cannot be completed. Behaviour depends on the situation and remaining capabilities; the choice between continued movement and a controlled stop remains to be agreed. |

---
<a id="UC-01"></a>
## UC-01: Join a Platoon

### Overview

| Field | Description |
|---|---|
| ID | UC-01 |
| Name | Join a Platoon |
| Primary actor | Driver of the joining truck. |
| Supporting actors | On-board systems of the existing platoon; dispatch service. |
| Goal | To join an existing platoon and transfer vehicle control from the driver to the on-board system for automatic platoon following. |
| Preconditions | The driver has positioned the truck behind the platoon and remains in control. All on-board system elements required for joining are operational, and the required input data are available and valid. New trucks join only at the rear of the platoon. |
| Trigger | The driver presses the Join button. |
| Successful outcome | Platoon admission is confirmed, the communication connection is established, and a stable exchange of the required telemetry data is achieved. The driver and dispatch service are notified of admission. The on-board system takes control of acceleration, braking, and steering and notifies the driver that automatic platoon-following mode is active. This transfer of control completes the use case. |
| Unsuccessful outcome | Joining is not completed, and automatic platoon-following mode is not activated. Notifications depend on the alternative course. The system awaits further commands. |

### Basic Course

1. The driver presses the Join button on the on-board system interface.
2. The on-board system checks the operational readiness of the required elements and the availability and validity of the required input data.
3. The on-board system establishes a wireless communication connection with the platoon.
4. The on-board system and the participating platoon systems perform the admission checks and confirm joining eligibility.
5. The on-board system starts transmitting its own truck telemetry and receiving the required telemetry from the platoon.
6. The on-board system confirms that the exchange of the required data is stable.
7. The on-board system informs the driver and dispatch service that the truck has successfully joined the platoon. The driver notification indicates that automatic control will activate shortly.
8. After the driver-notification interval has elapsed, provided that activation readiness is maintained, the on-board system takes control of acceleration, braking, and steering and notifies the driver that automatic platoon-following mode is active. No additional driver confirmation is requested.

### Alternative Courses

| ID | Reference | Condition | Response and outcome |
|---|---|---|---|
| A1 | Step 2 | A required element is not operational, or required input data are missing or invalid. | The system rejects the joining attempt before attempting a connection, informs the driver and dispatch service of the reason, and awaits further commands. Automatic control is not activated. |
| A2 | Step 3 | A communication connection cannot be established. | The system retries within a connection-establishment timeout. If no connection is established before the timeout, it informs the driver and awaits further commands. The driver decides whether to initiate another attempt or notify the dispatch service. Automatic control is not activated. |
| A3 | Step 4 | Admission checks fail. | The system informs the driver and dispatch service that admission was unsuccessful and awaits further commands. Automatic control is not activated. |
| A4 | Steps 3-8, before control transfer | A required element fails, or required input data become missing or invalid before automatic control is activated. | The system terminates the joining procedure, informs the driver and dispatch service, and awaits further commands. Automatic control is not activated. |
| A5 | Steps 5-6 | The connection is established, but a stable exchange of the required data is not achieved. | Pending team agreement. The proposed approach is to continue attempting to achieve stable data exchange within a separate timeout longer than the connection-establishment timeout. The final timeout response and notifications remain to be defined. Automatic control is not activated while stable exchange has not been achieved. |
| A6 | Steps 7-8, before control transfer | Previously stable exchange of required platoon data is lost during the driver-notification interval. | Automatic control is not activated. The detailed recovery or termination response and notifications remain to be agreed (O6). |

### Open Issues

| ID | Issue |
|---|---|
| O1 | Define which telemetry data are required and the criteria for stable exchange, including freshness, validity, and observation duration. |
| O2 | Define the required elements and input-data validity criteria for joining and automatic control activation. |
| O3 | Define the admission checks, participating systems, and responsibility for admission confirmation. |
| O4 | Define the connection-establishment timeout and retry policy. |
| O5 | Agree on A5, including the stable-exchange timeout, its relationship to the connection-establishment timeout, and the response on expiry. |
| O6 | Define the driver-notification interval and the response if activation readiness is lost during that interval, including A6. Review activation conditions as part of the subsequent control and safety specification. |
| O7 | Ongoing automatic-following behaviour, including continuous readiness monitoring and inter-vehicle distance adjustment after control transfer, is described in UC-02. Its detailed control and safety conditions remain to be specified. |

---
<a id="UC-02"></a>
## UC-02: Follow in a Platoon

### Overview

| Field | Description |
|---|---|
| ID | UC-02 |
| Name | Follow in a Platoon |
| Primary actor | Driver of the follower truck. |
| Supporting actors | Other platoon on-board systems; vehicle systems providing measurements and executing control commands; dispatch service for applicable notifications. |
| Goal | To travel as a follower in the platoon under automatic vehicle control while maintaining the target distance to the preceding vehicle.|
| Preconditions | UC-01 has completed successfully: the truck is a follower in the platoon, automatic platoon-following mode is active, and the driver has been notified. The required on-board system elements are operational, required local input data are available and valid, and stable exchange of required platoon data is maintained. |
| Trigger | Completion of the transfer of vehicle control to the on-board system in UC-01 starts ongoing automatic following. |
| Successful outcome | Automatic following is provided while operating conditions remain satisfied. In a normal termination, control is transferred to the driver following a planned handover or driver-initiated takeover. Ending automatic following does not by itself terminate communication or platoon membership. |
| Unsuccessful outcome | Normal automatic following is interrupted by a fault, loss of required valid data, or an emergency. The system enters the corresponding response procedure; if the driver does not take control, a Minimum Risk Manoeuvre (MRM) may be required. Manual control is not assumed merely because a takeover request has been issued or the truck has stopped. |

### Basic Course

1. The on-board system continues the automatic control activated in UC-01 by issuing commands to the vehicle's acceleration, braking, and steering systems.
2. The system acquires local measurements describing the truck's motion, the distance to the preceding vehicle, and the operational status of the required elements.
3. The system receives the required platoon telemetry and transmits its own truck telemetry and operating status to the other platoon participants.
4. The system checks the availability, validity, and freshness of the data required for automatic following, including both local measurements and received platoon data.
5. Using these data, the system determines the target distance to the preceding vehicle and the corresponding vehicle control commands.
6. The system sends the commands to the vehicle's actuator systems, monitors the resulting motion and distance, and updates the commands accordingly. Steering is represented in a simplified form; the project focuses on longitudinal control and distance maintenance.
7. The system repeats steps 2-6 while automatic following remains active and its operating conditions are satisfied. A request to leave, driver takeover, fault, loss of required valid data, or a stop is handled through the corresponding alternative course.

### Alternative Courses

| ID | Reference | Condition | Response and outcome |
|---|---|---|---|
| A1 | Step 7 | The driver requests a planned departure from the platoon. | The system starts the planned departure and control-handover procedure. It reports that the truck is leaving while communication remains active, prepares the inter-vehicle distance for handover, and requests the driver to take control. Automatic control continues during preparation and while awaiting takeover, subject to the system's remaining capabilities. Following ends when the driver actually takes control or another response procedure supersedes it. Network disconnection and final removal from the platoon are separate departure steps. |
| A2 | Any active step | The driver initiates a manual takeover. | The system recognises the takeover and changes the control status to manual. Detailed takeover detection, command arbitration, and functions remaining active after takeover require team agreement. Communication disconnection is not an automatic consequence of takeover. |
| A3 | Steps 2-6 | A required element fails, or data required for automatic following become missing or invalid. | The system interrupts normal cooperative following, notifies the driver, and invokes the applicable fault-response procedure. Local operation, a takeover request, and an MRM depend on the fault and remaining capabilities. The detailed responses and notifications are specified separately. |
| A4 | Steps 2-7 | Emergency braking brings the truck to a complete stop. | Communication with the platoon remains active. Automatic following ends, and the driver is requested to assume manual control. If the driver does not respond, control is not recorded as transferred; the truck must be held at standstill through the applicable response procedure. Automatic following is restored only through a separate driver-initiated resumption procedure. |
| A5 | Step 7 | Normal driving brings the truck to a complete stop. | For the current project model, standstill is also treated as a termination of automatic following, with communication retained. Control handover and later resumption follow the same principles as A4. |
| A6 | During a control-handover procedure | The driver does not respond to a takeover request. | The system continues the available automatic control while awaiting a response within a takeover timeout and escalates warnings. Other platoon drivers may be notified to attempt contact. If the driver remains unresponsive, the system records the absence of a response and invokes an MRM. Its actions depend on traffic conditions and remaining capabilities; they may include hazard warning lights and a controlled stop. Continued movement versus stopping, timing, and notification details require team agreement. An urgent fault may require a response before the timeout expires. |
| A7 | Steps 2-6 | A vehicle outside the platoon enters the gap ahead. | The system uses local measurements to control the distance to the actual preceding vehicle rather than assuming that it remains the preceding platoon truck. Use of cooperative data and the conditions for local operation or handover must be defined in the related control specification. |

Detailed procedures for planned departure, control handover, fault handling, MRM, and resumption are outside the basic course of this use case and will be specified separately. Leader departure, leader-role transfer, and dissolution of a two-truck platoon are related platoon-management scenarios, not part of this follower's normal basic course.

### Open Issues

| ID | Issue |
|---|---|
| O1 | Define target-distance criteria, permitted deviations, and the operating conditions for automatic following. |
| O2 | Define the required local and received data, their sources, validity and freshness criteria, and the required elements. Missing data from an arbitrary truck ahead do not automatically imply loss of required data. |
| O3 | Define the simplified steering representation and the longitudinal control behaviour without assuming a particular control algorithm at this stage. |
| O4 | Specify the planned departure and handover procedure, takeover timeout, warning escalation, and reliable detection that the driver has actually taken control. |
| O5 | Specify which control or assistance functions remain active after driver takeover and how conflicting commands are handled. |
| O6 | Distinguish fault categories, remaining capabilities, permitted local operation, notifications, and conditions requiring immediate intervention. |
| O7 | Specify MRM selection and behaviour, including when continued movement is permitted, when and how to stop, standstill holding, and notifications to the platoon and dispatch service. |
| O8 | Define the driver-initiated procedure and readiness checks for resuming automatic following after a stop or interruption. |
| O9 | Specify behaviour when a non-platoon vehicle becomes the actual preceding vehicle, including the use of cooperative data. |
| O10 | Define the separate leader-departure, role-transfer, and two-truck platoon-dissolution scenarios and their effects on a follower. |

---
<a id="UC-04"></a>
## UC-04: Handle a Vehicle Cut-in

>Notes from the online meeting.
>1. Cut-off
>Sub platoon generation
>	- The trucks (Lead)A-B-C-D are together in a platoon.
>	- There's a cut-off between A-B and C-D.
>	- Trucks C-D handle the emergency automatically.
>	- The driver of C is informed to take manual control.
>	- Two sub platoons are generated: (Lead)A-B and (Lead)C-D
>
>Platoon reassemble
>	- An automatic mechanism triggers the reassemble of the Platoon.
>	- The full platoon is again formed (Lead)A-B-C-D.
>
>Sub-platooning -> Independent platoons
>    - The two independent platoons A-B and C-D
>
>A-B_C-D<br>
>A-B-C_D<br>
>A_B-C-D<br>


### Overview

| Field | Description |
|---|---|
| ID | UC-04 |
| Name | Handle a Vehicle Cut-in |
| Primary actor | Driver of Truck C, the first truck of the rear sub-platoon, who is requested to take manual control following the cut-in. |
| Supporting actors | On-board systems of the other platoon trucks; vehicle systems providing sensor measurements and executing control commands; drivers of the affected trucks; dispatch service for applicable notifications. |
| Goal | To handle a vehicle cut-in while preserving platoon membership and communication, and automatically restore the original platoon when conditions permit without requiring all trucks to rejoin. |
| Preconditions | Trucks A-B-C-D are traveling together in an active platoon, with Truck A as the leader and Trucks B, C, and D operating in automatic platoon-following mode. The required on-board systems are operational, local sensor measurements are available and valid, and stable communication and exchange of required platoon data are maintained between the participating trucks. |
| Trigger | A non-platoon vehicle enters the gap between two consecutive platoon trucks, specifically between Trucks B and C in the reference scenario, interrupting the normal platoon formation. |
| Successful outcome | The cut-in is detected, and Trucks C and D automatically adjust their motion to maintain safe distances. The original formation temporarily operates as two sub-platoons, A-B and C-D, with Truck C acting as the temporary leader of the rear group. The driver of Truck C is requested to take manual control. Original platoon membership and communication are preserved. Once the intervening vehicle leaves and the required safety and control conditions are satisfied, the system initiates reassembly and restores the original A-B-C-D formation without requiring the trucks to rejoin the platoon. |
| Unsuccessful outcome | The original platoon cannot be safely reassembled because the intervening vehicle remains, required communication or sensor data become unavailable, or merge conditions are not satisfied. Reassembly is postponed or cancelled, and the affected trucks remain in their permitted safe operating modes. If the driver fails to confirm takeover within the configured reaction interval, Truck C initiates a minimal-risk stop and notifies reachable platoon members. |


### Basic Course

1. Trucks A, B, C, and D travel together in an active platoon led by Truck A. Trucks B, C, and D operate in automatic platoon-following mode, maintaining their target distances from the preceding trucks while exchanging the required platoon data.
2. A non-platoon vehicle enters the gap between Trucks B and C, interrupting the original platoon formation.
3. The on-board system of Truck C detects the intervening vehicle using local sensor measurements. It identifies that Truck B is no longer the immediately preceding vehicle and recognizes the interruption of normal platoon-following conditions.
4. Truck C automatically adjusts its longitudinal control to maintain a safe distance from the intervening vehicle. Truck D continues adjusting its motion relative to Truck C. The affected trucks prioritize safe distance maintenance during the cut-in.
5. The on-board systems exchange information about the cut-in event and notify the affected drivers. Truck C's on-board system initiates transition-to-manual mode and requests driver takeover. During the configured driver reaction interval, it maintains local sensor-based control and monitors for confirmed takeover. If the driver does not confirm takeover before the interval expires, the system initiates a minimal-risk stop and notifies reachable platoon members.
6. The original platoon temporarily operates as two independent sub-platoons: A-B, led by Truck A, and C-D, with Truck C acting as the temporary leader. Each sub-platoon maintains appropriate distances independently. The original platoon membership, platoon ID, and communication between the participating trucks are preserved.
7. While the sub-platoons operate separately, the on-board systems continuously monitor the intervening vehicle, local sensor measurements, relative positions and speeds, communication status, and the operating conditions required for reassembly.
8. When the intervening vehicle leaves the gap between Trucks B and C, the system checks whether the original formation can be safely restored. The checks include required inter-vehicle distances, relative speeds, communication availability, and readiness of the relevant control functions.
9. Once the configured merge-readiness and authorization conditions are satisfied, the on-board systems initiate the coordinated platoon-merge procedure. Valid role and position assignments are established before changes are applied. The rear group adjusts its motion to restore the original truck order and required following distances. Resumption of automatic control follows the applicable driver-initiated activation procedure.
10. After the original A-B-C-D formation has been restored and the required automatic control and communication conditions are satisfied, the system returns to normal platoon-following operation. The affected drivers are notified, and the temporary sub-platoon arrangement ends without requiring the trucks to leave and rejoin the original platoon.


### Activity Diagram

![UC-04: Handle a Vehicle Cut-in](UseCaseDiagrams/UC-004_HandleVehicleCutIn.png)


### Alternative Courses

| ID | Reference | Condition | Response and outcome |
|---|---|---|---|
| A1 | Steps 3-4 | The cut-in creates an immediate collision risk or requires emergency braking. | The affected trucks initiate the emergency braking procedure and notify the relevant drivers. Normal sub-platoon operation is interrupted until safe conditions are restored. |
| A2 | Steps 5-6 | The driver of Truck C does not respond to the manual takeover request. | The on-board system maintains local sensor-based control during the driver reaction interval. If takeover is not confirmed before the configured timeout, it initiates a minimal-risk stop, notifies reachable platoon members, and gradually brings the truck to a stop. |
| A3 | Steps 6-8 | The intervening vehicle remains between Trucks B and C. | The two sub-platoons continue operating independently while maintaining safe distances. Reassembly is postponed until the vehicle leaves and the required conditions are satisfied. |
| A4 | Steps 6-9 | Required communication or sensor data become unavailable or invalid. | The system maintains local safety and attempts communication recovery where applicable. If a required link cannot be restored within the configured limit, the system initiates transition-to-manual mode. Reassembly is suspended until the required conditions are restored. |
| A5 | Steps 8-10 | Reassembly is unsafe, unauthorized, or interrupted by an unsafe condition. | The system postpones or cancels reassembly and does not apply new role or position assignments. The affected trucks remain in the permitted operating mode or execute the applicable safety procedure. |

### Open Issues

1. Define the criteria and sensor measurements required to reliably detect a vehicle cut-in.
2. Define whether A-B and C-D remain temporary sub-platoons or become separate active platoons, including membership and leadership assignments.
3. Specify how confirmed manual takeover, driver reaction timeout, and minimal-risk stopping affect the rear group C-D.
4. Clarify whether automatic reassembly follows the authorized platoon-merge procedure, including readiness, role assignments, and driver- initiated control resumption.
5. Define how the system handles unsuccessful reassembly, including communication failures and unsafe operating conditions.

---

<a id="UC-05"></a>
## UC-05: Recover from Communication Loss

>Notes from the online meeting.
> 4.1. On-board system lost connection with platoon
>	- The trucks (Lead)A-B-C are together in a platoon.
>    - On-board system lost connection to other platoon trucks
>    - Trying to reconnect - ACC scenario - Inform driver "Be prepared for possible manual driving"
>    - Successful - Follow in a Platoon - Inform driver "Connection ok"
>    - Unsuccessful - Standalone mode - Manual driving
>
> 4.2. Platoon lost connection with some thuck
>	- The trucks (Lead)A-B-C are together in a platoon.
>    - On-board system lost connection to one some truck in front of mine
>    - Subplatooning use case
>
><-<-<-<-<-<-<-<-<-<-<-<
>
>A - B - C - D* - E - F<br>
>A* - B - C - D - E - F<br>
>A - B* - C - D - E - F<br>
>A - B - C - D - E - *F<br>
>A - B - C - D - *E - F<br>

### Overview

| Field | Description |
|---|---|
| ID | UC-05 |
| Name | Recover from Communication Loss |
| Primary actor | _ |
| Supporting actors | _ |
| Goal | To recover required communication without unnecessary loss of platoon membership, while maintaining appropriate distance control during the interruption and providing a defined outcome if recovery fails. |
| Preconditions | _ |
| Trigger | _ |
| Successful outcome | _ |
| Unsuccessful outcome | _ |

### Basic Course

1. _
2. _

### Alternative Courses

| ID | Reference | Condition | Response and outcome |
|---|---|---|---|
| A1 | _ | _ | _ |

### Open Issues

---

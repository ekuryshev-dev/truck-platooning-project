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
| Primary actor | _ |
| Supporting actors | _ |
| Goal | To handle a vehicle cut-in while preserving platoon membership and communication, and automatically restore the original platoon when conditions permit without requiring all trucks to rejoin. |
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
<a id="UC-05"></a>

## UC-05: Recover from Communication Loss

### Overview

| Field | Description |
|---|---|
| ID | UC-05 |
| Name | Recover from Communication Loss |
| Primary actor | Driver of the affected truck. |
| Supporting actors | Immediate platoon neighbours (predecessor and/or follower on-board systems); vehicle systems providing local measurements and executing control commands. |
| Goal | To keep the truck safely controlled and the driver informed during a loss of periodic V2V communication with an immediate neighbour, recover cooperative operation if the link stabilizes within the timeout, or cleanly update the local platoon roster and hand over control if the link is permanently lost. |
| Preconditions | The truck is a member of an active platoon with a valid `local roster` (`vehicle_id`, `position`, `status`, `ip_address`) and synchronised clocks. Each truck independently tracks `forward_link_status` (link to its immediate predecessor, if `position > 0`) and `rear_link_status` (link to its immediate follower, if it is not the tail). The affected link status is `Healthy`. If the affected link is the forward link, automatic platoon-following mode (`UC-02`) is active and local distance data to the vehicle ahead are available and valid. |
| Trigger | The on-board system detects that no protocol-valid, fresh periodic V2V telemetry message has been received within `T_DEGRADED` from the immediate predecessor (`forward_link_status`, raised by `UC-02` link monitoring) or from the immediate follower (`rear_link_status`, see A1). |
| Successful outcome | `N_RECOVERY` consecutive protocol-valid and fresh periodic telemetry messages are received from the affected neighbour before `T_V2V_TIMEOUT` expires. The affected link status returns to `Healthy`, the driver is informed (for forward recovery), platoon membership remains unchanged, and control returns to `UC-02` (`[automatic following permitted]`), which re-evaluates peer data sufficiency for CACC. |
| Unsuccessful outcome | Communication is not restored before `T_V2V_TIMEOUT` expires (or recovery becomes impossible). The affected link status is set to `Lost`, unreachable platoon members are removed from the `local roster`, and a `MembershipChange (leave)` message is propagated hop-by-hop to the remaining reachable neighbour (or the truck transitions to `Standalone` if isolated). For a lost forward link, cooperative following ends and vehicle control is handed over to the driver via `UC-12` (which handles takeover confirmation and escalation to `UC-13` MRM if needed). |

### Parameters

| Parameter | Value | Meaning |
|---|---|---|
| `T_DEGRADED` | | Maximum periodic telemetry message age from an immediate neighbour before that link is considered `Degraded`. |
| `T_V2V_TIMEOUT` | | Maximum time a link remains `Degraded` before it is declared `Lost` and membership removal is triggered. |
| `N_RECOVERY` | | Consecutive fresh and protocol-valid periodic telemetry messages required to restore a link to `Healthy`. |
| `h_CACC` | | Cooperative time gap. |
| `h_ACC` | | Standalone safe time gap used during local-sensor ACC fallback. |

**Scope & P2P Notes:**
* **Telemetry vs. Membership Messages:** Although periodic telemetry is broadcast to all trucks within direct radio range, `T_DEGRADED` and `N_RECOVERY` only evaluate periodic telemetry filtered by the immediate predecessor's or immediate follower's `vehicle_id`. Asynchronous `MembershipChange` messages are exchanged hop-by-hop with FIFO queues and per-hop ACKs and do not drive link-health timeouts.
* **Protocol Validity vs. Control Sufficiency:** *Protocol-valid* means accepted by message validation (schema, sender and platoon identity, integrity, sequence, freshness). `UC-05` evaluates link health only; checking whether message content is sufficient for CACC belongs to `UC-02`.
* **Per-Link Independence:** Each truck monitors its immediate forward and rear links independently. The first truck (`position = 0`) has no `forward_link_status` (only A1 applies); the tail truck has no `rear_link_status`. If both links degrade (simultaneously or at different times), `UC-05a` and `UC-05b` execute concurrently. A bidirectional break between trucks `X` (ahead) and `Y` (behind) triggers A1 (`UC-05b`) on `X` and the Basic Course (`UC-05a`) on `Y` in parallel.

### Basic Course (Forward Recovery)

1. The on-board system detects that no protocol-valid, fresh periodic V2V telemetry message has been received from the immediate predecessor within `T_DEGRADED`.
2. The on-board system sets `forward_link_status` to `Degraded`, stops using the predecessor's motion intent as a control input, starts the `T_V2V_TIMEOUT` timer, and sets `recovery_cnt` to `0`.
3. The on-board system switches longitudinal control to local-sensor operation (ACC fallback) and commands a smooth deceleration to progressively increase the time gap from `h_CACC` toward `h_ACC`.
4. The on-board system displays the degraded forward link state and warns the driver: *"Be prepared for possible manual driving"*.
5. The on-board system evaluates each incoming periodic telemetry message from the immediate predecessor. If a fresh and protocol-valid message is received, it increments `recovery_cnt` (otherwise see A2). This repeats until `recovery_cnt` reaches `N_RECOVERY`.
6. `recovery_cnt` reaches `N_RECOVERY` before `T_V2V_TIMEOUT` expires. The on-board system sets `forward_link_status` to `Healthy` and stops `T_V2V_TIMEOUT`.
7. The on-board system notifies the driver: *"Connection OK"*.
8. The on-board system returns control to `UC-02` (`[automatic following permitted]`) without changing platoon membership. `UC-02` re-evaluates whether peer data content is sufficient to resume CACC (`h_CACC`). The use case ends.

### Alternative Courses

| ID | Reference | Condition | Response and outcome |
|---|---|---|---|
| A1 | Trigger / Step 1 | The link with the immediate follower exceeds `T_DEGRADED` (`UC-05b`). (For the first truck at `position = 0`, only A1 applies; if both links fail simultaneously, Basic Course and A1 execute in parallel.) | The on-board system sets `rear_link_status` to `Degraded`, starts `T_V2V_TIMEOUT`, initializes `rear_recovery_cnt = 0`, and keeps longitudinal motion control (`UC-02` or manual driving) unchanged. If `N_RECOVERY` consecutive valid periodic messages arrive from the follower before timeout, `rear_link_status` returns to `Healthy` and the use case ends. If `T_V2V_TIMEOUT` expires, the system sets `rear_link_status` to `Lost`, warns the driver (*"Lost follower"*), removes the follower and any unreachable trailing trucks from its `local roster`, and propagates `MembershipChange (leave, reason: Loss of contact)` to its immediate predecessor (if any). If no reachable members remain in the roster, the truck transitions to `Standalone`. The use case ends. |
| A2 | Step 5 | A periodic message from the immediate predecessor is missed, stale, or fails protocol validation before `N_RECOVERY` is reached. | The on-board system resets `recovery_cnt` to `0`, keeps `forward_link_status` as `Degraded`, continues opening or maintaining the safe gap `h_ACC`, and returns to Step 5 while `T_V2V_TIMEOUT` is running. |
| A3 | Step 5 | `T_V2V_TIMEOUT` expires without stable forward recovery. | The on-board system sets `forward_link_status` to `Lost`, ends cooperative following with the predecessor, and keeps temporary local sensor-based ACC control. Even if a farther truck ahead remains within radio range, cooperative following cannot bridge over the physically present predecessor. The system removes the predecessor and all preceding trucks from its `local roster`. If trailing members remain in the roster, this truck becomes `position = 0` of the resulting sub-platoon and propagates `MembershipChange (leave, reason: Loss of contact)` to its immediate follower; if no other members remain, it transitions to `Standalone`. Finally, the system invokes `UC-12` (Transfer Vehicle Control to the Driver) and returns `[automatic following not permitted]` to `UC-02`. Driver takeover confirmation and escalation to `UC-13` (MRM) are handled within `UC-12`. The use case ends. |
| A4 | Step 2 until the end | A critical collision risk is detected by local sensors. | The on-board system interrupts the gap-opening manoeuvre and hands over to `UC-09` (Perform Coordinated Emergency Braking). The use case ends. |
| A5 | Step 2 until the end | The driver intervenes on steering, throttle, or brake. | The on-board system recognises the manual override and hands over to `UC-07` (Take Over Vehicle Control). The use case ends. |
| A6 | Step 2 until the end | A non-platoon vehicle is detected cutting into the gap ahead. | The on-board system hands over to `UC-04` (Handle a Vehicle Cut-in). The use case ends. |
| A7 | Step 3 until the end | Local distance data to the vehicle ahead become unavailable or invalid. | ACC fallback is not possible. The on-board system stops waiting for recovery, updates the `local roster` and propagates `MembershipChange (leave)` as in A3, and immediately invokes `UC-12`. (Invalid local data without communication loss is covered by `UC-06`.) The use case ends. |

*(Note: Receiving a verified `REJECTED / UNKNOWN_MEMBER` response to a `MembershipChange` triggers immediate separation from that group without waiting for `T_V2V_TIMEOUT`, as defined in the P2P membership protocol; regaining radio contact later does not automatically reunite separated sub-platoons, which must rejoin one truck at a time via `UC-01`.)*

### Open Issues

| ID | Issue |
|---|---|
| O1 | Define the exact deceleration and jerk limits (e.g., $\le 1.5\text{ m/s}^2$) during Step 3 so that opening the gap from `h_CACC` to `h_ACC` does not trigger unnecessary emergency braking in trailing trucks. |
| O2 | At highway speeds, opening the gap from `h_CACC` to `h_ACC` may take longer than `T_V2V_TIMEOUT`. Define whether gap opening continues during `UC-12` until driver takeover is completed, and what target gap applies. |
| O3 | Finalise the V2V periodic broadcast rate, freshness limit, and exact protocol validation rules (authentication, integrity, sequence handling) in relation to `T_DEGRADED`. |
| O4 | Define post-recovery hysteresis if `forward_link_status` degrades again immediately after returning to `UC-02` in Step 8. |
| O5 | Define detection and cleanup for asymmetric (one-way) link failure (e.g., truck `D` stops hearing `C` and splits off, while `C` still receives `D`'s broadcasts)—such as including the current predecessor ID in periodic telemetry or relying on `UNKNOWN_MEMBER`. |
| O6 | Align the P2P membership protocol with physical safety for an isolated middle truck (`A — B × C × D — E`): confirm that `D` never bridges CACC directly to `B` while `C` remains physically in the lane between them. |

### Activity Diagrams

The behavioral flow is structured hierarchically: the **Overview** dispatches each immediate-neighbour link timeout to an independent sub-activity (`UC-05a` for the forward link and `UC-05b` for the rear link). Because both links are monitored independently, `UC-05a` and `UC-05b` can execute concurrently.

#### Overview (Link Dispatch)

![Activity Diagram: UC-05 - Overview](./UseCaseDiagrams/UC-005_RecoverFromCommunicationLoss.png)

#### UC-05a: Forward Link Loss (Basic Course & A2–A7)

Covers loss of periodic telemetry from the immediate predecessor, ACC fallback, recovery monitoring (`N_RECOVERY`), safety/override interrupts, `local roster` updates, and handover to `UC-12`.

![Activity Diagram: UC-05a - Forward Link Loss](./UseCaseDiagrams/UC-005a_RecoverFromCommunicationLoss.png)

#### UC-05b: Rear Link Loss (Alternative A1)

Covers loss of periodic telemetry from the immediate follower, recovery monitoring, driver warning (*"Lost follower"*), and `MembershipChange (leave)` propagation without changing longitudinal control.

![Activity Diagram: UC-05b - Rear Link Loss](./UseCaseDiagrams/UC-005b_RecoverFromCommunicationLoss.png)

### Sequence Diagram

Interaction view corresponding to **UC-05a (Forward Link Loss)**, detailing message exchange across on-board subsystems (`V2XCommunicationService`, `SafetySupervisor`, `LocalPerception`, `ActuatorController`, `DriverInterface`) and immediate neighbours during both recovery (Basic Course) and timeout-induced separation (A3).

![Sequence Diagram: UC-05a - Forward Link Loss (Subsystem Level)](./img/UC-005-SequenceDiagram.png)

---

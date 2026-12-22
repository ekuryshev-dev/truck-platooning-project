# UC-04 — Perform Automated Longitudinal Control

[List of use cases](../use-cases.md)

<!-- protocol-toc:start -->
## Contents

- [Overview](#overview)
- [Basic Course](#basic-course)
- [Alternative Courses](#alternative-courses)
- [Open Issues](#open-issues)

<!-- protocol-toc:end -->

## Overview

| Field | Description |
|---|---|
| ID | UC-04 |
| Name | Perform Automated Longitudinal Control |
| Primary actor | Driver |
| Supporting actors | Vehicle systems that supply measurements and execute acceleration and braking commands. Other trucks' on-board systems supply cooperative data for CACC. |
| Goal | Regulate the truck's speed and maintain a safe following distance when there is a vehicle ahead. |
| Preconditions | The on-board system is running. The driver has longitudinal control when initiating a new activation. A driver already using ACC can request CACC within this use case (A2). |
| Trigger | The driver requests adaptive cruise control (ACC) or cooperative adaptive cruise control (CACC). |
| Successful outcome | Automated longitudinal control is maintained as long as the required operating conditions are satisfied. |
| Unsuccessful outcome | The requested mode cannot be activated (A1), or neither mode can continue and the system starts a longitudinal minimum risk manoeuvre (LoMRM) as described in A5. |

### Operating modes

- **ACC** uses local measurements to regulate speed and following distance. The driver sets the cruise speed when activating ACC. With a clear road ahead, ACC aims to maintain that speed. When following another vehicle, it adjusts speed to maintain a safe gap. ACC is available to standalone trucks, platoon leaders and followers.
- **CACC** also requires confirmed platoon membership, an identified immediate predecessor and usable cooperative data from that predecessor. These include speed, measured acceleration and valid **Motion Intent**, the intended longitudinal acceleration or deceleration. When the predecessor is under manual control, its on-board system can estimate this intent from pedal inputs and vehicle data. The receiving truck uses the intent to calculate its own response. Without usable Motion Intent, CACC is unavailable even if speed and measured acceleration are still available.
- Joining a platoon does not activate either mode. Longitudinal control operates independently of lateral control (UC-05). A request to leave (UC-03) does not by itself end UC-04.

### Data and control decisions

Local sensing, V2V exchange and the ACC and CACC calculations can run independently of UC-04. The availability of a calculated result does not activate its mode. Ending UC-04 does not shut down these functions or end platoon membership.

Each mode requires valid, sufficiently recent inputs. Additional inputs may improve the estimate of the truck's response. If an update is missing or invalid, an earlier valid sample may still be used while it remains fresh and applicable to the current situation. A change of predecessor makes the previous truck's data unusable for the new following relationship.

The system checks for stable readiness before activation or restoration. It only uses a control result while the result and its underlying data remain valid for the current vehicle and traffic conditions. Communication recovery (UC-08) runs independently of the decision to continue or change modes.

## Basic Course

1. The driver requests ACC or CACC.
2. The on-board system checks the requested mode's operating conditions, including the availability, validity, freshness and stability of the required inputs.
3. If the requested mode is ready and has a usable control result, the system engages it and indicates the active mode to the driver.
4. The system uses the latest usable local observations of the truck's motion, the road ahead and the status of the required vehicle systems. For CACC, it also uses the current predecessor's cooperative data.
5. The system checks whether the active mode can continue. If a mode change is needed, it follows the applicable alternative course.
6. The system determines the target speed, the required gap when following a vehicle and the corresponding acceleration or deceleration. To smooth changes in acceleration, ACC and CACC both use the truck's measured speed and acceleration. Where available, they also use the acceleration or deceleration requested by the commands actually sent to the engine or brakes.
7. The system selects the valid result for the active mode and sends the corresponding commands to the vehicle. When the truck publishes Motion Intent, it reports the selected action.
8. The system monitors the truck's actual response and the gap to the vehicle ahead, if present.
9. The system repeats steps 4–8 while automated longitudinal control remains active.

## Alternative Courses

The system triggers the corresponding transition in the [Longitudinal Control Mode State Machine](../../behaviour/system-behaviour.md#longitudinal-control-mode-state-machine) when it selects the new mode. For example, loss of CACC readiness can lead to either A3 or A5. The system signals the transition to ACC only when it selects the ACC result.

| ID | Alternative course | Condition | Response and outcome |
|---|---|---|---|
| A1 | Requested Mode Unavailable | At steps 2–3 or in A2, the requested mode is not ready or has no usable result. | The system informs the driver. If activation from Manual fails, the driver retains longitudinal control. If the driver requested CACC while using ACC, ACC continues as long as it remains available. |
| A2 | Driver Requests CACC While ACC Is Active | The driver requests CACC during ACC operation. | The system checks CACC readiness as in steps 2–3. If ready, it selects the CACC result, indicates the change and continues at step 4. Otherwise A1 applies. |
| A3 | CACC Becomes Unavailable | CACC can no longer continue, but ACC remains available. | The system selects the ACC result, indicates the change and continues UC-04 using local data. It acts without waiting for communication to recover or a membership timeout to expire. |
| A4 | CACC Becomes Available Again | After a temporary fallback in A3, CACC readiness has remained stable and automatic restoration is still permitted. | The system selects the CACC result without a new driver request, indicates the change and continues at step 4. If the predecessor changed, the system first confirms the new relationship and verifies readiness using the new predecessor's data. |
| A5 | Automated Longitudinal Control Becomes Unavailable | Neither ACC nor CACC can continue. | The system immediately enters LoMRM and requests that the driver resume longitudinal control. UC-04 ends and UC-10, Perform a Minimum Risk Manoeuvre, takes over. |
| A6 | Driver Resumes Longitudinal Control | The driver takes over longitudinal control during ACC or CACC operation. | The system ends automated longitudinal control and enters Manual as described in UC-06, Resume Manual Control. UC-04 ends. A steering intervention alone does not trigger A6. |
| A7 | Vehicle Cut-in | The system detects a non-platoon vehicle entering the gap between the truck and its platoon predecessor. | UC-04 ends and UC-07, Handle a Vehicle Cut-in, takes over the response to the vehicle now directly ahead. |
| A8 | Emergency Braking | The system determines that coordinated emergency braking is required. | UC-04 ends and UC-09, Perform Coordinated Emergency Braking, takes over the braking response. |

**Automatic restoration (A4).** The system distinguishes ACC selected by the driver from ACC selected after a temporary CACC fallback. Only the latter permits automatic restoration. Entering Manual or Standalone cancels that permission. The driver must request CACC again even if the truck subsequently rejoins the platoon. A change of predecessor alone does not cancel permission.

**Continuity of control (A7–A8).** The receiving use case assumes responsibility for longitudinal control without a gap. Neither event by itself implies a switch to Manual. The receiving use case determines when normal longitudinal control can resume.

## Open Issues

| ID | Issue |
|---|---|
| O1 | How should a follower respond when maintaining the target gap would require exceeding the driver's ACC set speed? Which set speed applies on fallback if the driver activated CACC directly from Manual? |
| O2 | If a follower becomes the leader and later becomes a follower again without entering Standalone or Manual, is automatic CACC restoration still permitted? |

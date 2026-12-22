# On-board State Machines

These three state machines run concurrently and describe different aspects of the truck’s behaviour. They are initialised when the on-board system starts and terminate when it shuts down. Platoon membership alone does not activate CACC or LFA.

## Contents

- [Longitudinal Control Mode State Machine](#longitudinal-control-mode-state-machine)
- [Lateral Control Mode State Machine](#lateral-control-mode-state-machine)
- [Membership State Machine](#membership-state-machine)

## Longitudinal Control Mode State Machine

This machine selects who controls longitudinal motion. In Manual mode, the driver controls the truck’s longitudinal motion using the accelerator and brake pedals. ACC requires valid local sensor measurements, while CACC additionally requires valid cooperative data and confirmed platoon membership. When the driver requests ACC or CACC, the system checks whether the requested mode is ready and activates it if all required conditions are met. Whenever the system requires the driver to resume longitudinal control, it immediately enters LoMRM. In this mode, the system requests the driver to resume manual longitudinal control and applies a risk-reduction strategy appropriate to the situation and available capabilities until the driver actually resumes control. The strategy is not limited to gentle deceleration or stopping.

| State | Definition |
|---|---|
| Manual | The driver controls longitudinal motion. |
| ACC (Adaptive Cruise Control) | The system controls longitudinal motion using valid measurements from the required local sensors. |
| CACC (Cooperative Adaptive Cruise Control) | The system controls longitudinal motion using valid measurements from the required local sensors and valid cooperative data received from other platoon members. |
| LoMRM (Longitudinal Minimum Risk Manoeuvre) | The system controls longitudinal motion using a risk-reduction strategy appropriate to the situation and available capabilities until the driver resumes manual longitudinal control. |

![Longitudinal Control Mode State Machine](diagrams/LongitudinalControlModeSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Manual | initial | The on-board system starts with manual longitudinal control. |
| Manual | ACC | `LoStartACC` | The driver requests ACC activation and all required activation conditions are met. |
| Manual | CACC | `LoStartCACC` | The driver requests CACC activation and all required activation conditions are met. |
| ACC | Manual | `LoACCTakeover` | The driver resumes longitudinal control. |
| CACC | Manual | `LoCACCTakeover` | The driver resumes longitudinal control. |
| ACC | CACC | `LoRequestCACC` | The driver requests CACC activation and all required activation conditions are met. |
| ACC | CACC | `LoRestoreCACC` | Following a temporary fallback to ACC, the system automatically restores CACC once all required activation conditions are met for a sustained period, without requiring a driver request. |
| CACC | ACC | `LoCACCDegrade` | The conditions required for CACC operation are no longer met, while the conditions required for ACC operation remain satisfied. |
| ACC | LoMRM | `LoACCFallback` | The conditions required for ACC operation are no longer met. |
| CACC | LoMRM | `LoCACCFallback` | Neither CACC nor ACC can operate under the current conditions. |
| LoMRM | Manual | `LoMRMTakeover` | The driver resumes longitudinal control. |

## Lateral Control Mode State Machine

This machine selects who controls lateral motion. In Manual mode, the driver controls the truck’s lateral motion using the steering wheel. LFA requires valid local sensor measurements to determine the steering commands. LFA starts only after a driver request and a readiness check. When the conditions required for LFA operation are no longer met, the system immediately enters LaMRM. In this mode, the system requests the driver to resume manual lateral control and applies a risk-reduction strategy appropriate to the situation and available capabilities until the driver actually resumes control. That strategy is not necessarily a stop.

| State | Definition |
|---|---|
| Manual | The driver controls lateral motion. |
| LFA (Lane Following Assist) | The system controls lateral motion using valid measurements from the required local sensors. |
| LaMRM (Lateral Minimum Risk Manoeuvre) | The system controls lateral motion using a risk-reduction strategy appropriate to the situation and available capabilities until the driver resumes manual lateral control. |

![Lateral Control Mode State Machine](diagrams/LateralControlModeSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Manual | initial | The on-board system starts with manual lateral control. |
| Manual | LFA | `LaStartLFA` | The driver requests LFA activation and all required activation conditions are met. |
| LFA | Manual | `LaLFATakeover` | The driver resumes lateral control. |
| LFA | LaMRM | `LaLFAFallback` | The conditions required for LFA operation are no longer met. |
| LaMRM | Manual | `LaMRMTakeover` | The driver resumes lateral control. |

## Membership State Machine

This machine represents the truck’s participation in a platoon. Each truck maintains a local membership roster, manages communication with other participants and monitors their availability. Membership decisions are distributed among the participants according to their position in the platoon and the type of membership change. Changes in longitudinal or lateral control modes do not automatically affect platoon membership.

| State | Definition |
|---|---|
| Standalone | The truck operates independently of any platoon. |
| Candidate | The system establishes communication with other trucks and attempts to join an existing platoon or form a new one. |
| Member | 	The truck is a platoon member. The system exchanges messages, monitors member availability and maintains the local membership roster. |
| Leaving | The truck remains a platoon member while the system performs the driver-requested departure procedure. |

![Membership State Machine](diagrams/MembershipSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Standalone | initial | The on-board system starts in Standalone mode. |
| Standalone | Candidate | `MemJoinRequest` | The driver requests to join or form a platoon. |
| Candidate | Standalone | `MemJoinCancelled` | The driver cancels the joining or formation procedure. |
| Candidate | Standalone | `MemJoinFailed` | The joining or formation procedure fails, is rejected or exceeds the configured timeout. |
| Candidate | Member | `MemAdmitted` | 	The truck successfully joins an existing platoon or completes the formation of a new platoon. |
| Member | Leaving | `MemLeaveRequest` | The driver requests to leave the platoon and the system notifies the other members. |
| Member | Standalone | `MemContactLost` | 	The configured membership timeout expires following loss of contact with all other platoon members. |
| Leaving | Standalone | `MemLeavingContactLost` | 	The configured departure timeout expires following loss of contact with all other platoon members. |

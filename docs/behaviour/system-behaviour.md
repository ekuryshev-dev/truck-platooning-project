# On-board State Machines

These four local state machines run concurrently. Membership does not activate CACC or LFA; an aggregate connection does not establish that a specific control input is usable. Transition names below reproduce the current Rhapsody images.

## Contents

- [Longitudinal Control Mode State Machine](#longitudinal-control-mode-state-machine)
- [Lateral Control Mode State Machine](#lateral-control-mode-state-machine)
- [Communication State Machine](#communication-state-machine)
- [Membership State Machine](#membership-state-machine)

## Longitudinal Control Mode State Machine

This machine selects who controls longitudinal motion. ACC requires suitable local inputs; CACC also requires usable cooperative data and confirmed membership. A driver request starts ACC or CACC only when the requested mode is ready. `LoRestoreCACC` is reserved for stable recovery after temporary CACC-to-ACC fallback without actual takeover; ordinary ACC-to-CACC entry uses `LoRequestCACC`. A request for the driver to resume longitudinal control immediately enters LoMRM. LoMRM requests takeover and applies the risk-reduction strategy supported by the situation and available capabilities until actual takeover. The strategy is unspecified here and is not limited to gentle deceleration or stopping.

| State | Definition |
|---|---|
| Manual | The driver controls longitudinal motion. |
| ACC | The system controls longitudinal motion using suitable local measurements. |
| CACC | The system controls longitudinal motion using suitable local measurements and usable cooperative data. |
| LoMRM (Longitudinal Minimum Risk Manoeuvre) | The system requests longitudinal takeover and performs the applicable response until actual takeover. |

![Longitudinal Control Mode State Machine](diagrams/LongitudinalControlModeSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Manual | initial | Initialise this machine in Manual. |
| Manual | ACC | `LoStartACC` | Driver requests ACC and ACC is ready. |
| Manual | CACC | `LoStartCACC` | Driver requests CACC and membership and CACC readiness hold. |
| ACC | Manual | `LoACCTakeover` | Actual longitudinal takeover. |
| CACC | Manual | `LoCACCTakeover` | Actual longitudinal takeover. |
| ACC | CACC | `LoRequestCACC` | Driver requests CACC and membership and CACC readiness hold. |
| ACC | CACC | `LoRestoreCACC` | Stable cooperative readiness returns after temporary fallback, without actual takeover. |
| CACC | ACC | `LoCACCDegrade` | Cooperative control is unavailable, ACC remains usable, and takeover is not requested. |
| ACC | LoMRM | `LoACCFallback` | ACC cannot continue or longitudinal takeover is requested; enter LoMRM immediately. |
| CACC | LoMRM | `LoCACCFallback` | Neither CACC nor ACC can continue, or longitudinal takeover is requested; enter LoMRM immediately. |
| LoMRM | Manual | `LoMRMTakeover` | Actual longitudinal takeover, not a request or timer expiry. |

## Lateral Control Mode State Machine

This machine selects who controls steering, independently of longitudinal ACC/CACC. LFA starts only after a driver request and a readiness check. If normal LFA cannot continue or the system requests the driver to resume steering, it immediately enters LaMRM. LaMRM requests takeover and applies the risk-reduction strategy supported by the situation and available capabilities until actual steering takeover. That strategy is unspecified here and is not necessarily a stop.

| State | Definition |
|---|---|
| Manual | The driver controls steering. |
| LFA (Lane Following Assist) | The system provides lateral control using suitable inputs. |
| LaMRM (Lateral Minimum Risk Manoeuvre) | The system requests steering takeover and performs the applicable response until actual takeover. |

![Lateral Control Mode State Machine](diagrams/LateralControlModeSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Manual | initial | Initialise this machine in Manual. |
| Manual | LFA | `LaStartLFA` | Driver requests LFA and lateral control is ready. |
| LFA | Manual | `LaLFATakeover` | Actual steering takeover. |
| LFA | LaMRM | `LaLFAFallback` | LFA cannot continue or steering takeover is requested; enter LaMRM immediately. |
| LaMRM | Manual | `LaMRMTakeover` | Actual steering takeover, not a request or timer expiry. |

## Communication State Machine

This machine represents the aggregate local V2V service, not each peer link. Disconnected means no connection attempt is active; Connecting means attempts or recovery are enabled with no usable authorised peer contact; Connected means at least one such contact is usable. Losing one peer does not change Connected while another usable contact remains. Connected does not guarantee fresh predecessor data or CACC readiness.

| State | Definition |
|---|---|
| Disconnected | The local V2V service is not attempting peer connection. |
| Connecting | Peer establishment or recovery is enabled, without usable authorised peer contact. |
| Connected | At least one authorised platoon peer contact is usable; others may be unavailable. |

![Communication State Machine](diagrams/CommunicationSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Disconnected | initial | Initialise this machine in Disconnected. |
| Disconnected | Connecting | `ComConnect` | Connection requested and the service can attempt peer establishment. |
| Connecting | Connected | `ComPeerReady` | First usable authorised peer contact is established. |
| Connecting | Disconnected | `ComAttemptsEnd` | Connection attempts are exhausted. |
| Connecting | Disconnected | `ComCancel` | Attempt is cancelled. |
| Connecting | Disconnected | `ComSAEFail` | Authentication or provisioning failure prevents further attempts. |
| Connecting | Disconnected | `ComStartFault` | Local fault prevents further attempts. |
| Connected | Connecting | `ComPeerLost` | Last usable peer contact is lost and recovery remains possible. |
| Connected | Disconnected | `ComDisconnect` | Service is deliberately disconnected. |
| Connected | Disconnected | `ComShutdown` | Service shuts down. |
| Connected | Disconnected | `ComActiveFault` | Local fault prevents continued contact or recovery. |

## Membership State Machine

This machine tracks this truck's local participation independently of control and connection modes. Dispatch authorises a candidate; the current tail commits admission. Creation can initialise a one-truck group without cooperative following. Planned departure enters Leaving; unexpected exit can bypass it. A neighbour may decide to remove an absent member from its local record after an absence threshold and propagate the change.

| State | Definition |
|---|---|
| Standalone | No confirmed participation or current candidate assignment. |
| Candidate | Dispatch has assigned and preauthorised participation; admission is not committed. |
| Member | Local participation is confirmed, regardless of control mode. |
| Leaving | Participation remains confirmed during a driver-requested departure. |

![Membership State Machine](diagrams/MembershipSM.jpg)

| From | To | Rhapsody transition | Intended trigger / guard / effect |
|---|---|---|---|
| Initial | Standalone | initial | Initialise this machine in Standalone. |
| Standalone | Candidate | `MemAssigned` | Dispatch supplies assignment and provisioning. |
| Candidate | Standalone | `MemRevoked` | Dispatch cancels or revokes the assignment. |
| Standalone | Member | `MemCreateGroup` | Driver creates the Dispatch-assigned initial group. |
| Candidate | Member | `MemAdmitted` | Tail commits admission and candidate records confirmation. |
| Member | Leaving | `MemLeaveRequest` | Driver requests departure; affected neighbours are notified. |
| Member | Standalone | `MemUnexpectedExit` | Unexpected departure is confirmed locally. |
| Member | Standalone | `MemRemoved` | This truck learns that its membership was removed. |
| Member | Standalone | `MemSessionEnd` | Local participation session ends. |
| Leaving | Standalone | `MemLeaveConfirmed` | Planned departure is confirmed and local participation ends. |
| Leaving | Standalone | `MemLeavingRemoved` | This truck learns that its membership was removed. |
| Leaving | Standalone | `MemLeavingEnd` | Local participation session ends. |

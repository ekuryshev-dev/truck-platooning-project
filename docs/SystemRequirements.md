# On-board System Requirements 

The requirements in this document follow the EARS specification format.

### Platoon membership and organization

**TPS-PLT-001 — Truck coupling.** When an on-board system accepts a join request and its truck passes the configured platoon-readiness checks, the on-board system shall execute the truck-coupling procedure and shall report coupling as complete only after the configured formation criteria are satisfied.

**TPS-PLT-002 — Driver-requested departure.** When a driver requests that their truck leave a platoon, that truck's on-board system shall initiate the configured departure procedure, notify the platoon as required, and maintain local vehicle control until departure is complete or a defined safety response takes precedence.

**TPS-PLT-003 — Platoon roles and membership.** The on-board system installed in each participating truck shall support standalone operation and the leader-truck and follower-truck roles; while a platoon is active, the participating on-board systems shall maintain a consistent membership roster with exactly one designated leader truck, at least one follower truck, and an assigned role and position for each truck.

**TPS-PLT-004 — Cooperative following.** While operating in platoon, the on-board system shall use local and exchanged vehicle data to maintain a fuel-efficient following distance within the configured safety limits.

**TPS-PLT-005 — Join authorization and readiness.** When a join request is evaluated, the current leader truck's on-board system or the Dispatch Service shall authorize the request only after receiving valid readiness information from the joining truck's on-board system and confirming that the destination platoon can accept the joining truck.

**TPS-PLT-006 — Platoon merge.** When two active platoons are authorized to merge, the on-board system on each current leader truck or the Dispatch Service shall coordinate a platoon-merge procedure; no participating truck shall apply a changed platoon role or position until its on-board system receives a valid merge assignment, and the resulting platoon shall have exactly one leader truck and a defined order for all participating trucks.

### Communications

**TPS-COM-002 — Incoming-message validation.** When an on-board system receives a platoon message, it shall validate the message's schema, sender and platoon identity, sequence, and freshness before making its contents available to platoon coordination or motion-control functions.

**TPS-COM-003 — Remote motion intent.** When an on-board system receives another truck's motion intent, it shall use that intent only as an input to local decision-making and shall not pass it directly to the vehicle-control interface as an actuator command.

**TPS-COM-004 — Link recovery attempts.** While a truck is in a platooning role, when its on-board system detects loss of a required communication link or that a required message has exceeded its freshness limit, the on-board system shall attempt to re-establish the link according to the configured retry policy while continuing local vehicle monitoring and control.

**TPS-COM-005 — Local safety during link outage.** While a required communication link is unavailable, the on-board system shall continue monitoring local vehicle state and shall not block driver override or local safety functions while attempting communication recovery.

**TPS-COM-006 — Declaring link failure.** While a truck is in a platooning role, if the required communication link is not re-established before the configured retry limit or recovery timeout, its on-board system shall declare the link failed, notify the driver, and initiate the transition-to-manual procedure.

**TPS-COM-007 — Forward link degradation.** When the on-board system detects that no valid V2X message has been received from the immediate predecessor within the degradation threshold, the on-board system shall transition the forward link status to Degraded.

**TPS-COM-008 — Degraded gap expansion.** While the forward V2X link status is Degraded, the on-board system shall command a smooth longitudinal deceleration to progressively increase the inter-vehicle time gap from the cooperative limit to the standalone limit.

**TPS-COM-009 — Communication recovery hysteresis.** While the forward V2X link status is Degraded, when the on-board system receives N_RECOVERY consecutive valid V2X messages from the predecessor, the on-board system shall restore the link status to Healthy and smoothly reduce the gap back to the cooperative limit.

**TPS-COM-010 — Follower loss notification.** When the on-board system detects loss of V2X communication exclusively with the immediate follower, the on-board system shall maintain the current local motion control, issue a follower-loss warning to the driver, and notify the Dispatch Service.

### Follower gap and cut-in response

**TPS-GAP-001 — Safe following gap.** While a truck is operating as a follower truck, its on-board system shall calculate and maintain a target following gap within the configured safe-following limits using valid local measurements and applicable vehicle and operating-condition data.

**TPS-GAP-002 — Safety over efficiency.** While a truck is operating as a follower truck, its on-board system shall prioritize maintaining the configured safe-following limits over fuel-efficiency or other efficiency objectives; it shall pursue efficiency only when doing so remains within those limits.

**TPS-GAP-003 — Cut-in response and rejoining.** When local perception detects a cut-in ahead of a follower truck, that truck's on-board system shall initiate the transition-to-manual procedure; after that procedure completes, if the truck is not in a minimal-risk stop and the configured merge-readiness and authorization conditions are satisfied, the on-board system shall initiate the platoon-merge procedure, otherwise it shall not attempt to merge and shall remain in manual driving or minimal-risk stop.

### Driver handover and minimal-risk stop

**TPS-DRV-001 — Initiating transition-to-manual.** When a configured condition requires the driver to take control, the on-board system shall enter transition-to-manual mode and issue the driver a takeover request using the configured warning channels.

**TPS-DRV-002 — Driver status.** While a truck is in a platooning role, transition-to-manual mode, or a degraded operating state, its on-board system shall display the current role and operating state and notify the driver of configured warnings and takeover requests.

**TPS-DRV-003 — Autonomous control during reaction interval.** While in transition-to-manual mode and before the configured driver reaction interval expires, the on-board system shall maintain vehicle control using valid data from the truck's on-board sensors and shall monitor for driver takeover.

**TPS-DRV-004 — Confirmed manual takeover.** When the driver confirms takeover before the driver reaction interval expires, the on-board system shall transfer vehicle control to the driver and shall report the transition-to-manual procedure as complete.

**TPS-DRV-005 — No takeover before timeout.** If the driver reaction interval expires without confirmed driver takeover, the on-board system shall initiate a minimal-risk stop, notify all reachable platoon members, and gradually reduce its truck's speed until that truck reaches a complete stop.

**TPS-DRV-006 — Responding to a platoon stop notification.** When an on-board system receives a valid minimal-risk platoon-stop notification, it shall notify its driver and gradually reduce its truck's speed until that truck reaches a complete stop, unless a more urgent local safety response is required.

**TPS-DRV-007 — Forward link failure timeout.** If the forward V2X link status remains Degraded for more than the recovery timeout, then the on-board system shall set the link status to Lost, notify the Dispatch Service, and initiate the transition-to-manual procedure.

**TPS-DRV-008 — Sub-platoon leadership takeover.** When an intermediate follower truck completes the transition-to-manual procedure due to a forward link failure, its on-board system shall update its role to manual leader and notify the Dispatch Service of the new sub-platoon configuration.

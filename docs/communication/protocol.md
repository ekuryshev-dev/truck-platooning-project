# Inter-Truck Communication Protocol

### Message encoding and field definitions: [Application Message Layout](message-layout.md).

**The baseline in brief:**

- **Network:** IEEE 802.11s with SAE and mesh forwarding disabled; IPv4 with UDP/TCP.
- **Messages:** VehicleUpdate uses one-hop UDP broadcast without relaying; PlatoonManagement uses reliable TCP exchanges with application-level relaying through neighbours when needed.
- **Admission:** Dispatch supplies authorisation and connection information through individual protected channels; the current tail handles rear joining.
- **Control:** platoon membership is separate from control mode; joining does not automatically activate CACC.

<!-- protocol-toc:start -->
## Contents

- [1. Problem, Architecture and Scope](#1-problem-architecture-and-scope)
  - [1.1 Purpose and boundary](#11-purpose-and-boundary)
  - [1.2 Participants and decisions](#12-participants-and-decisions)
  - [1.3 Two delivery classes](#13-two-delivery-classes)
  - [1.4 Replicated membership and identity](#14-replicated-membership-and-identity)
  - [1.5 Radio access, addressing and ports](#15-radio-access-addressing-and-ports)
  - [1.6 Dispatch provisioning and network entry](#16-dispatch-provisioning-and-network-entry)
- [2. Message Families and Exchanges](#2-message-families-and-exchanges)
  - [2.1 Message headers and encoding](#21-message-headers-and-encoding)
  - [2.2 Message dictionary](#22-message-dictionary)
    - [VehicleUpdate family](#vehicleupdate-family)
    - [PlatoonManagement family](#platoonmanagement-family)
  - [2.3 VehicleUpdate data](#23-vehicleupdate-data)
  - [2.4 Rear joining without direct leader contact](#24-rear-joining-without-direct-leader-contact)
  - [2.5 Movement, manual takeover and cut-in](#25-movement-manual-takeover-and-cut-in)
  - [2.6 Planned and unexpected departure](#26-planned-and-unexpected-departure)
  - [2.7 Communication loss and recovery](#27-communication-loss-and-recovery)
  - [2.8 Emergency braking and group-stop notification](#28-emergency-braking-and-group-stop-notification)
- [3. Important Protocol Features and Failure Rules](#3-important-protocol-features-and-failure-rules)
  - [3.1 Reliable management forwarding](#31-reliable-management-forwarding)
  - [3.2 Replica reconciliation](#32-replica-reconciliation)
  - [3.3 Freshness, clocks and validation](#33-freshness-clocks-and-validation)
    - [3.3.1 Combined clock synchronisation](#331-combined-clock-synchronisation)
  - [3.4 Timing and retry parameters](#34-timing-and-retry-parameters)
  - [3.5 Security and fault response](#35-security-and-fault-response)
    - [3.5.1 Network-secret lifecycle and access revocation](#351-network-secret-lifecycle-and-access-revocation)
  - [3.6 Diagnostics and logging](#36-diagnostics-and-logging)
<!-- protocol-toc:end -->

## 1. Problem, Architecture and Scope

### 1.1 Purpose and boundary

Define the exchanges between truck on-board systems throughout platoon creation, rear joining, cooperative movement, manual takeover/resumption, cut-in/reassembly, communication recovery and departure. Each truck calculates its own control from local observations and validated received data; remote messages do not directly command its actuators.

Dispatch optimisation, lane-change control, merging independent platoons and planned division into independent platoons are outside scope. Dispatch provisioning and event reporting are included as responsibilities, but their detailed message formats will be specified later. The selected network stack is described in 1.5.

### 1.2 Participants and decisions

| Participant | Responsibility |
|---|---|
| Dispatch Service | Plans and authorises participation, defines the initial leader/successor policy, provisions connection information and manages network access (1.6, 3.5.1). |
| Current tail | Authenticates a rear candidate, validates the preauthorisation/current membership conditions, records admission and returns the result to the candidate. |
| Participants affected by an operation | Validate and confirm the local membership/adjacency change. The requesting truck coordinates its planned departure with its immediate neighbours. |
| Every member | Stores membership records, relays management, validates own inputs and received data, publishes VehicleUpdate and controls its own truck. |
| Physical leader | First participating truck in the confirmed order; manually driven according to project scope. It has no exclusive ownership of the membership database or universal approval power. |
| Driver/local interface | Initiates applicable actions, receives spoken/visual notifications and performs manual takeover. |

The dispatch assignment says who **may** participate. Runtime membership records say who **has joined or left**.

### 1.3 Two delivery classes

| Class | Reach and forwarding | Reliability and relevance |
|---|---|---|
| [**VehicleUpdate**](message-layout.md#3-vehicleupdate) | One-hop broadcast; never relayed, including inside management messages. | Fresh data without ACKs or retries of old samples. Required control sources are selected by the local controller (2.5). |
| [**PlatoonManagement**](message-layout.md#4-platoonmanagement-framing) | Addressed or group delivery through platoon neighbours. | Reliable operations with bounded retries and deadlines; forwarding and ordering rules are in 3.1. |

A truck publishes its own response as new state/intent, not as retransmission of another truck's telemetry.

### 1.4 Replicated membership and identity

Use stable `vehicle_id`, platoon-instance `platoon_id`, authenticated sender `session_id` and unique operation/change IDs. Position is derived from the accepted member set and authorised order, not used as identity. Creation initialises a one-truck group; cooperative following needs a follower. Recreating a dissolved group uses a new instance ID.

Every member stores:

- the advance assignment;
- confirmed join/leave records and neighbour relationships, including the evidence/approvals for each change;
- the record revisions it knows, a compact digest and unresolved/missing changes;
- local reception health, separate from the membership record.

Membership copies are maintained by the participants rather than owned exclusively by the leader. Record changes and reconciliation follow 3.1-3.2.

Membership (outside/joining/member/leaving), control (manual/ACC/CACC/awaiting takeover/MRM) and link health (healthy/degraded/lost per sender) are separate. Manual driving, a temporary traffic stop or recovery attempt does not itself remove membership. Shutdown/restart ends the local participation session and requires Create/Join before cooperative use of the new session.

### 1.5 Radio access, addressing and ports

Use **IEEE 802.11s with SAE (Simultaneous Authentication of Equals)** and **mesh forwarding disabled on every truck**. Compatible radio settings and successful peer establishment allow direct protected exchange without a central access point. Radio peers are directly connected devices, not necessarily adjacent trucks in platoon order: A may establish a direct peer link with G when in range. Peer establishment/re-establishment takes time; direct radio reachability alone does not establish a protected link.

Use **IPv4 + UDP/TCP** above this link layer:

- **VehicleUpdate:** send a UDP broadcast to the configured platoon subnet broadcast address and common port `P_vehicle_update`. Directly connected radio peers receive it and validate platoon/source and data. A truck outside direct range does not receive the update through intermediaries.
- **PlatoonManagement:** use IPv4 unicast TCP to port `P_platoon_management` on the intended adjacent participant. Resolve `next_hop_id` to its IPv4 address. For a remote `destination_id`, choose the front/back neighbour toward that destination from confirmed order. Unresolved order or an unavailable required link inhibits the route; mesh routing does not bypass it. Application forwarding follows 3.1.

Dispatch assigns non-conflicting addresses and a consistent IPv4 subnet configuration to the group, and distributes `vehicle_id -> IPv4 address` mappings. IP/MAC addresses are delivery attributes, not proof of vehicle identity. Address resolution on the radio link remains a lower-layer function. Endpoint addresses and port numbers are not added to the application payload; they are used by the network/transport layers. Subtypes share their family's port; urgent and normal telemetry share the UDP port. The two port numbers, radio frequency and channel width remain configurable and are not assigned numerical values here.

### 1.6 Dispatch provisioning and network entry

Before local joining, Dispatch sends the candidate the permitted group/order, current member addresses and tail identity, IPv4 configuration, compatible network settings and the SAE network secret. Existing members receive the authorised candidate's identity/address and applicable authorisation information. Dispatch updates these details when relevant membership/status/address information changes, including between provisioning and actual joining.

Each truck communicates with Dispatch through its individual protected channel and reports membership/status and network-address changes to keep that information current. Local control and immediate safety responses do not wait for Dispatch delivery or acknowledgement.

Recipients confirm receipt of provisioning updates over their protected Dispatch channels. This confirms information delivery, not platoon membership or CACC readiness; detailed Dispatch message formats remain deferred.

The candidate establishes protected radio peer links using SAE, configures its assigned IPv4 address and contacts the supplied tail endpoint. SAE verifies knowledge of the shared secret and establishes link protection; individual authorisation is checked separately. Local joining follows 2.4, and secret lifecycle rules follow 3.5.1.

## 2. Message Families and Exchanges

### 2.1 Message headers and encoding

The application format is fully binary. Both families identify the source vehicle/session, platoon instance, sequence and time domain. VehicleUpdate has a fixed layout, with the same complete payload for urgent and normal updates. PlatoonManagement has a length-prefixed body with a subtype, addressing/deadline, forwarding information and an operation reference.

The [Application Message Layout](message-layout.md) defines the byte/bit fields and framing. Delivery rules follow 1.5 and 3.1; urgent publication follows 2.8. Cryptographic proof formats and external protection overhead remain to be selected (3.5).

### 2.2 Message dictionary

#### VehicleUpdate family

| Message | Meaning and main data | Recipients and delivery |
|---|---|---|
| [**VehicleUpdate**](message-layout.md#3-vehicleupdate) | Current motion, intent, validity, forward relationship, braking/cut-in indications and membership digest (2.3). | Direct radio peers; periodic with an additional urgent update as defined in 2.8. |

#### PlatoonManagement family

| Subtype | Meaning and main data | Recipients and delivery |
|---|---|---|
| [**JoinRequest**](message-layout.md#joinrequest--code-1) | Candidate identity/authorisation, desired platoon and operation ID. | Candidate to the tail endpoint supplied by Dispatch. |
| [**JoinResponse**](message-layout.md#joinresponse--code-2) | Confirmed/rejected, reason, assigned predecessor and membership evidence. | Admission responder to candidate; exchange rules are in 2.4. |
| [**MembershipChange**](message-layout.md#membershipchange--code-3) | Confirmed join/leave and affected links/roles, previous/new record revisions, operation ID and the required participant approvals. | Originating transaction participants; propagated both ways through neighbours to all reachable members. |
| [**MembershipSnapshotRequest**](message-layout.md#membershipsnapshotrequest--code-4) | Requests missing records or a full bounded membership snapshot. | Any trusted member holding the records; route if needed. |
| [**MembershipSnapshot**](message-layout.md#membershipsnapshot--code-5) | Provides requested records, including original change provenance and known revisions. | Requester; route if needed. |
| [**OperationRequest**](message-layout.md#operationrequest--code-6) | Requests planned leave preparation and identifies the affected links and operation. | Departing truck to affected immediate neighbours. |
| [**OperationReport**](message-layout.md#operationreport--code-7) | Reports operation progress: preparing/ready/proceed/completed/aborted and current readiness. | Participants affected by the operation; reports can be routed if a logical recipient is not directly reachable. |
| [**PlatoonNotice**](message-layout.md#platoonnotice--code-8) | Group notification: initiated minimum-risk stop, observed unexpected departure or membership uncertainty; subject, reason and episode ID. | All reachable members; priority follows notice kind (2.8). |
| [**Ack**](message-layout.md#ack--code-9) | Identifies a message/operation and distinguishes hop receipt from final application result. | Previous hop or original requester, as defined in 3.1. |

### 2.3 VehicleUpdate data

Field offsets, scales and validity bits are defined in the [VehicleUpdate payload layout](message-layout.md#telemetry-payload--69-bytes).

| Data group | Baseline content |
|---|---|
| **Vehicle state** | Current longitudinal speed/acceleration and valid braking-active indication. |
| **Motion intent** | Desired longitudinal acceleration/deceleration with source, sample time and validity. Manual driving may make intent unavailable. |
| **Input validity** | Validity of the source’s local motion and forward-observation inputs, used to assess the reported data. |
| **Following relationship** | Preceding platoon member ID and whether the actual vehicle ahead matches it, is a cut-in, or is unidentified. |
| **Membership / event status** | Membership digest and active emergency-braking indication with episode ID. Operation identity, phase and operation-specific readiness are carried in PlatoonManagement. |

Invalid/unavailable is explicit, never a fabricated zero. Repeated publication retains the actual measurement/intent sample time. Missing reports do not prove a hazard cleared.

The sender's control mode, ACC/CACC readiness, required-link health and actuation availability remain local. Receivers use the reported motion/intent and validity with their own inputs/readiness. MRM is not a telemetry mode field; its group notice is described in 2.8.

### 2.4 Rear joining without direct leader contact

1. After network entry (1.6), the driver positions D behind tail C and initiates an authenticated JoinRequest. C checks identity/permission, protocol compatibility, permitted order/capacity and its confirmed tail attachment. Unresolved relevant records or overlapping operations prevent admission. A former tail returns `rejected/not_tail`; D obtains updated Dispatch contact information and retries at the current tail. This reason does not imply failed authorisation.
2. Failed checks produce a rejected JoinResponse with a reason and no membership change. Otherwise, C records admission with D's authenticated request and its own decision as evidence, then returns `confirmed`, the predecessor, membership evidence and available snapshot. No reservation or candidate-confirmation stage is used.
3. D records the result and ACKs receipt; C propagates MembershipChange. Admission does not wait for remote copies or leader approval. Missing delivery confirmation does not undo a committed admission: retry/query the same operation and reconcile under 3.1-3.2 before attempting another admission. A repeated request returns the committed result, not a new rejection or duplicate attachment. Expiry before commitment creates no membership; expiry afterwards does not erase it.
4. D exchanges VehicleUpdates. CACC activation separately requires fresh usable data, confirmation that the assigned predecessor is the actual vehicle ahead, local readiness and the applicable driver-initiated activation/notification. Until then D may remain manual or use available ACC. Membership evidence alone does not authorise closing a physical gap.

Admission needs unambiguous local tail/candidate records, not direct leader contact. An unreachable distant leader is not itself a barrier; unresolved required records are (3.2).

The sequence below illustrates successful rear admission and propagation of the membership change.

![Rear joining - successful admission](diagrams/SD_RearJoining.png)

[Editable diagram source - Rear Joining sheet](diagrams/SD_Communication_Protocol.drawio).

### 2.5 Movement, manual takeover and cut-in

Publication, validation and control are independent activities. The controller reads the latest usable direct snapshots without waiting for a new packet per cycle. The default required remote motion source is the immediate predecessor, not every distant member. Local sensing remains necessary.

Actual takeover changes control status to manual; membership and useful communication remain. Unavailable intent is marked invalid, and followers select only control inputs their algorithm can use. After actual manual control, the driver requests resumption and readiness is checked; no Join is needed while membership/session remain valid. A temporary ACC fallback without actual handover may recover automatically after stable exchange.

Cut-in changes the affected truck's reported forward relationship. It responds locally to the actual vehicle ahead and requests driver takeover; manual control starts only on actual takeover. Rear trucks may operate as a separate control group under the same platoon ID and membership.

Cut-out triggers reassessment and reassembly when conditions permit; clearance is not assumed. Reassembly coordination may be automatic, with control resumption following the takeover rules above. This is same-platoon reassembly, not a merge of independent platoons.

### 2.6 Planned and unexpected departure

The departing truck coordinates with the affected immediate neighbours rather than asking a distant leader to approve every step.

1. Send OperationRequest `leave` to the front/back neighbours that exist. Reserve affected records/links; overlapping operations are rejected/deferred as busy.
2. Obtain actual manual takeover where required. The immediate follower prepares its gap/prospective predecessor relationship. For physical-leader departure, the next truck prepares the leader role and confirms actual manual control under the project's role policy.
3. Collect OperationReport `ready` for this operation. Continue only while necessary readiness remains current; issue local `proceed` to the driver interface. Expiry aborts planned preparation and never proves a safe gap.
4. The driver departs; local/vehicle scenario evidence confirms it. Manual takeover alone is not departure. The affected neighbours confirm any replacement attachment.
5. The designated neighbouring issuer records MembershipChange with the required local approvals, updates adjacent records and propagates it forward/backward. The truck ends its local membership on confirmed departure/removal; it need not wait for an ACK from a distant leader. Pending delivery is retained by neighbours for replication/reconciliation.

Omit nonexistent neighbours; if there is no front neighbour, the rear neighbour issues the change. A tail leave has no rear-gap preparation; a middle leave changes the rear group's predecessor; a leader leave makes the first remaining member the physical leader after role readiness and confirmed departure. Preserve platoon identity. Failure/silence alone does not prove departure or authorise a new leader/group.

A driver can leave without the handshake. Adjacent trucks react immediately to their observations and report the unexpected departure. They reconcile the affected relationship; the missing truck's ACK cannot be required. Evidence is authenticated witness/scenario information, not a claim that radio silence proves physical departure. If observations disagree or membership cannot be resolved, mark uncertainty and inhibit affected cooperative/configuration operations. Local control and handover/MRM remain available.

### 2.7 Communication loss and recovery

Maintain direct reception health per monitored source and management-route health separately. A relayed membership snapshot does not restore stale direct motion data.

| Condition | Response |
|---|---|
| Required direct predecessor data stale | Stop using stale intent immediately; mark degradation. Use ACC only with sufficient local inputs/capability, otherwise request takeover/applicable MRM. Attempt recovery without delaying fallback. |
| Stable direct exchange returns | Check the authenticated session, usable data and relevant membership/attachment records, then restore communication readiness. Resumption follows current control responsibility. |
| Recovery window expires | Declare that reception lost, notify the driver and initiate the applicable handover response. Send status/notice to reachable neighbours; do not assume actual takeover. |
| Distant leader not directly audible | Not a fault by itself when its telemetry is not a required control input. Membership messages can arrive through intermediate trucks. |
| Management route broken | Preserve local copies, mark what cannot be confirmed and pause affected transactions. Do not infer exclusion, fabricate success or elect a global coordinator. |
| Path/contact restored | Exchange digests, obtain missing records from any reachable holder and reconcile. Full Join is needed after confirmed removal or shutdown/restart, not every short outage. |

No required local monitoring or safety response waits for membership propagation. Loss of only a nonessential sender must not unnecessarily disable valid predecessor-based control. A valid status reporting failed local inputs invokes data/capability handling even when the network is healthy.

### 2.8 Emergency braking and group-stop notification

Emergency braking is carried in **VehicleUpdate**. On a newly detected emergency-braking or MRM transition, queue one immediate complete update with message_type 0, then continue periodic updates with message_type 1. Both carry the same telemetry and must be processed for current motion/intent and braking indications. The local trigger does not require a sender-mode field. Combine simultaneous changes and rate-limit additional sends; a received episode ID alone does not trigger retransmission. Local braking never waits for a packet or ACK.

If the rear cannot directly hear the leader, it relies on direct predecessor data/local observations, including its predecessor's own reaction. This does not reproduce simultaneous receipt of the original leader event and can add response delay along the string.

For **minimum-risk stop**, also issue PlatoonManagement / PlatoonNotice `minimum_risk_stop` to the group through neighbours. This informs remote drivers and carries the current project requirement for the group's controlled-stop response. Its queue priority is derived from the minimum-risk-stop notice kind, with expiry in the original management header; its outer message_type remains 2. It is not the path for time-critical hard-braking coordination. Each receiver notifies its driver and initiates its applicable controlled-stop response unless a more urgent local response takes precedence. Expired notices cannot initiate a new stale operation; expired telemetry alone does not clear an active hazard. MRM selection/execution remains local behaviour.

The sequence below illustrates direct VehicleUpdate reception and each truck's own publication when the tail cannot hear the leader.

![VehicleUpdate - leader emergency braking](diagrams/SD_VehicleUpdate.png)

[Editable diagram source - VehicleUpdate sheet](diagrams/SD_Communication_Protocol.drawio).

## 3. Important Protocol Features and Failure Rules

### 3.1 Reliable management forwarding

Use authenticated bidirectional neighbour channels over the transport in 1.5, with application framing and bounded queues. TCP orders bytes on one connection; it does not provide whole-platoon ordering, application readiness or delivery through a failed intermediary. Relays preserve the original authenticated header, payload, identity and expiry, changing only their hop wrapper.

For group dissemination, the originating member sends to its front/back neighbours. A receiver validates and stores the original message/change, acknowledges the forwarding receipt and forwards to the other neighbour. The maximum hop count is bounded by the configured maximum group size. Remember origin/session/message IDs until expiry plus a replay margin; acknowledge valid duplicates where necessary, but do not execute or fan them out again. A relay retries its own pending downstream delivery. Reject loops, expired traffic and unauthorised forwarding paths.

Distinguish three results:

- **Hop receipt:** this neighbour accepted responsibility for this forwarding step, not whole-group delivery.
- **Final application result:** the addressed participant accepted/applied/rejected the operation.
- **Physical readiness/completion:** the local control/observation conditions were actually satisfied.

Keep pending changes until downstream acceptance/reconciliation; survive a transport reconnect by replaying the same identified operations. Where durable forwarding is implemented, ACK only after durable acceptance. If only memory is used, a relay restart can lose pending traffic and snapshot reconciliation must repair it; do not claim crash-proof delivery. Bound retry time and storage. No ACK-of-ACK chains.

Only participants responsible for an affected relationship may approve its change. A candidate requests one admission transaction at a time; its authenticated JoinRequest is its agreement to join. The tail serialises admissions against its confirmed rear attachment. Operations sharing records/links are serialised locally; independent operations may proceed in parallel.

Each transaction has one change issuer: the admitting tail for a rear join; the departing truck's last confirmed front neighbour for removal, or its rear neighbour if no front neighbour exists. Other affected neighbours approve the replacement relationship. If that issuer or required evidence is unavailable, preserve uncertainty rather than create competing removal records. Reporting an observation or forwarding a record does not make a participant its change issuer.

Transactions carry deadlines; retries/forwarding do not extend them. Ordering is **per affected record/relationship and causal dependency**, not one global TCP-like order. Each change identifies the affected records, previous/new revisions and issuer/session/sequence; no leader-issued global version counter or whole-group renumbering is required. If a change arrives before its referenced base revision, obtain the missing records and defer application. Independent changes may arrive in different orders and still produce the same member set. Conflicting changes from the same base revision remain unresolved: arrival order or counters from different issuers cannot decide which is valid. Suspend the affected coordination and obtain the missing evidence.

### 3.2 Replica reconciliation

Neighbour VehicleUpdates carry a compact membership digest. It detects possible differences, not which copy is newer. A difference triggers a bounded MembershipSnapshotRequest to that neighbour; snapshots include the original changes/approvals, not a newly invented membership claim from the snapshot sender. Reconcile after joins, reconnects and detected gaps. Large snapshots remain bounded by configured platoon size and message limits.

Only validated local transactions/witnessed-departure procedures create confirmed changes. Receiving a snapshot is not the authority to approve admission. Preserve departure records for the platoon instance so a delayed join report cannot resurrect a departed member. Resolve record dependencies before changing the affected local relationship or enabling CACC. Do not start an operation whose required membership/adjacency records are unresolved, or create a second tail/coordinator from an old snapshot. Do not reject otherwise valid direct control data merely because an unrelated distant membership change has not arrived.

Committed records are history retained until superseded or the platoon instance ends. Expiry of their original transport envelope does not erase that history. A fresh snapshot may carry old authenticated commit evidence, including the approvals and commit time; this repairs a replica, not re-executes an expired request or proves current motion readiness. Uncommitted/expired operations cannot be resurrected by a snapshot.

Connected replicas converge when valid changes are delivered; disconnected components may retain different histories and cannot prove events across the break. These rules assume correctly behaving authorised participants. The baseline offers no Byzantine consensus, majority voting, atomic whole-group commit or guaranteed availability for conflicting operations during partitions. Copying state to every truck solves loss of the leader's sole database, not that separate agreement problem.

### 3.3 Freshness, clocks and validation

Use actual source sample times and receiver-local monotonic timeout timers. The on-board systems use the combined synchronisation approach below and identify the common time domain. Unrelated clocks/arrival time alone do not prove measurement freshness.

Validate bounded schema/version, identity/session, platoon/destination, sequence/replay, origin and hop protection, age/expiry, membership evidence and source-data validity. A plausible timestamp is not authentication. Keep the last valid packet time separate from last usable data time. A valid message reporting failed sensing leaves communication working but the measurement unusable. Relayed management never resets the direct telemetry watchdog.

Unusable required data triggers the response in 2.7; membership disagreement triggers 3.2. Network processing must not block local control, driver override or urgent observation.

#### 3.3.1 Combined clock synchronisation

For deployment on separate trucks, combine **GNSS/GPS-based time with message-based synchronisation**:

- **Primary reference:** each truck's GNSS/GPS timing receiver disciplines its local clock to a common reference. All participants must use the same declared time scale and epoch; raw GPS time and UTC must not be mixed. A GPS antenna alone does not provide a bound on application timestamp error: receiver, clock and timestamping uncertainties must be included.
- **Message-based support:** use an established synchronisation service, such as NTP, for additional cross-checking and temporary support when a truck loses its own GNSS reference. A two-way exchange uses request-send, request-receive, response-send and response-receive timestamps to estimate clock offset and round-trip delay. Network asymmetry and timestamping errors limit accuracy; an exchange does not automatically improve a valid GNSS reference. Use authenticated, qualified time sources with a known uncertainty; the physical leader is not the mandatory time server. Reject inconsistent sources rather than silently choose one.
- **Loss of reference:** the local clock continues in holdover, with an uncertainty bound that grows according to its drift. A reachable qualified source can support synchronisation, but agreement between neighbours alone does not prove that their common time is correct. If no bounded-error reference is available, mark timing uncertainty as unknown rather than zero.
- **Freshness and fallback:** publish the sender's bound in the existing VehicleUpdate `clock_uncertainty_us` field. The receiver combines sender and local clock uncertainty when assessing the maximum possible sample age against `T_fresh`. If freshness cannot be established, the affected remote data are unusable for CACC and the existing local fallback rules apply; membership is not automatically revoked. The publication interval does not define the required clock accuracy.
- **Separation from application traffic:** synchronisation traffic belongs to the selected time service, not to an additional VehicleUpdate or PlatoonManagement subtype. Local timeout timers remain monotonic and must not jump with reference-clock corrections.

The service/profile, source qualification, maximum clock error, holdover drift bound and synchronisation interval remain to be selected and verified. Neither numerical accuracy nor uninterrupted GNSS availability is assumed.

### 3.4 Timing and retry parameters

Numerical timing and retry values remain to be justified through control requirements and system evaluation. The following parameters define the rules to configure.

| Parameter | Rule |
|---|---|
| VehicleUpdate interval `T_update` | Periodic publication, plus one fresh update on an urgent local state transition. No scheduled TDMA slots. |
| Required data freshness / reception threshold `T_fresh` | Assess source sample age and usable direct reception as appropriate; include clock uncertainty when evaluating freshness. |
| Recovery window `T_recovery` | Measured from degradation; fallback starts immediately. |
| Stable recovery count `N_recovery` | Require consecutive fresh valid updates with usable required data and a consistent relevant attachment. Missing/invalid required updates reset the run. |
| Neighbour response wait `T_response` and attempt limit `N_attempts` | Retry within the configured wait/attempt limits using the same operation ID; transport reconnect does not create a new operation. |
| Admission request deadline `T_join` | Bounds an uncommitted admission request. Missing remote replication does not block local admission; a committed result is retained/reconciled, not silently rolled back on expiry. |
| Departure preparation deadline `T_leave` | Bounds preparation; abort rather than infer readiness at expiry. |
| Routed operation/notice deadline `T_route` | Configure for hop count, retry budget and purpose. A per-hop wait is not a whole-platoon deadline. Reject expired messages and test the maximum supported path. |

Vehicle reaction times, safe gaps, controller periods and braking thresholds are separate behaviour parameters. Local capability may require earlier action than a protocol timer.

### 3.5 Security and fault response

The admitting tail verifies individual Dispatch-issued credentials without requesting online approval. SAE controls network access; application protection must separately authenticate message origins, including across relays. Protect payloads, addressing, record evidence, sequence/time and hop wrappers using established mechanisms. An unverifiable claim is not authorisation or approval.

The security adapter defines individual credential/proof formats and cryptographic protection; these mechanisms remain to be selected. Network-secret management follows 3.5.1. Reject invalid/unauthenticated/stale messages without refreshing watchdogs or executing operations. Bound processing and queues; logging limits follow 3.6.

| Failure | Response |
|---|---|
| Communication failure, lost response or record conflict | Apply 2.7 and 3.1-3.2; report pending/failed delivery rather than whole-group success when a route/deadline fails. |
| Driver does not take over | Remain awaiting takeover until the applicable local response/MRM starts; never assume manual control. |
| Restart or new session | Reauthenticate/rejoin as required by 1.4; reject old-session telemetry and recover pending management from neighbours/records. |
| Dispatch unavailable | Continue using valid supplied authorisations/address information where sufficient; no new permission is invented. A candidate needing refreshed tail information waits for it. Reporting outcomes is separate from local control. |

#### 3.5.1 Network-secret lifecycle and access revocation

Dispatch distributes replacement SAE secrets through the individual protected channels described in 1.6; only participants permitted to retain network access receive them.

On completed departure, the departing truck closes its mesh peer links, removes its stored network-secret file/material and clears associated active/cached keys. Deleting a file alone does not terminate an established security association. Temporary communication loss, a recovery attempt or manual control while membership remains valid does not trigger this cleanup. Other members reject new member-only traffic from a confirmed departed/revoked session once the change is known; valid historical evidence may still be retained and reconciled, and a new join requires fresh authorisation checks.

A normal departure does not require immediate group-password rotation. Cleanup cannot prove that a malicious device did not retain the secret, so application checks remain necessary. Suspected compromise or required network-access revocation triggers replacement for remaining authorised participants and retirement of old peer associations/cached keys; changing a stored password alone is insufficient.

For planned rotation, distribute the replacement in advance, obtain receipt confirmations and coordinate activation when a possible communication interruption is acceptable. Re-establishment may interrupt telemetry even with synchronised activation; seamless rotation is not assumed. Urgent revocation can require interruption and the existing local fallback. Rotation triggers, transition deadlines and detailed secure-update messages remain to be specified.

### 3.6 Diagnostics and logging

Each on-board system keeps a bounded local event log for diagnosing communication failures and explaining the resulting local response.

Record:

- required-link degradation/loss and stable recovery;
- message rejection due to invalid format, authentication/replay failure, expiry or unusable required data;
- management operation acceptance, rejection, completion, timeout or exhausted retries, and membership conflicts/reconciliation results;
- loss/restoration of usable clock synchronisation;
- local control/safety state changes relevant to communication handling, including fallback, requested/confirmed driver takeover and MRM initiation.

For each event, store the local timestamp and time domain (including known clock uncertainty), reason, relevant vehicle/session and message type/sequence, operation or episode ID where applicable, previous/new state and action taken. For reception failures, retain the last valid message reference and reception time separately from the last usable source sample time, so that missing traffic can be distinguished from fresh messages carrying unusable data. Record available metadata only; missing fields remain unknown, and an unauthenticated sender ID is labelled as claimed rather than trusted.

Do not continuously log every VehicleUpdate or store private keys, secret credentials or complete packet bodies by default. Aggregate/rate-limit repeated identical failures while preserving their first/last occurrence and count. Bound storage and retention; logging must not block control, urgent message handling or driver override. Dispatch reporting is a separate exchange to be specified later, not an automatic transmission of the local log.

---

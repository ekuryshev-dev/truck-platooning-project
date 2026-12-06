# Application Message Layout

### Message semantics, exchanges and failure handling: [Inter-Truck Communication Protocol](protocol.md).

<!-- protocol-toc:start -->
## Contents

- [1. Encoding conventions](#1-encoding-conventions)
- [2. Shared two-byte prefix](#2-shared-two-byte-prefix)
- [3. VehicleUpdate](#3-vehicleupdate)
  - [Telemetry header — 46 bytes](#telemetry-header--46-bytes)
  - [Telemetry payload — 69 bytes](#telemetry-payload--69-bytes)
  - [Membership digest](#membership-digest)
  - [Bit allocation in the packed status bytes](#bit-allocation-in-the-packed-status-bytes)
  - [Validity and status interpretation](#validity-and-status-interpretation)
- [4. PlatoonManagement framing](#4-platoonmanagement-framing)
  - [Prefix — length before the body](#prefix--length-before-the-body)
  - [Forwarding wrapper](#forwarding-wrapper)
  - [Original management header](#original-management-header)
  - [Operation reference](#operation-reference)
- [5. Reusable binary structures](#5-reusable-binary-structures)
  - [RecordRef](#recordref)
  - [ApprovalEvidence](#approvalevidence)
  - [Authorisation](#authorisation)
  - [Record](#record)
  - [Snapshot](#snapshot)
- [6. Management subtype data](#6-management-subtype-data)
  - [JoinRequest — code 1](#joinrequest--code-1)
  - [JoinResponse — code 2](#joinresponse--code-2)
  - [MembershipChange — code 3](#membershipchange--code-3)
  - [MembershipSnapshotRequest — code 4](#membershipsnapshotrequest--code-4)
  - [MembershipSnapshot — code 5](#membershipsnapshot--code-5)
  - [OperationRequest — code 6](#operationrequest--code-6)
  - [OperationReport — code 7](#operationreport--code-7)
  - [PlatoonNotice — code 8](#platoonnotice--code-8)
  - [Ack — code 9](#ack--code-9)
  - [Reason codes](#reason-codes)
<!-- protocol-toc:end -->

## 1. Encoding conventions

- Offsets and sizes are in bytes; offsets start at zero.
- Inside a byte, bit 0 is least significant and bit 7 most significant. A bit range a–b stores an unsigned value shifted left by a.
- Multibyte integers are big-endian; signed acceleration uses two’s complement.
- Sizes exclude IP/UDP/TCP and external security overhead.

Timing and retry parameters are defined in [protocol section 3.4](protocol.md#34-timing-and-retry-parameters).

Reject unknown codes, nonzero reserved bits, arithmetic overflow, truncation and unexplained trailing bytes. Lists have no hidden padding or terminator.

## 2. Shared two-byte prefix

Only the first two bytes are shared; the families do not share an identical full header. Vehicle, platoon and session IDs are unsigned 64-bit values. Vehicle IDs zero and all ones are reserved; all ones denotes a group destination where defined. Origin/session-scoped IDs are not credentials.

Transport follows protocol sections [1.5](protocol.md#15-radio-access-addressing-and-ports) and [1.6](protocol.md#16-dispatch-provisioning-and-network-entry): IEEE 802.11s with SAE and mesh forwarding disabled, IPv4/UDP broadcast to `P_vehicle_update`, and IPv4/TCP neighbour connections to `P_platoon_management`. Dispatch supplies IPv4 addresses and updates their vehicle-ID mappings. IP/MAC addresses, port numbers and the SAE network secret are not application payload fields; the Authorisation structure below carries individual application authorisation evidence, not the shared network password.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `version` | 1; reject unsupported format versions. |
| 1 | 1 | `message_type` | 0 VehicleUpdate urgent; 1 VehicleUpdate normal; 2 PlatoonManagement. |

| message_type | Meaning | Boundary / transport |
|---|---|---|
| 0 | VehicleUpdate urgent | 115 application bytes, one UDP datagram. |
| 1 | VehicleUpdate normal | Identical 115-byte layout, one UDP datagram. |
| 2 | PlatoonManagement | Read the next four bytes as body_length, then exactly that many body bytes; neighbour TCP. |

Two semantic families remain. Types 0/1 distinguish urgent/normal telemetry, not separate event payloads. Types 3–255 are invalid in format version 1.

Urgent identifies an immediate fresh update on a locally detected emergency-braking/MRM transition. It changes queue priority, not the payload fields or receiver control rules. Validate origin and the required sample age/validity; it is not an actuator command. Subsequent normal updates still provide current motion/intent and braking indications and must not be ignored merely because they are normal. The receiver need not know the sender’s control mode to use valid telemetry.

There is no generic urgent or receipt-requested header flag. Management priority follows subtype/notice kind. A minimum-risk-stop notice can be prioritised while its outer type remains 2; relaying is not an emergency-braking delivery guarantee. Receipt/retry policy is fixed by the exchange: no telemetry ACK and no ACK-of-ACK.

## 3. VehicleUpdate

See the protocol for [data semantics](protocol.md#23-vehicleupdate-data) and [urgent publication and emergency-braking behaviour](protocol.md#28-emergency-braking-and-group-stop-notification).

### Telemetry header — 46 bytes

Offsets start at the application record, including the two shared bytes.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `version` | 1. |
| 1 | 1 | `message_type` | 0 urgent or 1 normal; identical payload layout. |
| 2–9 | 8 | `platoon_id` | Platoon instance. |
| 10–17 | 8 | `source_id` | Publishing vehicle. |
| 18–25 | 8 | `session_id` | Publishing session. |
| 26–33 | 8 | `sequence` | New per-session sequence for each new publication. |
| 34–41 | 8 | `created_at_us` | Creation time in the declared clock domain. |
| 42–45 | 4 | `time_domain_id` | Common time-domain ID identifying the agreed reference time scale and epoch, not time since this on-board system started. |

### Telemetry payload — 69 bytes

Payload starts at application byte **46** and is exactly **69 bytes**. Recipient is implicitly every direct listener. 

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–1 | 2 | `validity_mask` | Validity meanings below; bits 11–15 zero. |
| 2 | 1 | `input_event_status` | Packed input validity, forward relationship and braking flags; bit map below. |
| 3–4 | 2 | `speed_cms` | Unsigned; 0.01 m/s per unit. |
| 5–6 | 2 | `acceleration_mms2` | Signed; 0.001 m/s² per unit. |
| 7–8 | 2 | `desired_acceleration_mms2` | Signed; 0.001 m/s² per unit. |
| 9–16 | 8 | `predecessor_id` | Assigned preceding member ID, meaningful only with its validity bit. |
| 17–24 | 8 | `state_sample_us` | Actual sample time for reported current motion/braking data. |
| 25–32 | 8 | `intent_sample_us` | Actual source time of motion intent. |
| 33–40 | 8 | `status_sample_us` | Actual source time of status/relationship information. |
| 41–44 | 4 | `clock_uncertainty_us` | Bound on sender clock error relative to the common reference; not a promised accuracy. |
| 45–60 | 16 | `membership_digest` | First 16 bytes of the SHA-256 summary defined below. |
| 61–68 | 8 | `episode_id` | Locally unique event episode ID within source/session. |

### Membership digest

Encode each current RecordRef as 33 bytes, include retained departure and unresolved competing current references, remove exact duplicates, sort lexicographically by unsigned bytes, concatenate and SHA-256 hash. Use the first 16 bytes. Superseded dependency history is retained when needed but not counted as current state. An empty set hashes empty input. This detects possible disagreement, not proof of correct/complete membership.

### Bit allocation in the packed status bytes

Payload byte 2, input_event_status:

| Bits | Width | Parameter | Values / interpretation |
|---|---:|---|---|
| 0 | 1 | Local motion inputs usable | Required local motion inputs usable. |
| 1 | 1 | Forward-observation inputs usable | Required local forward-observation inputs usable. |
| 2–4 | 3 | forward_relationship | 0 unknown; 1 assigned member matches actual vehicle ahead; 2 cut-in; 3 unidentified vehicle; 4 no assigned predecessor; 5–7 invalid. |
| 5 | 1 | Braking active | Actual braking-active indication; requires validity bit 2. |
| 6 | 1 | Emergency braking active | Actual emergency-braking indication; requires validity bit 2. |
| 7 | 1 | Reserved bit | Zero; this is final-byte bit padding, not a reserved byte field. |

`[ zero:1 ][ emergency:1 ][ braking:1 ][ forward relationship:3 ][ forward input:1 ][ motion input:1 ]`

Only an invalid/unused **subfield** is zeroed, not the entire shared byte. For example, invalid braking data zero bits 5–6 of input_event_status and clear validity bit 2, while preserving the input/relationship bits. 

### Validity and status interpretation

Validity-mask bits: 0 speed; 1 actual acceleration; 2 braking/emergency indications; 3 desired acceleration; 4 predecessor ID; 5 state sample time; 6 intent sample time; 7 status sample time; 8 clock-uncertainty bound; 9 membership digest; 10 episode ID. Bits 11–15 are zero.

If a field is invalid, transmit zero in its storage bytes with its validity bit clear. Zero is also a valid measurement when the bit is set. Use explicit unknown enum values and input-validity subfields for other status fields. Preserve neighbouring parameters when changing one packed subfield. An unavailable clock-uncertainty bound is **not** zero error. Missing required times, stale status or unknown error bound prevents claiming freshness for control that depends on them.

All current-motion fields share state_sample_us; if their source samples differ, use the oldest contributing source time conservatively. Intent has its own source time; republishing it does not refresh it. Status has its own source time. An active emergency state is not cleared merely because a later packet is absent or invalid. Episode IDs are scoped to source/session and remain stable during that episode.

Operation identity, phase and operation-specific readiness are carried in PlatoonManagement. The publishing truck keeps its control mode, ACC/CACC readiness, required-link health and actuation availability local; they are not transmitted in VehicleUpdate. Receivers use the required motion/intent data with their validity and source times together with their own local inputs. An unavailable intent is marked invalid rather than inferred from the sender’s mode. MRM is not a telemetry mode/event field; the separate minimum-risk-stop management notice remains defined in the protocol. No unused reserve bytes are allocated in this payload. Unusable control data do not by themselves revoke membership.

Clock synchronisation follows protocol section 3.3.1; freshness checks include both sender and receiver uncertainty.

Encoding example: speed 25 m/s is 2500 at 0.01 m/s per unit, bytes `09 C4`. Desired acceleration -0.5 m/s² is -500 at 0.001 m/s² per unit, bytes `FE 0C`. These are encoding examples, not driving limits or actuator commands.

## 4. PlatoonManagement framing

Reliable delivery, application-level acknowledgements and relaying follow [protocol section 3.1](protocol.md#31-reliable-management-forwarding).

### Prefix — length before the body

Offsets start at the application record.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `version` | 1. |
| 1 | 1 | `message_type` | 2. |
| 2–5 | 4 | `body_length` | B: byte length of the entire following management body; excludes this six-byte prefix. |

Body order: **28-byte hop wrapper → 57-byte origin header → 24-byte operation reference → subtype fields/binary lists**.

body_length = 28 + 57 + 24 + subtype_data_length. Full application length = 6 + body_length. The subtype is inside the body at body offset 28 / application byte 34. No separate family/subtype/flags are repeated in the shared prefix.

For TCP, accumulate six prefix bytes, validate version/type and bounded body_length, then read exactly that body. Reads may split a message or combine messages; retain unconsumed bytes. Do not add a second TCP length prefix. A broken connection requires same-message/operation retry and reconciliation, not assumed application success.

### Forwarding wrapper

Offsets start at this structure. Fixed part: **28 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–7 | 8 | `previous_hop_id` | Actual sender of this neighbour hop. |
| 8–15 | 8 | `previous_hop_session_id` | Session authenticated by the hop adapter. |
| 16–23 | 8 | `next_hop_id` | Immediate receiving platoon neighbour; resolve to the Dispatch-supplied IPv4 address. |
| 24–25 | 2 | `hop_count` | 1 on first hop; incremented on forwarding. |
| 26–27 | 2 | `hop_limit` | Positive configured bound; forwarding cannot increase it. |

The next structure follows these 28 bytes. Version already defines the wrapper: no separate wrapper version, reserved bytes or duplicate inner length. A relay changes its hop identity/target and increments hop_count, never hop_limit or original deadline. Reject loops and hop_count > hop_limit.

### Original management header

Offsets start at this structure. Fixed part: **57 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `subtype` | Code 1–9 below. |
| 1–8 | 8 | `platoon_id` | Requested/current platoon instance. |
| 9–16 | 8 | `source_id` | Original logical-message issuer. |
| 17–24 | 8 | `session_id` | Original issuer session. |
| 25–32 | 8 | `sequence` | Original logical-message sequence. |
| 33–40 | 8 | `destination_id` | Addressed vehicle or all ones for group dissemination. |
| 41–48 | 8 | `created_at_us` | Original creation time. |
| 49–52 | 4 | `lifetime_ms` | Positive validity duration from original creation. |
| 53–56 | 4 | `time_domain_id` | Clock domain of creation time. |

Preserve this origin header and all operation/subtype bytes when relaying. Logical message identity is source/session/sequence. A retry preserves that identity, original payload and expiry; an updated result may be a new message for the same operation. The security adapter protects original provenance as well as each mutable hop, binding version/type to the protected context. A neighbour connection alone cannot prove a remote origin.

Assess lifetime from original created_at_us, time domain and bounded clock error; forwarding/retry does not refresh it. The security adapter defines external protection overhead and framing; no CRC, nonce or authentication-tag bytes are included in these application sizes.

### Operation reference

Offsets start at this structure. Fixed part: **24 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–7 | 8 | `requester_id` | Operation initiator. |
| 8–15 | 8 | `requester_session_id` | Initiating session. |
| 16–23 | 8 | `operation_id` | Nonzero unique ID within requester/session; unchanged across retry/results. |

Every subtype, including Ack, carries this reference after the origin header. Responses/changes/ACKs retain the initiating operation context. Unsolicited notices/changes start an issuer-scoped operation. A candidate’s authenticated JoinRequest is agreement to join; no JoinConfirm/reservation is introduced.

| Subtype | Code | Purpose |
|---|---:|---|
| JoinRequest | 1 | Authorised candidate requests rear admission. |
| JoinResponse | 2 | Tail returns confirmed/rejected admission. |
| MembershipChange | 3 | Disseminates confirmed records. |
| MembershipSnapshotRequest | 4 | Requests missing/full known membership. |
| MembershipSnapshot | 5 | Returns records and current references. |
| OperationRequest | 6 | Planned leave preparation. |
| OperationReport | 7 | Local readiness/progress/completion. |
| PlatoonNotice | 8 | Group-relevant condition. |
| Ack | 9 | Hop receipt or final application result. |

The subtype occupies one byte in the origin header; it is not repeated in each subtype payload. Subtype-data offsets below start after the operation reference. Requests/responses do not require direct leader reachability.

## 5. Reusable binary structures

Counts are unsigned 16-bit; blob, record and body lengths are unsigned 32-bit. Field widths are shown in the corresponding tables.

Configure bounded body, group/history, proof and queue sizes; check limits before allocation. No application fragmentation or pagination is defined. Report an oversized snapshot instead of silently dropping history; TCP segmentation does not create multiple logical operations.

### RecordRef

Offsets start at this structure. Fixed part: **33 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `record_kind` | 1 member; 2 attachment. |
| 1–16 | 16 | `record_key` | Member: vehicle ID then eight zero bytes; attachment: front ID then rear ID. |
| 17–32 | 16 | `revision` | Opaque 128-bit revision, not a global leader counter. |

Exactly 33 bytes. References identify revisions, not a global newer/older order across issuers.

### ApprovalEvidence

Offsets start at this structure. Fixed part: **22 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–7 | 8 | `approver_id` | Participant whose approval/observation is evidenced. |
| 8–15 | 8 | `approver_session_id` | Its relevant session. |
| 16–17 | 2 | `proof_format` | 0 reserved and invalid; 1 selected security-adapter format. |
| 18–21 | 4 | `proof_length` | P: byte length of following raw binary proof. |

After the 22-byte prefix, read exactly proof_length raw binary bytes. Proof must bind the approver to the exact operation/record/observation, not merely assert a name. Reject format 0. Format 1 requires a selected external security adapter and is not an interoperable crypto format until that adapter is specified. Zero-length/unverifiable required proof does not count as approval. Authenticated original requests and credential evidence can be retained using the adapter’s binary representation, not JSON or a bare boolean.

### Authorisation

Offsets start at this structure. Fixed part: **6 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–1 | 2 | `credential_format` | 0 reserved and invalid; 1 selected credential-adapter format. |
| 2–5 | 4 | `credential_length` | C: byte length of following credential/evidence bytes; never a private key. |

Read credential_length raw binary bytes after this 6-byte prefix. The tail checks advance permission, identity and permitted order/capacity. No sensing/CACC-ready field is required for admission. Reject format 0; format 1 belongs to the selected credential adapter. No private key is transmitted.

### Record

Offsets start at this structure. Fixed part: **102 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–3 | 4 | `record_length` | Total bytes of this Record, including this length field. |
| 4 | 1 | `record_kind` | 1 member; 2 attachment. |
| 5 | 1 | `record_state` | 1 admitted/present attachment; 2 departed/removed attachment, interpreted with kind. |
| 6–21 | 16 | `record_key` | Key convention from RecordRef. |
| 22–37 | 16 | `revision` | New revision. |
| 38–45 | 8 | `issuer_id` | Authorised change issuer. |
| 46–53 | 8 | `issuer_session_id` | Originating session. |
| 54–61 | 8 | `issuer_sequence` | Original change identity. |
| 62–69 | 8 | `committed_at_us` | Actual commitment time, preserved in snapshots. |
| 70–73 | 4 | `time_domain_id` | Clock domain of commitment time. |
| 74–81 | 8 | `requester_id` | Initiator of this record’s operation. |
| 82–89 | 8 | `requester_session_id` | Initiating session. |
| 90–97 | 8 | `operation_id` | Original operation. |
| 98–99 | 2 | `dependency_count` | D: following base RecordRefs. |
| 100–101 | 2 | `approval_count` | A: following ApprovalEvidence entries. |

After 102 fixed bytes, read dependency_count RecordRefs, then approval_count ApprovalEvidence entries. record_length = 102 + 33 × dependency_count + sum(22 + proof_length for each approval). Consume exactly that many bytes. Dependencies include preceding/base revisions; genesis has none. Validate kind/state/key and authorisation together. Admission retains authenticated candidate-request evidence and the tail decision; removal retains locally required approvals/evidence. Missing/conflicting evidence is uncertainty, not success.

### Snapshot

Offsets start at this structure. Fixed part: **21 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `snapshot_kind` | 0 complete known current set; 1 requested subset/history. |
| 1–2 | 2 | `record_count` | R: following Records. |
| 3–4 | 2 | `current_ref_count` | K: current RecordRefs following the Records. |
| 5–20 | 16 | `source_digest` | Digest of source’s current known set, not just of an arbitrary subset. |

After 21 fixed bytes, read record_count Records, then current_ref_count RecordRefs. Snapshot size = 21 + sum(record_length) + 33 × current_ref_count. A full snapshot supplies current references used for source_digest and relevant history/evidence. A subset may supply dependencies without claiming they are the whole digest input. Every current reference resolves to a validated local or supplied record. A snapshot is not independent admission authority.

All application membership/operation structure is binary. Credential/proof bytes are adapter output, not arbitrary application text. Their actual cryptographic algorithm/credential syntax remains a deployment decision. No JSON fallback or generic JSON details block is used.

Expiry of a record's original transport message does not erase committed history. A fresh snapshot may carry old authenticated records without re-executing an expired request.

## 6. Management subtype data

### JoinRequest — code 1

Subtype data is one Authorisation structure: 6 + credential_length bytes. Desired platoon and candidate origin are in the origin header. Duplicate operation requests return the cached/current committed result. Authorisation does not activate CACC.

### JoinResponse — code 2

Offsets start at this structure. Fixed part: **11 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `decision` | Packed status/reason/snapshot-present, defined below. |
| 1–8 | 8 | `predecessor_id` | Confirmed assigned front member; zero on rejection. |
| 9–10 | 2 | `record_count` | R: following admission Records. |

Decision byte: bits 0–1 status (1 confirmed, 2 rejected); bits 2–5 reason (0–9); bit 6 snapshot present; bit 7 zero. Then read record_count admission Records and, if bit 6 is set, one Snapshot. Confirmed requires reason=0, nonzero predecessor and validated records for the new member/attachment. Rejected requires nonzero reason, predecessor=0, record_count=0 and no snapshot. Reason 9 (`not_tail`) triggers a request for updated Dispatch connection information; it does not mean failed authorisation. There is no reserved status. Delivery ACK is not permission to join; a lost ACK does not undo committed admission.

### MembershipChange — code 3

Offsets start at this structure. Fixed part: **2 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–1 | 2 | `record_count` | R: following Records. |

Read record_count Records after this fixed part. Validate original evidence/dependencies; apply once and propagate. Do not invent a competing change from an old replica.

### MembershipSnapshotRequest — code 4

Offsets start at this structure. Fixed part: **3 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `request_kind` | 0 full known state; 1 requested missing references. |
| 1–2 | 2 | `ref_count` | K: following RecordRefs; zero for full request. |

Read ref_count RecordRefs after this fixed part. Kind 0 requires ref_count=0; kind 1 requires at least one reference. Any authorised reachable holder can respond, not only the leader.

### MembershipSnapshot — code 5

Subtype data is exactly one Snapshot structure, including its 21-byte prefix and binary records/references. No operation reference/subtype byte is repeated inside it.

### OperationRequest — code 6

Offsets start at this structure. Fixed part: **5 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `operation_kind` | 1 planned leave; no other kind currently defined. |
| 1–2 | 2 | `affected_count` | V: following affected vehicle IDs. |
| 3–4 | 2 | `base_ref_count` | K: base RecordRefs following those IDs. |

Read affected_count distinct unsigned 64-bit vehicle IDs, then base_ref_count RecordRefs. Size = 5 + 8 × affected_count + 33 × base_ref_count. Only affected immediate neighbours approve local leave preparation; deadline is in the origin header.

### OperationReport — code 7

Offsets start at this structure. Fixed part: **5 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `progress` | Packed phase/reason/readiness, defined below. |
| 1–2 | 2 | `base_ref_count` | K: following base RecordRefs. |
| 3–4 | 2 | `evidence_count` | A: ApprovalEvidence entries following those references. |

Progress byte: bits 0–2 phase (1 preparing, 2 ready, 3 proceed, 4 completed, 5 aborted); bits 3–6 reason (0–8); bit 7 readiness currently valid. Then read base_ref_count RecordRefs and evidence_count ApprovalEvidence entries. Ready requires current readiness. Receipt does not establish physical readiness/completion. Proceed coordinates status; permission shown to the driver still needs current local checks. A takeover request is not actual takeover.

### PlatoonNotice — code 8

Offsets start at this structure. Fixed part: **21 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0 | 1 | `notice_status` | Packed notice kind/reason, defined below. |
| 1–8 | 8 | `subject_id` | Vehicle concerned; zero only for group-level notice. |
| 9–16 | 8 | `episode_id` | Origin/session-scoped episode. |
| 17–18 | 2 | `ref_count` | K: following relevant RecordRefs. |
| 19–20 | 2 | `evidence_count` | A: following ApprovalEvidence entries. |

Notice-status byte: bits 0–1 kind (1 minimum-risk stop, 2 observed unexpected departure, 3 membership uncertainty); bits 2–5 reason (0–8); bits 6–7 zero. Then read ref_count RecordRefs and evidence_count ApprovalEvidence entries. Queue priority follows kind: minimum-risk stop urgent, other kinds normal. Local more urgent responses always take precedence. Expiry is in the origin header; duplicate episodes do not execute the same response again. Radio silence alone is not physical-departure evidence.

### Ack — code 9

Offsets start at this structure. Fixed part: **25 bytes**.

| Offsets | Bytes | Field | Meaning |
|---|---:|---|---|
| 0–7 | 8 | `acknowledged_source_id` | Original sender of acknowledged message. |
| 8–15 | 8 | `acknowledged_session_id` | Its original session. |
| 16–23 | 8 | `acknowledged_sequence` | Its original sequence. |
| 24 | 1 | `ack_status` | Packed kind/result/reason, defined below. |

Ack-status byte: bit 0 kind (0 hop receipt, 1 final application result); bits 1–2 result (0 accepted/applied, 1 rejected, 2 pending); bits 3–6 reason (0–9). Reason 9 is valid only for a rejected final admission result, not a hop receipt. Bit 7 is zero. Pending is permitted only for final application result. Fixed subtype size is 25 bytes. Never ACK an Ack or VehicleUpdate. Hop receipt is not whole-group delivery or physical readiness. Direct application responses can prove receipt without an extra redundant receipt message; forwarded steps use the receipt/retry handling defined by the exchange.

### Reason codes

0 none/success; 1 authorisation failed; 2 wrong platoon; 3 order/capacity not permitted; 4 affected records busy; 5 unresolved membership; 6 incompatible format/version; 7 expired operation; 8 other locally identified failure; 9 not_tail (admission result only). Codes, not free-form text. Reject unknown or context-inapplicable values. A rejection cannot replace an already committed result merely because its response was lost.

---

# IVCOMM - Inter-Vehicle Communcation Protocol Specification
**Protocol Version:** IVCOMM-0x01
**Document Version:** v1.0

## 1. Introduction
This document specifies the application-layer communication protocol (IVCOMM) used by the trucks participating in the platooning system.

A Platoon consists of multiple trucks communicating through their on-board systems. The communication protocol enables vehicles to **exchange information** with other platoon members to support the local vehicle-control logic and platoon management.

## 2. Terms Dictionary

1. **Leader truck:** The first truck in the platoon, operated by a human driver. It has an operational driving role, but no permanent administrative authority over other trucks.
2. **Follower trucks:** Trucks that follow the leader and other platoon members using semi-autonomous control. Each follower has a driver, but normal platooning operation relies on the control system.
3. **Tail truck:** The last truck in the current platoon order.

## 3. Protocol Version

The protocol version is represented by two hexadecimal digits (one byte) and carried in the message header's protocol-version field. Two hexadecimal digits provide up to 256 values.

Example: IVCOMM-0x01

Assign a new protocol version whenever a change alters the protocol contract. This includes adding, removing, or changing a message subtype or its payload or semantics, as well as changes to header fields, validation rules, message-exchange behavior, or timing requirements.

## 4. Message Types

Each message is assigned a type that identifies its primary purpose. Its subtype identifies the specific message within that type. Subtype codes use two hexadecimal digits and are interpreted together with their message type. All truck-to-truck coordination is peer-to-peer: operational positions such as Leader and Tail do not grant permanent administrative authority.

### 4.1. Telemetry - `Code: 0x01`

Telemetry messages carry vehicle status, measurements, and motion intent for use by other platoon members. Each truck publishes telemetry periodically to its configured receivers. Telemetry is fire-and-forget: it does not require an acknowledgement or other response.

| Subtype | Description | Response expected? | Hex code |
|---|---|---:|---:|
| VehicleUpdate | Periodic vehicle status and motion intent used as input to cooperative following. | No | `0x01` |

### 4.2. Command - `Code: 0x02`

Command messages request an action, coordination step, or state change from one or more recipients.

| Subtype | Description | Response expected? | Hex code |
|---|---|---:|---:|
| JoinRequest | Requests admission to the platoon. It has no payload; the Tail evaluates admission using locally available information. | `JoinResponse` | `0x01` |
| MembershipSnapshotRequest | Requests a peer's full locally maintained membership state. | `MembershipSnapshot` | `0x02` |
| AddParticipant | Announces a participant ID for adding that truck to each receiver's local set. | `Acknowledgement` | `0x03` |
| RemoveParticipant | Announces a participant ID for removal, indicating the cause (planned departure, communication failure). | `Acknowledgement` | `0x04` |

### 4.3. Response - `Code: 0x03`

Response messages report the outcome or progress of a request, or return the information requested.

| Subtype | Description | Response expected? | Hex code |
|---|---|---:|---:|
| JoinResponse | The Tail's confirmation or rejection of admission after evaluating the candidate's request; confirmation triggers the AddParticipant update. | No | `0x01` |
| MembershipSnapshot | Returns the responding peer's locally maintained membership state for comparison and reconciliation. | No | `0x02` |
| Acknowledgement | References an acknowledgement-required message ID and reports whether the adjacent receiver received/applied it, had already applied it, or rejected it. It confirms one hop only, not end-to-end delivery. | No | `0x03` |

### 4.4. Event - `Code: 0x04`

Event messages notify recipients of a notable condition or committed change rather than replying to a request.

| Subtype | Description | Response expected? | Hex code |
|---|---|---:|---:|
| CutInNotice | Reports local detection of a non-platoon vehicle entering a platoon gap. | No | `0x01` |
| EmergencyBrake | Urgently reports that the sender is initiating emergency braking. | `Acknowledgement` | `0x02` |
| MinimumRiskManeuver | Reports that the sender is initiating a minimum risk manoeuvre. | `Acknowledgement` | `0x03` |
| ManualTakeover | Notifies adjacent truck peers that the driver has taken manual control; each receiver acknowledges receipt. | `Acknowledgement` | `0x04` |


## 5. Messages Layout Reference

See [Messages Layout](message-layout.md) for the common wire header, framing, and v1 payload layouts for each message subtype.

## 6. Message Distribution and Delivery Mechanisms

### 6.1. Hop-by-Hop Forwarding

1. Send each message only to an immediate successor.
2. To reach farther trucks, each receiver processes a message once and forwards it to its other neighbour(s), excluding the sender.
3. Use unique message/change IDs to suppress duplicates and loops.

### 6.2. Acknowledged Delivery

1. Use this mechanism when an exchange requires an `Acknowledgement` or a defined response.
2. Send to the adjacent peer and wait for a response correlated to the message/change ID. Allow up to three total transmissions, reusing the same ID.
3. The receiver applies an operation once. For a duplicate, it resends the acknowledgement/response without repeating the operation.
4. Acknowledgements are not acknowledged and confirm only the adjacent receiver.
5. If all three transmissions go unanswered, use Connection Check (Section 6.3).

```mermaid
sequenceDiagram
    participant S as Sender
    participant P as Adjacent peer
    loop Up to 3 transmissions with the same message ID
        S->>P: Message M
        alt First delivery
            P->>P: Process message once
        else Duplicate retry
            P->>P: Do not repeat operation
        end
        alt Response arrives before timeout
            P-->>S: Acknowledgement or defined response, correlated to M
            Note over S,P: Stop retrying. Acknowledgement confirms one hop.
        else No response and attempts remain
            Note over S: Retry M with the same ID
        end
    end
    opt No response after all 3 transmissions
        Note over S,P: Start Connection Check (Section 6.3)
    end
```

### 6.3. Connection Check

1. After three unanswered transmissions under Acknowledged Delivery, send `MembershipSnapshotRequest` to the same peer using a distinct request ID. Allow up to three total check requests and wait for `MembershipSnapshot`.
2. A received snapshot confirms the link is responsive.
3. If the original message was a `MembershipSnapshotRequest`, the check snapshot may satisfy it. Otherwise, retry the original message with its original ID and await its matching response.
4. If all three check requests go unanswered, declare the **link failed**.

```mermaid
sequenceDiagram
    participant S as Sender
    participant P as Adjacent peer
    Note over S,P: Possible Connection Lost
    loop Up to 3 check requests with the same distinct check ID
        S->>P: MembershipSnapshotRequest
        alt Snapshot received
            P-->>S: MembershipSnapshot
            Note over S,P: Link is responsive. Stop checking.
        else Timeout and attempts remain
            Note over S: Retry request with the same check ID
        end
    end
    alt Snapshot received
        Note over S,P: Declare link responsive
    else No snapshot after all 3 check requests
        Note over S,P: Declare adjacent link failed
    end
```

## 7. Message Exchange Sequences

This section defines direct truck-to-truck exchanges. Send each message to an adjacent peer; use Hop-by-Hop Forwarding (Section 6.1) to reach others. Use Acknowledged Delivery (Section 6.2) and, if needed, Connection Check (Section 6.3) when a response is required.

### 7.1. Periodic Telemetry and Platoon Following

**Goal:** Provide followers with fresh predecessor telemetry.

**Actors:** Each truck and its immediate neighbours.

1. Each truck periodically sends `VehicleUpdate` to its immediate successor and receives it from its predecessor. This is a fire-and-forget message.
2. Receivers validate sender, sequence, and freshness; valid telemetry is used as input for the local control system.

```mermaid
sequenceDiagram
    participant P as Predecessor
    participant F as Follower
    loop Each telemetry interval
        P->>F: VehicleUpdate
        F->>F: Validate sender sequence and freshness
    end
    Note over P,F: Fire and forget. No response.
```

### 7.2. Join a Platoon

**Goal:** Admit a candidate at the rear and propagate the membership change.

**Actors:** Candidate truck, Tail (the last truck in the current order), and the Tail's immediate predecessor.

1. The candidate sends `JoinRequest` to the Tail and waits for a response.
2. The Tail evaluates admission using locally available information and sends `JoinResponse` to accept or reject. Rejection ends the procedure. On acceptance, the Tail adds the candidate ID to its local participant set.
4. The candidate sends `MembershipSnapshotRequest`.
5. The Tail replies with `MembershipSnapshot` including the candidate ID, which initializes the candidate's local set.
5. The Tail sends `AddParticipant` for the candidate to its existing predecessor.
6. Each receiver applies the update once, resets its duplicate-tracking state for the added participant, replies with `Acknowledgement` to its sender, then forwards the `AddParticipant` using Hop-by-Hop Forwarding (Note: an acknowledgement confirms only the adjacent receiver, not the whole platoon.).

```mermaid
sequenceDiagram
    participant C as Candidate
    participant T as Tail
    participant P as Tail predecessor
    participant U as Next peer toward leader
    C->>T: JoinRequest
    alt Join rejected
        T-->>C: JoinResponse rejected
    else Join accepted
        T-->>C: JoinResponse accepted
        T->>T: Add candidate to local set
        C->>T: MembershipSnapshotRequest
        T-->>C: MembershipSnapshot includes candidate ID
        C->>C: Initialize local set
        opt Tail has a predecessor
            T->>P: AddParticipant
            P->>P: Apply addition once
            P-->>T: Acknowledgement
            loop Each further hop toward the leader
                P->>U: AddParticipant
                U->>U: Apply addition once
                U-->>P: Acknowledgement
            end
        end
    end
```

### 7.3. Planned Departure

**Goal:** Coordinate departure and propagate the membership change.

**Actors:** Departing truck and its immediate predecessor and successor, if present.

1. The departing truck sends `RemoveParticipant` with its own ID, to its immediate predecessor and successor, if present.
2. Each affected neighbour replies with `Acknowledgement` indicating readiness to proceed.
3. The departing truck disconnects from the platoon.
4. Each receiver removes the ID from its local set and forwards the update using Hop-by-Hop Forwarding.
5. Each neighbour replies with `Acknowledgement`.

```mermaid
sequenceDiagram
    participant D as Departing truck
    participant P as Predecessor
    participant S as Successor
    participant P2 as Predecessor side peer
    participant S2 as Successor side peer
    opt Predecessor exists
        D->>P: RemoveParticipant with departing ID
        P-->>D: Acknowledgement readiness
    end
    opt Successor exists
        D->>S: RemoveParticipant with departing ID
        S-->>D: Acknowledgement readiness
    end
    D->>D: Disconnect from platoon
    opt Predecessor exists
        P->>P: Remove ID from local set
        P->>P2: Forward RemoveParticipant
        P2-->>P: Acknowledgement
    end
    opt Successor exists
        S->>S: Remove ID from local set
        S->>S2: Forward RemoveParticipant
        S2-->>S: Acknowledgement
    end
```

### 7.4. Handle a Vehicle Cut-in

**Goal:** Notify both resulting platoons of a cut-in and keep message propagation within each platoon.

**Actors:** Detecting truck, its immediate predecessor, and peers in both resulting platoons.

1. The detecting truck sends `CutInNotice` one hop to its immediate predecessor (the truck in front).
2. The cut-in splits the platoon into two communication groups: the predecessor becomes the first group's new Tail, and the detecting truck becomes the second group's first truck.
3. Both boundary trucks propagate `CutInNotice` away from the split through their own group using Hop-by-Hop Forwarding.

```mermaid
sequenceDiagram
    participant D as Detecting truck
    participant F as Truck in front
    participant FP as Peer in first group
    participant RP as Peer in second group
    D->>F: CutInNotice
    Note over D,F: Platoon splits into two communication groups
    F->>FP: Forward CutInNotice into first group
    D->>RP: Forward CutInNotice into second group
    Note over FP,RP: Further forwarding stays within each group
```

### 7.5. Driver Takeover

**Goal:** Notify peers of driver takeover and confirm adjacent delivery.

**Actors:** Truck changing control mode and its adjacent peers.

1. On driver takeover, the truck sends `ManualTakeover` to its adjacent peers and waits for an `Acknowledgement` from each.
2. Each receiver acknowledges its adjacent sender, then forwards the event to its other neighbour using Hop-by-Hop Forwarding.

```mermaid
sequenceDiagram
    participant T as Truck taking over
    participant P as Predecessor
    participant S as Successor
    participant P2 as Next peer toward leader
    participant S2 as Next peer toward Tail
    opt Predecessor exists
        T->>P: ManualTakeover
        P-->>T: Acknowledgement
        P->>P2: Forward ManualTakeover
        P2-->>P: Acknowledgement
    end
    opt Successor exists
        T->>S: ManualTakeover
        S-->>T: Acknowledgement
        S->>S2: Forward ManualTakeover
        S2-->>S: Acknowledgement
    end
```

### 7.6. System-Requested Handover

**Goal:** Notify peers when a system-requested handover leads to a minimum-risk response.

**Actors:** Truck performing the handover and its adjacent peers.

1. Driver is requested to take control of the truck but there's no response from him.
2. A timeout triggers a minimum-risk manoeuvre or stop, the truck sends `MinimumRiskManeuver` to its adjacent peers.
3. Recipients relay the event using Hop-by-Hop Forwarding and decide locally.
4. Each truck responds to its neighbour using `Acknowledgement`.

```mermaid
sequenceDiagram
    participant T as Truck in handover
    participant P as Predecessor
    participant S as Successor
    participant P2 as Next peer toward leader
    participant S2 as Next peer toward Tail
    Note over T: Driver does not respond before timeout
    opt Minimum-risk event is sent
        T->>P: MinimumRiskManeuver
        P-->>T: Acknowledgement
        P->>P2: Forward MinimumRiskManeuver
        P2-->>P: Acknowledgement
        T->>S: MinimumRiskManeuver
        S-->>T: Acknowledgement
        S->>S2: Forward MinimumRiskManeuver
        S2-->>S: Acknowledgement
    end
```

### 7.7. Coordinated Emergency Braking

**Goal:** Notify peers of emergency braking.

**Actors:** Truck initiating emergency braking and its adjacent peers.

1. The initiating truck sends `EmergencyBrake` to its successor.
2. Recipients validate and relay the event using Hop-by-Hop Forwarding.
4. Each truck responds to its neighbour using `Acknowledgement`.

```mermaid
sequenceDiagram
    participant T as Braking truck
    participant P as Predecessor
    participant S as Successor
    participant P2 as Next peer toward leader
    participant S2 as Next peer toward Tail
    opt Predecessor exists
        T->>P: EmergencyBrake
        P->>P: Validate event
        P-->>T: Acknowledgement
        P->>P2: Forward EmergencyBrake
        P2-->>P: Acknowledgement
    end
    opt Successor exists
        T->>S: EmergencyBrake
        S->>S: Validate event
        S-->>T: Acknowledgement
        S->>S2: Forward EmergencyBrake
        S2-->>S: Acknowledgement
    end
```

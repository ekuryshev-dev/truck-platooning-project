# IVCOMM Messages Layout

**Protocol Version:** IVCOMM-0x01

**Document Version:** v1.0

This document defines the v1 framing, common header, and payload layout for every protocol message subtype. All multibyte numeric fields use big-endian byte order.

## Message Index

- **Telemetry**
  - [VehicleUpdate](#21-vehicleupdate)
- **Command**
  - [JoinRequest](#31-joinrequest)
  - [MembershipSnapshotRequest](#32-membershipsnapshotrequest)
  - [AddParticipant](#33-addparticipant)
  - [RemoveParticipant](#34-removeparticipant)
- **Response**
  - [JoinResponse](#41-joinresponse)
  - [MembershipSnapshot](#42-membershipsnapshot)
  - [Acknowledgement](#43-acknowledgement)
- **Event**
  - [CutInNotice](#51-cutinnotice)
  - [EmergencyBrake](#52-emergencybrake)
  - [MinimumRiskManeuver](#53-minimumriskmaneuver)
  - [ManualTakeover](#54-manualtakeover)

## 1. Common Message Header

Every message is carried on the connection-oriented IVCOMM stream. A two-byte big-endian length prefix precedes each message and gives the number of bytes that follow it, including the IVCOMM header and payload but excluding the prefix. The maximum message length after the prefix is 65,535 bytes.

| Field | Size / encoding | Definition |
|---|---|---|
| Frame Length Prefix | 2 bytes; unsigned big-endian | Number of bytes following the prefix, comprising the IVCOMM header and payload. The prefix itself is excluded. Maximum value: 65,535 bytes. |
| Protocol Version | 1 byte | Current protocol version: `0x01`. |
| Message Type | 1 byte | `Telemetry` = `0x01`, `Command` = `0x02`, `Response` = `0x03`, `Event` = `0x04`. |
| Message Subtype | 1 byte | Two-hex-digit subtype code, interpreted together with Message Type. |
| Sender Vehicle ID | 4 bytes; unsigned 32-bit | Provisioned by the vehicle registry; identifies the truck transmitting this hop. `0x00000000` is reserved as unassigned/invalid. A forwarder sets this to its own ID. |
| Origin Vehicle ID | 4 bytes; unsigned 32-bit | Identifies the truck that first created the message. It equals Sender Vehicle ID on the original transmission and is preserved by forwarders. `0x00000000` is invalid. |
| CreatedAt | 8 bytes; unsigned 64-bit | Original message creation time as Unix epoch milliseconds in UTC. The origin sets it; retries and forwarders preserve it. All trucks use synchronized UTC clocks for freshness checks. |
| Message ID / Telemetry Sequence | 4 bytes; unsigned 32-bit | ID/sequence assigned by the current Sender Vehicle ID for this hop. A forwarder assigns a new value from its own counter; retries on that hop retain it. For `VehicleUpdate`, this is the per-hop telemetry sequence. |
| Correlation ID | 4 bytes; unsigned 32-bit; responses only | Message ID of the message received from the adjacent sender and being answered on this hop. |

Each truck maintains separate 32-bit counters: one for `VehicleUpdate` and one shared by `Command`, `Response`, and `Event` messages. Each counter starts at zero on a new connection. A truck must establish a new connection whenever it resets either counter, including after a reboot or platoon exit/entry. A retry reuses the same Sender Vehicle ID, Message ID, Origin Vehicle ID, and CreatedAt. A forwarder sets Sender Vehicle ID to its own ID, assigns a new Message ID from its counter, and preserves Origin Vehicle ID and CreatedAt; forwarding does not refresh message age. When a truck reconnects, it completes the JoinRequest/JoinResponse procedure; the resulting `AddParticipant` informs peers to reset that truck's duplicate-tracking state before accepting its restarted counters. Duplicate state is also reset for a direct peer when its connection is newly established.

Message ID identifies a transmission on its current hop; the pair `(Sender Vehicle ID, Message Type, Message ID)` is used for retries and hop-level duplicate detection. Origin Vehicle ID preserves source attribution across forwarding. For `Response` messages, Correlation ID refers to the Message ID received from the adjacent sender on the current hop. It is omitted from all other message types.

The common IVCOMM header is 23 bytes for Telemetry, Command, and Event messages, and 27 bytes for Response messages (which include Correlation ID). Expected frame lengths below include the 2-byte length prefix. The prefix value is the total frame length minus those 2 bytes.

Per-message header tables refer to the common fields; each includes Sender Vehicle ID, Origin Vehicle ID, CreatedAt, and the type-scoped Message ID / Telemetry Sequence.

## 2. Telemetry Messages

### 2.1. VehicleUpdate

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Telemetry (`0x01`) |
| Message Subtype | `VehicleUpdate` (`0x01`) |
| Sender Vehicle ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 33 bytes total (2-byte prefix value: 31).

**Expected response:** No

**Payload:**

All telemetry values in one `VehicleUpdate` are treated as a snapshot created at the header's `CreatedAt` time. Invalid measurement storage is zero; the corresponding validity bit is clear.

| Payload offset | Size | Field | Encoding |
|---:|---:|---|---|
| 0 | 1 byte | ValidityMask | Bit 0: Speed valid. Bit 1: ActualAcceleration valid. Bit 2: DesiredAcceleration valid. Bits 3–7 are zero. |
| 1 | 2 bytes | Speed | Unsigned 16-bit; 0.01 m/s per unit. |
| 3 | 2 bytes | ActualAcceleration | Signed 16-bit two's complement; 0.001 m/s² per unit. |
| 5 | 2 bytes | DesiredAcceleration | Signed 16-bit two's complement; 0.001 m/s² per unit. |
| 7 | 1 byte | BrakingStatus | Bit 0: braking active. Bit 1: emergency braking active. Bits 2–7 are zero. |

Reject nonzero reserved bits. The telemetry sequence increments for each new `VehicleUpdate` sent by the current Sender Vehicle ID. A forwarder assigns a new sequence; retries on that hop reuse it. Origin Vehicle ID and CreatedAt remain unchanged during forwarding.

## 3. Command Messages

### 3.1. JoinRequest

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Command (`0x02`) |
| Message Subtype | `JoinRequest` (`0x01`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** `JoinResponse`

**Payload:** Empty. The Tail evaluates admission using locally available information.

### 3.2. MembershipSnapshotRequest

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Command (`0x02`) |
| Message Subtype | `MembershipSnapshotRequest` (`0x02`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** `MembershipSnapshot`

**Payload:** Empty. The request asks for the peer's full locally maintained membership state.

### 3.3. AddParticipant

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Command (`0x02`) |
| Message Subtype | `AddParticipant` (`0x03`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 29 bytes total (2-byte prefix value: 27).

**Expected response:** `Acknowledgement`

**Payload:**

| Payload field | Type / size | Description |
|---|---|---|
| Participant Vehicle ID | 4 bytes; unsigned 32-bit | ID of the truck to add to the receiver's local participant set. |

### 3.4. RemoveParticipant

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Command (`0x02`) |
| Message Subtype | `RemoveParticipant` (`0x04`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 30 bytes total (2-byte prefix value: 28).

**Expected response:** `Acknowledgement`

**Payload:**

| Payload field | Type / size | Description |
|---|---|---|
| Participant Vehicle ID | 4 bytes; unsigned 32-bit | ID of the truck to remove from the receiver's local participant set. |
| Removal cause | 1 byte; enum | `0x01` planned departure; `0x02` communication failure. Other values are invalid in v1. |

## 4. Response Messages

### 4.1. JoinResponse

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Response (`0x03`) |
| Message Subtype | `JoinResponse` (`0x01`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | Message ID of the `JoinRequest` received on this hop |

**Expected frame length:** 30 bytes minimum, plus 1 byte when rejected (2-byte prefix value: 28 or 29).

**Expected response:** No

**Payload:**

| Payload field | Type / size | Description |
|---|---|---|
| Admission decision | 1 byte; enum | `0x01` accepted; `0x02` rejected. |
| Rejection reason | 1 byte; only when rejected | `0x01` capacity/order not permitted; `0x02` other operational reason; `0x03` other. Omitted when accepted. |

### 4.2. MembershipSnapshot

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Response (`0x03`) |
| Message Subtype | `MembershipSnapshot` (`0x02`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | Message ID of the `MembershipSnapshotRequest` received on this hop |

**Expected frame length:** 29 bytes + (4 bytes × N), where N is the number of participant Vehicle IDs (2-byte prefix value: 27 + 4N).

**Expected response:** No

**Payload:**

| Payload field | Type / size | Description |
|---|---|---|
| Participant Vehicle IDs | Repeated 4-byte unsigned 32-bit values | Ordered from Leader to Tail. The number of IDs is the payload length divided by 4; no count field is included. Reject payloads whose length is not divisible by 4. |

### 4.3. Acknowledgement

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Response (`0x03`) |
| Message Subtype | `Acknowledgement` (`0x03`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | Message ID assigned by the adjacent sender to the message being acknowledged on this hop |

**Expected frame length:** 30 bytes minimum, plus 1 byte when rejected (2-byte prefix value: 28 or 29).

**Expected response:** No

**Payload:**

| Payload field | Type / size | Description |
|---|---|---|
| Outcome | 1 byte; enum | `0x01` applied/accepted; `0x02` already applied (duplicate); `0x03` rejected. |
| Rejection reason | 1 byte; only when rejected | `0x01` invalid or unsupported message; `0x02` rejected in current state; `0x03` other. Omitted unless Outcome is `0x03`. |

## 5. Event Messages

### 5.1. CutInNotice

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Event (`0x04`) |
| Message Subtype | `CutInNotice` (`0x01`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** No

**Payload:** Empty. The event subtype and common header identify the cut-in notice.

### 5.2. EmergencyBrake

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Event (`0x04`) |
| Message Subtype | `EmergencyBrake` (`0x02`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** `Acknowledgement`

**Payload:** Empty. The event subtype and common header identify the emergency-braking event.

### 5.3. MinimumRiskManeuver

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Event (`0x04`) |
| Message Subtype | `MinimumRiskManeuver` (`0x03`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** `Acknowledgement`

**Payload:** Empty. The event subtype and common header identify the minimum-risk maneuver event.

### 5.4. ManualTakeover

**Header**

| Field | Value |
|---|---|
| Protocol Version | `0x01` |
| Message Type | Event (`0x04`) |
| Message Subtype | `ManualTakeover` (`0x04`) |
| Sender ID / Message ID | Common fields from Section 1 |
| Correlation ID | None |

**Expected frame length:** 25 bytes total (2-byte prefix value: 23).

**Expected response:** `Acknowledgement`

**Payload:** Empty. The event subtype and common header identify the manual-takeover event.

# Communication Protocol Design Survey

The following survey has the goal to identify the required characteristics to design a custom communication protocol for the Truck-Platooing system. It focuses on the architectural decisions, operational requirements, and failure behaviors you need to formally specify.

###  Platoon Topology & Addressing
(Note: In truck platooning, the maximum radio coverage for direct Vehicle-to-Vehicle (V2V) message broadcasting typically reaches 300 meters to 1,000 meters (1 km) under ideal line-of-sight conditions, depending on the wireless standard used.)
1. How will messages flow between trucks in the platoon?
- A. Leader-to-All Broadcast: The lead truck broadcasts control data to all followers simultaneously, and followers report status back.
- **Chosen: (B)**. Predecessor-Follower (Daisy-Chain): Each truck communicates only with the truck immediately in front of and behind it. Note:  the protocol must specify a way to retransmit leader's messages to the rest of the platoon.
- C. Hybrid (Leader + Predecessor): Every truck receives the leader's global commands and its immediate predecessor's real-time telemetry.
- D. Considering the note about the maximum radio coverage, the broadcasting from leader to all trucks is not directly possible, then the protocol must specify a way to retransmit leader's messages.

2. How are trucks identified and addressed within the platoon?
- A. Dynamic Position-Based IDs: IDs reflect current order (Truck_0 = Leader, Truck_1, Truck_2, etc.) and update when trucks join or leave.
- B. Static Hardware/Vehicle IDs + Role Flags: Each truck keeps a permanent UUID/MAC-like ID and attaches a role tag (LEADER, FOLLOWER, TAIL).
- **Chosen: (C)**. Static Hardware/Vehicle IDs + Dynamic Position-Based ID: Each truck keeps a permanent UUID/MAC-like ID and attaches an ID that reflects current order (MAC_a_Truck_0 = Leader, MAC_b_Truck_1, Mac_c_Truck_2, etc.).

### Timing, Synchronization & Transmission Mode

3. What drives message transmission?
- A. Strictly Time-Triggered (TDMA / Periodic): Trucks transmit at fixed intervals (e.g., every 10 ms or 20 ms) in assigned time slots to avoid collisions.
- B. Event-Triggered: Messages are sent only when a state changes (e.g., sudden braking, join request, speed delta exceeds threshold).
- **Chosen: (C)**. Hybrid (Periodic Heartbeat + Asynchronous Events): Fixed periodic kinematic updates paired with immediate high-priority interrupts for emergencies.

4. How will clocks be synchronized across trucks?
- A. External Global Clock: GPS / GNSS PPS (Pulse Per Second) discipline on all trucks.
- **Chosen: (B)**. Protocol-Level Sync: Your protocol includes its own clock synchronization handshake/timestamps (like PTP/NTP principles).
- C. Unsynchronized / Relative Timestamps: Receivers rely solely on local arrival times and sequence numbers.

### Payload & Encoding Design

5. What types of data must your protocol carry? (Select all that apply)
(Note: For this question, consider the data defined in the [ProjectReport.md](./../ProjectReport.md))
- **Chosen: (A)**. Kinematic Control: Target/actual speed, acceleration, steering angle, brake pressure, GPS coordinates.
- **Chosen: (B)**. Platoon Management: Join requests, split/leave commands, gap-distance adjustments, role handovers.
- **Chosen: (C)**. Environmental / Hazard Alerts: Obstacle detection, road friction warnings, emergency braking triggers.
- D. Diagnostics & Health: Sensor health, communication link quality, battery/engine fault flags.

6. How will you structure and encode the wire format?
- **Chosen: (A)**. Fixed-Length Binary Frames: Rigid bit-packed headers and payloads for deterministic parsing and zero overhead.
- B. Type-Length-Value (TLV) / Variable Binary: Flexible frames where optional fields or different message types can vary in length.
- C. Self-Describing / Text-Based: JSON or ASCII strings (easier to debug in simulation, higher bandwidth overhead).

### Reliability, Fault Tolerance & Safety

7. How will your protocol handle lost or delayed packets?
(Note: For this, use a combination of options A and B)
- **Chosen: (A)**. Fire-and-Forget with Sequence Numbers: Never retransmit stale kinematic data; drop old packets and rely on the next periodic update.
- **Chosen: (B)**. Selective Acknowledgments (ACK/NACK) & Retries: Require ACKs only for critical state transitions (e.g., Join, Split, Emergency Stop), not routine telemetry.
- C. Full Reliability: Acknowledge and retransmit every message until confirmed.

8. What is the protocol's fail-safe trigger and fallback behavior?
- **Chosen: (A)**. Heartbeat Watchdog Timeout: If no valid packet arrives within X ms (e.g., 50–100 ms), automatically declare a Link failure and execute corrective action (e.g. degrade to standalone Adaptive Cruise Control (ACC) and widen the gap).
- B. Controlled Emergency Maneuver: Trigger a coordinated emergency brake or pull-over state across remaining connected trucks.
- C. Multi-Hop Relay Fallback: If direct line-of-sight fails, an intermediate truck relays messages between disconnected peers.

### Security & Integrity

9. What level of message protection will your specification define?
- A. Error Detection Only: Checksum or CRC (e.g., CRC-16/CRC-32) to catch wireless bit corruption.
- B. Integrity & Authenticity: Digital signatures or Message Authentication Codes (HMAC) to prevent spoofed braking/acceleration commands.
- **Chosen: (C)**. Full Security Suite: Encryption + Authentication + Replay Protection (timestamps/nonces) + Key Exchange during platoon formation.
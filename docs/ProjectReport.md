---
date: 2026-10-25
Professor: Prof. Dr. Stefan Henkler
Students: Evgenii Kuryshev, Nestor David Carrizo, Rodrigo Castillo Alcántara, Sami Md Sad Abdullah
Subjects: Embedded Software Engineering, Distributed and Parallel Systems
Semester: Wintersemester 2026
---
## Data required for the interaction and communication between trucks

The following information might be used by the V2V system:

### Vehicle Motion and Control
| Data                                | Description                                                                                                                                              | Unit                                       |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Current Speed                       | Measured speed of the truck, obtained from its onboard sensors.                                                                                          | m/s                                        |
| Reference Speed                     | Target speed that the truck's control system intends to maintain.                                                                                        | m/s                                        |
| Current Longitudinal Acceleration   | Measured acceleration or deceleration along the truck's longitudinal axis. Positive values indicate acceleration; negative values indicate deceleration. | m/s²                                       |
| Predicted Longitudinal Acceleration | Expected longitudinal acceleration or deceleration over a defined prediction horizon, based on the truck's planned motion.                               | m/s²                                       |
| Brake Demand / Braking Level        | Requested braking intensity, expressed as a percentage of the defined maximum braking demand.                                                            | %                                          |
| Timestamp                           | Time at which the associated measurement or state was recorded. It should use a synchronized time reference.                                             | Unix time (ms) or synchronized time format |

### Relative Position and Spatial Awareness
| Data                          | Description                                                                                                                                          | Unit                   |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| Heading                       | Direction in which the truck is oriented or moving, measured clockwise from geographic north.                                                        | Degrees (°)            |
| Distance to Truck Ahead       | Distance between the truck and the vehicle directly ahead. The measurement reference points, such as front bumper to rear bumper, should be defined. | m                      |
| Distance to Left Lane Marker  | Lateral distance from the truck to the left lane boundary, using a defined vehicle reference point.                                                  | m                      |
| Distance to Right Lane Marker | Lateral distance from the truck to the right lane boundary, using a defined vehicle reference point.                                                 | m                      |
| Road Inclination              | Longitudinal road slope at the truck's current position. Positive values may represent an uphill slope and negative values a downhill slope.         | Degrees (°) or % grade |
| Road Curvature                | Curvature of the road along the truck's current path. The sign convention should distinguish left and right curves.                                  | 1/m                    |
### Vehicle Identification and Platoon Management
| Data                    | Description                                                                                                    | Unit                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| Vehicle Identifier      | Unique identifier assigned to the truck, allowing other platoon members to distinguish it from other vehicles. | Identifier; no physical unit |
| Position in the Platoon | The truck's assigned position in the platoon, such as leader, second truck, or third truck.                    | Integer or enumerated role   |
| Vehicle Length          | Total length of the truck, including the relevant tractor and trailer configuration.                           | m                            |
| Vehicle Weight          | Current total vehicle mass, including the tractor, trailer, cargo, and other loads.                            | kg                           |
### Threat Detection and Safety Events
|Data|Description|Unit|
|---|---|---|
|Detected Intruder Vehicle|Indicates whether a vehicle not belonging to the platoon has been detected in front of or behind the truck. The message should identify the detection location and, if possible, the relative position of the vehicle.|Boolean or enumerated state|
|Intruder Relative Distance|Distance between the truck and the detected non-platoon vehicle. This is an additional parameter that can help determine the severity of the situation.|m|
|Safety Event Status|Indicates whether a safety-relevant event has been detected, such as an unexpected cut-in, loss of safe following distance, or obstacle detection.|Enumerated state|
### Braking Capability and Brake System Status
| Data                                        | Description                                                                                                                                                                                                            | Unit                                               |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Brake Response Delay                        | Estimated time between a braking command being issued and the corresponding braking response beginning. The measurement should specify which stages of the response are included.                                      | ms                                                 |
| Braking Capability Confidence / Uncertainty | Indicates the confidence or uncertainty associated with the truck's estimated braking capability. The representation must be explicitly defined, for example, a confidence value or a statistical uncertainty measure. | % confidence, or m/s² for acceleration uncertainty |
| Braking Capability Timestamp                | Time at which the braking capability estimate was generated or last updated.                                                                                                                                           | Unix time (ms) or synchronized time format         |
| Brake System Health Status                  | Indicates the operational condition of the braking system, including relevant faults or degraded operating conditions.                                                                                                 | Enumerated state                                   |
| Maximum Available Deceleration              | Estimated maximum deceleration currently available under the truck's operating conditions. This may depend on brake condition, tire-road friction, load, and road slope.                                               | m/s²                                               |

### Driver to driver communication
| Data                | Description                                                                                                                                            | Unit                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Voice Communication | Real-time audio communication between the leader's driver and the drivers of the following trucks for coordination, instructions, and hazard warnings. | kbps; latency in ms                                       |
| Video Streaming     | Real-time video transmission from the leader truck to the following trucks, allowing their drivers to observe the road ahead.                          | fps; resolution in pixels; bitrate in Mbps; latency in ms |

## Communication State Machine
**IDLE & HANDSHAKE:** The system searches for an active platoon and exchanges static initialization data (e.g., truck weight).

**CONNECTED:** Normal operating mode with an active "X" Hz telemetry flow and continuous voice channel transmission.

**DISCONNECTING:** Triggered when a truck leaves the platoon, ensuring the rest of the network is notified before the radio link is closed.

**RECONNECTING_WAIT:** A fault-tolerance grace period. If a packet is dropped, the system waits up to "X" seconds to recover the signal.

**LINK_FAILED:** Final confirmation of connection loss. The network unit triggers a flag, forcing the vehicle to transition its physical control scheme to a degraded or standalone mode.
```mermaid
stateDiagram-v2
    [*] --> IDLE : Power On
    IDLE --> HANDSHAKE : Join Request
    HANDSHAKE --> CONNECTED : Successful Negotiation
    
    %% Normal Operation & Voluntary Leave
    CONNECTED --> DISCONNECTING : Leave Request (Uncoupling)
    DISCONNECTING --> IDLE : Connection Closed
    
    %% Fault Tolerance & Failures
    CONNECTED --> RECONNECTING_WAIT : Packet Lost
    RECONNECTING_WAIT --> CONNECTED : Signal Recovered
    RECONNECTING_WAIT --> LINK_FAILED : Wait Timer > 2s
    LINK_FAILED --> IDLE : Network Reset
```
## Behavior State Machine
**STANDALONE_MODE:** The truck operates via standard manual driving or basic ACC, relying solely on local sensors without cooperative V2X data.

**COUPLING_MANEUVER:** The truck adjusts its speed and distance to safely merge into an active platoon formation.

**PLATOONING_ACTIVE:** Optimal state executing the C-ACC loop. The truck maintains a tight gap utilizing combined V2X and local radar data.

**SUB_PLATOONING_MODE (Cut-in Handling):** Triggered when an external vehicle enters the gap between two trucks. The follower truck gracefully decelerates to increase the physical safety gap using its local radar, but logically remains part of the platoon by continuing to listen to the leader's V2X telemetry.

**EMERGENCY_OVERRIDE:** Triggered by critical events (e.g., the network state machine declaring LINK_FAILED or an emergency braking alert). The system applies maximum braking pressure and alerts the driver to take manual control.
```mermaid
stateDiagram-v2
    [*] --> STANDALONE_MODE : Ignition
    
    STANDALONE_MODE --> COUPLING_MANEUVER : V2X Handshake Initiated
    COUPLING_MANEUVER --> PLATOONING_ACTIVE : Coupling Successful
    
    %% Normal and Cut-in Operations
    PLATOONING_ACTIVE --> SUB_PLATOONING_MODE : Cut In Detected
    SUB_PLATOONING_MODE --> PLATOONING_ACTIVE : Path Cleared
    PLATOONING_ACTIVE --> STANDALONE_MODE : Voluntary Uncoupling
    
    %% Failures and Emergencies
    PLATOONING_ACTIVE --> EMERGENCY_OVERRIDE : Network Failed or Emergency
    SUB_PLATOONING_MODE --> EMERGENCY_OVERRIDE : Network Failed or Collision Risk
    EMERGENCY_OVERRIDE --> STANDALONE_MODE : Manual Control Resumed
```

## Behavior Activity Diagram
**Parallel Execution:** The system simultaneously reads the physical environment via local sensors (radar, topography) and the predictive kinematics from the V2X payload.

**Data Fusion:** By combining local distance measurements with the leader's exact acceleration and torque intent, the system eliminates mechanical reaction delays.

**Decision Node:** The algorithm prioritizes safety over efficiency. If an emergency braking flag or severe deceleration is detected, it immediately bypasses the efficiency calculations to apply maximum braking. Otherwise, it calculates the most fuel-efficient acceleration curve based on road incline and friction.
```mermaid
flowchart TD
    Start((Start Loop)) --> Fork1{Data Sync}
    
    %% Parallel Data Gathering
    Fork1 --> ReadSensors[Read Local Sensors: Radar, Incline, Friction]
    Fork1 --> ReadV2X[Read V2X Payload: Leader Accel, Torque]
    
    ReadSensors --> Join1{Merge}
    ReadV2X --> Join1
    
    %% Processing
    Join1 --> CalcError[Calculate Distance Error & Relative Velocity]
    CalcError --> Decision{Emergency Event?}
    
    %% Actuation
    Decision -->|Yes: Leader Braking Hard| Brake[Apply Maximum Braking Pressure]
    Decision -->|No: Normal Operation| EcoDrive[Calculate Optimal Acceleration for Fuel Efficiency]
    
    Brake --> Actuate[Send Signal to Actuators]
    EcoDrive --> Actuate
    Actuate --> End((End Loop))
```

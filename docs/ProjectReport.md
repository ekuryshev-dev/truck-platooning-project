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


## Behavior State Machine


## Behavior Activity Diagram


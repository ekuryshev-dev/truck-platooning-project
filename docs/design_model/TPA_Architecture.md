# Truck Platooning System Architecture

## Overview

- This document proposes an architecture for the Truck Platooning System (TPS).
- The architecture assumes that each truck executes an instance of this application.
- The architecture supports a truck operating in one of the following roles at a time: as a platoon leader, a follower, or in standalone operation.

## On-Board System Block Definition Diagram

The BDD shows the On-Board System (OBS), its six subsystems, and the hardware blocks it interfaces with.

![On-Board System Block Definition Diagram](./diagrams/OBS_BDD.svg)

## Subsystem architecture

Each truck runs one `PlatooningApplication` that coordinates the subsystems below.
Important notes:
1. The system is meant to separate the context provided by the Platoon and the truck's own responsibility.
2. The Platoon coordination subsystem provides the Local World Model, which contains context such as the truck's role, platoon membership, and immediate predecessor. Predecessor telemetry is received through the V2V communications subsystem.
3. This information helps each truck decide what to do, but it is not a remote command to steer, accelerate, or brake.

The IBD shows the information and command exchanges between subsystem parts and the external blocks.

![On-Board System Internal Block Diagram](./diagrams/OBS_IBD.svg)

### Subsystem responsibilities

| Subsystem | Responsibilities and IBD exchanges |
| --- | --- |
| Driver interaction | Receives buttons, pedal, and steering-wheel inputs from the Control Panel; sends driver input/override to motion planning and control and join/leave requests to platoon coordination; receives the Local World Model from platoon coordination and presents system status on the Control Panel. |
| Platoon coordination | Manages membership and runtime role. Provides the Local World Model to driver interaction and V2V communications and receives join/leave requests from driver interaction. |
| V2V communications | Exchanges data with predecessor and successor vehicles. Receives the predecessor's platoon data and telemetry, the Local World Model from platoon coordination, and local telemetry from vehicle state and perception; forwards predecessor telemetry to motion planning and control and shares the Local World Model and telemetry with the successor vehicle. |
| Vehicle state and perception | Receives sensor data from the Sensor Suite and provides local telemetry to V2V communications and motion planning and control. |
| Motion planning and control | Uses local and predecessor telemetry plus driver input/override to produce and safety-check control commands. Exchanges control commands and feedback with the vehicle interface. |
| Vehicle interface | Translates control commands into hardware-specific actuator commands that adjust the truck's acceleration and/or direction of travel, and returns actuator feedback to motion planning and control. |

The control interaction in a nutshell is: **local and predecessor telemetry + driver input → safety-checked control command → hardware-specific actuator command**.

**End-to-end example:** Given a platoon is already formed, each truck shares its Local World Model and telemetry over V2V with its successor and receives platoon data and telemetry from its predecessor. The truck combines predecessor data with local sensor data (such as the measured gap to the truck ahead) and driver inputs. Motion planning and control checks the resulting control command for safety; the vehicle interface translates it into hardware-specific actuator commands that adjust the truck's acceleration and/or direction of travel, then returns actuator feedback.

## C++ Class Architecture

The class diagram shows the proposed C++ application classes and their key relationships across the subsystems. `PlatooningApplication` coordinates subsystem lifecycles.

```mermaid
classDiagram
    class PlatooningApplication {
        +start()
        +stop()
        +run()
    }

    class PlatoonCoordinator {
        +requestJoin()
        +requestLeave()
        +setRole(role)
        +updateMembership()
    }
    class VehicleRole {
        <<enumeration>>
        STANDALONE
        LEADER
        FOLLOWER
    }

    class V2XCommunicationService {
        +sendLocalWorldModel()
        +sendTelemetry()
        +receiveMessages()
        +linkHealth()
    }
    class MessageValidator {
        +validateEnvelope()
        +validateFreshness()
        +validateMembership()
    }

    class VehicleStateEstimator {
        +readLocalInputs()
        +buildStateSnapshot()
    }
    class LocalVehicleState {
        +timestamp
        +motion
        +relativeObjects
        +health
        +uncertainty
    }

    class PlatoonController {
        +computeProposal(state, platoonContext)
        +checkProposal()
        +selectDegradedBehavior()
        +driverOverrideActive()
    }
    class MotionProposal {
        +targetSpeed
        +targetAcceleration
        +validUntil
    }

    class VehicleControlGateway {
        +submitApprovedCommand()
        +readControlHealth()
    }
    class DriverInterface {
        +showStatus()
        +notifyDriver()
        +readDriverInput()
    }

    PlatooningApplication *-- PlatoonCoordinator
    PlatooningApplication *-- V2XCommunicationService
    PlatooningApplication *-- VehicleStateEstimator
    PlatooningApplication *-- PlatoonController
    PlatooningApplication *-- VehicleControlGateway
    PlatooningApplication *-- DriverInterface
    PlatoonCoordinator --> VehicleRole
    V2XCommunicationService --> MessageValidator : received messages
    VehicleStateEstimator --> LocalVehicleState
    PlatoonController --> LocalVehicleState : local state
    PlatoonController --> MotionProposal : computes and checks
    PlatoonController <--> VehicleControlGateway : control command / feedback
    DriverInterface --> PlatoonController : input / override
    DriverInterface --> PlatoonCoordinator : join / leave / role requests
    VehicleStateEstimator --> V2XCommunicationService : local telemetry
    MessageValidator --> PlatoonController : predecessor telemetry
    PlatoonCoordinator --> DriverInterface : Local World Model
    PlatoonCoordinator --> V2XCommunicationService : Local World Model
```

### Component responsibilities

| Component | Subsystem | Responsibility and boundary |
| --- | --- | --- |
| `PlatooningApplication` | On Board System | Owns component lifetimes and startup/shutdown. Coordinates the subsystem services; it is not itself a motion-control algorithm. |
| `PlatoonCoordinator` | Platoon coordination | Manages discovery, membership, coupling, leaving, and the current role. Checks that the truck and platoon are eligible for a requested role and provides the Local World Model to driver interaction and V2V communications. |
| `V2XCommunicationService` | V2V communications | Transports versioned, bounded Local World Model and telemetry, and reports link health. It shares the local model and telemetry with the successor vehicle and receives predecessor data. |
| `MessageValidator` | V2V communications | Checks message structure, identity/membership, sequence, timestamp/freshness, units/schema version, and applicable security protections before data is used. |
| `VehicleStateEstimator` | Vehicle state and perception | Collects local sensor and vehicle-health inputs and publishes a timestamped, internally consistent state snapshot with validity and uncertainty. |
| `PlatoonController` | Motion planning and control | Produces a motion proposal using local state, validated predecessor telemetry, platoon context, and constraints. Checks proposals against local health, driver input, and operating limits. |
| `VehicleControlGateway` | Vehicle interface | Adapts application-level control commands to the specific vehicle's hardware interfaces, which can differ between vehicles. Accepts only approved local commands and reports actuator feedback and faults. |
| `DriverInterface` | Driver interaction | Interfaces with the Control Panel by reading the driver's button, pedal, and steering-wheel inputs. Routes driver overrides to motion planning and control and join/leave requests to platoon coordination, and presents the Local World Model as system status to the driver. |

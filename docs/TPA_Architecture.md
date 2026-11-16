# Truck Platooning System Architecture

## Overview

- This document proposes an architecture for the Truck Platooning System (TPS).
- The architecture assumes that each truck executes an instance of this application.
- The architecture supports a truck operating in one of the following roles at a time: as a platoon leader, a follower, or in standalone operation.
- Every truck contains a local driver interface, local control and safety responsibilities.

## Subsystem architecture

Each truck runs one `PlatooningApplication` that coordinates the subsystems below.
Important notes:
1. The system is meant to sepparate the context provided by the Platoon and the truck's own responsibility.
2. PlatoonCoordinator subsystem supplies such context. For example: the truck's role, the platoon membership, which truck is ahead, etc. It also provides information about the Platoon motion intent, for example, the leader's reported speed or planned acceleration.
3. This information helps each truck decide what to do, but it is not a remote command to steer, accelerate, or brake.

```mermaid
flowchart LR
    Driver[Driver]
    Peers[Other platoon trucks]
    Vehicle[Vehicle sensors and control interfaces]

    subgraph Truck["Truck Platooning Application"]
        direction LR

        subgraph HMI["Driver interaction subsystem"]
            DriverInterface[DriverInterface]
        end

        subgraph Coordination["Platoon coordination subsystem"]
            Coordinator[PlatoonCoordinator<br/>membership, role, coupling and leaving]
        end

        subgraph Communications["V2X communications subsystem"]
            Comm[V2XCommunicationService]
            Validator[MessageValidator]
            Comm -->|incoming messages| Validator
        end

        subgraph Perception["Vehicle state and perception subsystem"]
            Adapters[Sensor and vehicle-state adapters]
            Estimator[VehicleStateEstimator]
            Adapters -->|timestamped local inputs| Estimator
        end

        subgraph Motion["Motion planning and control subsystem"]
            Controller[PlatoonController]
            Proposal[MotionProposal]
            Controller -->|proposed local motion| Proposal
        end

        subgraph Safety["Local safety subsystem"]
            Supervisor[SafetySupervisor]
        end

        subgraph VehicleAccess["Vehicle interface subsystem"]
            Gateway[VehicleControlGateway]
        end

        subgraph Diagnostics["Diagnostics and health subsystem"]
            DiagnosticService[DiagnosticsService]
        end

        Coordinator -->|role and membership context| Controller
        Validator -->|validated platoon state and intent| Controller
        Validator -->|membership information| Coordinator
        Coordinator -->|join, leave and membership messages| Comm
        Coordinator -->|status and leader role| Comm
        Controller -->|leader motion intent when applicable| Comm
        Estimator -->|local state snapshot| Controller
        Estimator -->|local state and health| Supervisor
        Proposal --> Supervisor
        Supervisor -->|approved command only| Gateway
        Gateway -->|control health| Supervisor
        DriverInterface -->|driver override| Supervisor
        DriverInterface -->|join, leave and role requests| Coordinator
        Supervisor -->|warnings and mode changes| DriverInterface
        Coordinator -->|platoon role and status| DriverInterface

        Coordinator -. events and health .-> DiagnosticService
        Comm -. events and health .-> DiagnosticService
        Estimator -. events and health .-> DiagnosticService
        Controller -. events and health .-> DiagnosticService
        Supervisor -. events and health .-> DiagnosticService
        Gateway -. events and health .-> DiagnosticService
    end

    Driver -->|display and driver input| DriverInterface
    Peers <-->|V2V status and motion intent| Comm
    Vehicle -->|sensor and vehicle-state data| Adapters
    Vehicle -->|actuator and interface feedback| Gateway
    Gateway -->|approved local control request| Vehicle
```

### Subsystem responsibilities

| Subsystem | Components | Main interactions |
| --- | --- | --- |
| Driver interaction | `DriverInterface` | Receives driver requests and override input; presents current mode, warnings, and takeover requests. |
| Platoon coordination | `PlatoonCoordinator` | Manages membership and runtime role. Uses validated network information and supplies role/context to control and status to the driver. |
| V2X communications | `V2XCommunicationService`, `MessageValidator` | Exchanges bounded status and motion-intent messages with peer trucks. Incoming data is validated before reaching coordination or control. |
| Vehicle state and perception | Sensor/vehicle-state adapters, `VehicleStateEstimator` | Collects local sensor and vehicle feedback, then provides a timestamped state snapshot to control and safety. |
| Motion planning and control | `PlatoonController`, `MotionProposal` | Combines local state with validated platoon context to produce a proposal. When this truck is the leader, its intent may be sent over V2X. |
| Local safety | `SafetySupervisor` | Checks the proposal, local state/health, vehicle-control health, and driver input. Only approved local commands proceed to the vehicle interface. |
| Vehicle interface | `VehicleControlGateway` | Adapts approved commands and vehicle feedback to the platform's existing interfaces; it does not consume V2V commands directly. |
| Diagnostics and health | `DiagnosticsService` | Receives component events and health information for monitoring and later diagnosis; it must not block control or override paths. |

The control interaction in a nutshell is: **local state + validated platoon context → motion proposal → safety check → approved vehicle command**.

**Use case example:** Given a Platoon is already formed, a leader truck can broadcast its current state and intended motion. Each follower truck validates that message, combines it with its own sensor readings (such as the measured gap to the truck ahead), and computes a local motion proposal. Its `SafetySupervisor` subsystem checks that proposal against local conditions, vehicle capabilities, faults, and driver input. If the motion proposal is approved the `VehicleControlGateway` sends the appropriate instructions to its vehicle interfaces.

## C++ Class Architecture

From the Subsystem Architecture, the following classes are proposed for the C++ application.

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
        +sendStatus()
        +sendMotionIntent()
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
    }

    class MotionProposal {
        +targetSpeed
        +targetAcceleration
        +validUntil
    }

    class SafetySupervisor {
        +checkProposal()
        +selectDegradedBehavior()
        +driverOverrideActive()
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

    class DiagnosticsService {
        +recordEvent()
        +reportHealth()
    }

    PlatooningApplication *-- PlatoonCoordinator
    PlatooningApplication *-- V2XCommunicationService
    PlatooningApplication *-- VehicleStateEstimator
    PlatooningApplication *-- PlatoonController
    PlatooningApplication *-- SafetySupervisor
    PlatooningApplication *-- VehicleControlGateway
    PlatooningApplication *-- DriverInterface
    PlatooningApplication *-- DiagnosticsService
    PlatoonCoordinator --> VehicleRole
    V2XCommunicationService --> MessageValidator
    VehicleStateEstimator --> LocalVehicleState
    PlatoonController --> LocalVehicleState
    PlatoonController --> MotionProposal
    SafetySupervisor --> MotionProposal
    SafetySupervisor --> VehicleControlGateway
    SafetySupervisor --> DriverInterface
    PlatoonCoordinator --> V2XCommunicationService : membership and intent
    DiagnosticsService ..> PlatooningApplication : health and events
```

### Component responsibilities

| Component | Responsibility and boundary |
| --- | --- |
| `PlatooningApplication` | Owns component lifetimes and startup/shutdown. Coordinates services; it is not itself a motion-control algorithm. |
| `PlatoonCoordinator` | Manages discovery, membership, coupling, leaving, and the current role (`LEADER`, `FOLLOWER`, or `STANDALONE`). Checks that the truck and platoon are eligible for a requested role. |
| `V2XCommunicationService` | Transports versioned, bounded messages and reports link health. Transport success is not proof that a message is valid or safe to use. |
| `MessageValidator` | Checks message structure, identity/membership, sequence, timestamp/freshness, units/schema version, and applicable security protections before data is used. |
| `VehicleStateEstimator` | Collects local sensor and vehicle-health inputs and publishes a timestamped, internally consistent state snapshot with validity and uncertainty. |
| `PlatoonController` | Produces a motion proposal. A leader may publish its intended motion; a follower combines validated platoon context with local state and constraints. The controller does not access actuators. |
| `SafetySupervisor` | Independently checks the proposal, local health, driver input, and operating limits. It can reject a proposal or request a vehicle-specific degraded response. Its authority and safe behaviors must be defined and validated for the target vehicle. |
| `VehicleControlGateway` | Narrow adapter to the vehicle's existing control interfaces. Accepts only approved local commands and reports faults; it does not interpret V2V messages. |
| `DriverInterface` | Displays mode, readiness, warnings, and takeover requests, and reports driver actions. Driver authority and the effect of overrides must be explicit. |
| `DiagnosticsService` | Records health and safety-relevant transitions for diagnosis and validation without blocking time-sensitive control paths. |

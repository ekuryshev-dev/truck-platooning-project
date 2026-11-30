# Glossary

These working definitions apply to the current project scope.

| Term | Definition |
|---|---|
| **Platoon** | A group of two or more trucks whose cooperative movement is coordinated by interacting on-board systems. |
| **Leader truck** | The truck occupying the leading position in a platoon. In the considered scenario, its movement is controlled by the driver. |
| **Follower truck** | A truck following another participant in the platoon. While automatic mode is active, its on-board system generates movement control commands. |
| **On-board system** | The hardware and software system installed in one truck that processes measurements, provides communication, and generates control commands. Each truck runs an instance of the same solution, with its role assigned at runtime. |
| **On-board sensor data** | Measurements collected by sensors installed on the same truck as the on-board system using them. The data must meet the applicable validity and freshness criteria. |
| **Platooning system** | A collection of two or more interacting on-board systems that jointly provide platooning functions. |
| **Automatic platoon-following mode** | The operating mode of a follower truck in which the on-board system controls acceleration, braking, and steering to follow the preceding truck and maintain the target inter-vehicle distance. |
| **Manual driving** | A state in which a truck is not a member of an active platoon. In this state the driver is responsible for controlling the truck.
| **Platoon readiness** | The configured eligibility conditions a truck and destination platoon must satisfy before the truck can join or participate in a platoon merge. |
| **Truck coupling** | The procedure by which one truck joins an existing platoon and establishes its assigned position and following gap. |
| **Platoon merge** | The coordinated procedure by which two active platoons combine into one platoon with a single designated leader and an assigned order for every participating truck. |
| **Platoon role and position** | A truck's assigned function in a platoon (leader or follower) and its order within that platoon. |
| **Transition-to-manual mode** | A controlled handover mode in which the on-board system requests driver takeover and continues local sensor-based vehicle control during the driver reaction interval. The mode ends with confirmed driver takeover or, if takeover is not confirmed in time, initiation of a minimal-risk stop. |
| **Driver reaction interval** | The configured time allowed for the driver to respond to a takeover request and confirm control. The interval is a TBD value that must be validated for the operating concept. |
| **Confirmed driver takeover** | A driver input that the on-board system recognizes as confirmation that the driver has assumed vehicle control. The confirmation method is a TBD design decision. |
| **Minimal-risk stop** | A vehicle-specific response that notifies reachable platoon members and gradually reduces the truck's speed to a complete stop, while accounting for more urgent local safety conditions. |
| **Platoon-stop notification** | A message sent to reachable platoon members to announce that a minimal-risk platoon stop has been initiated. A receiving truck's on-board system applies its own local safety response. |
| **Motion intent** | A truck's reported state or planned motion, such as speed or predicted acceleration. It is information for another truck's local decision-making, not a direct actuator command. |
| **Required communication link** | A communication connection or message flow that the system's operating policy requires to be available for the current platooning role. |
| **Link recovery policy** | The configured retry behavior, including the retry limit or timeout, used to attempt to re-establish a required communication link. |
| **Degraded operating state** | An operating state entered when a fault or loss of required capability prevents normal platooning operation. |
| **Required sensor** | A sensor whose data must be available and valid to enable and maintain automatic platoon-following mode. |
| **Optional sensor** | A sensor whose data are used to improve on-board system operation, but whose missing or invalid data do not, by themselves, prevent automatic platoon-following mode from being enabled or maintained. |
| **Dispatch Service** | An external system that plans platoon formation and changes, sends assignments to drivers, and receives operational information from on-board systems and assignment outcomes. It may authorize truck joins or coordinate platoon merges instead of the current leader truck's on-board system. |

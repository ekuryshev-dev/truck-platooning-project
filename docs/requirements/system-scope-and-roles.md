# System Scope and Roles

This document defines the purpose and boundaries of the platooning system and describes the responsibilities of the driver and each truck’s on-board system.

## 1. System Purpose and Boundary

The project considers a system for the cooperative movement of two or more trucks in a platoon. Its purpose is to support safe driving at reduced inter-vehicle distances that can reduce aerodynamic drag and fuel consumption.

The platooning system consists of interacting on-board systems. Each truck runs the same on-board system and can act as either a leader or a follower. The first truck in the platoon is the leader. All trucks behind it are followers. A truck’s role can change as the platoon membership or order changes.

The primary object of development is the on-board system, its behaviour, and its interaction with other on-board systems. Their cooperative operation is considered in the context of the platooning system.

## 2. Distribution of Vehicle Control

Longitudinal and lateral control are independent. The driver can resume either function while the other remains automated. Joining a platoon does not automatically activate a driving mode, and resuming manual control does not end platoon membership.

Both leaders and followers can use Adaptive Cruise Control (ACC) for longitudinal control and Lane Following Assist (LFA) for lateral control when the respective operating conditions are met.

Only followers can use Cooperative Adaptive Cruise Control (CACC). CACC requires confirmed platoon membership, valid local measurements and valid cooperative data from trucks ahead. The leader may receive telemetry from followers but does not use it to adjust its own longitudinal motion.

The engine, braking system, and steering mechanisms belong to the vehicle and are outside the on-board system boundary. The on-board system sends commands to them through the corresponding interfaces.

## 3. On-board System Components and Environment

The on-board system includes computing resources, communication equipment, the driver interface, and sensors installed specifically for its operation.

Existing vehicle sensors remain part of the vehicle. The on-board system may use their data through available interfaces if the sensors meet the necessary criteria.

The specific allocation of sensors to the on-board system or the vehicle will be determined later. The model must preserve the distinction between an internal sensor and an interface to an external measurement source.

The external environment of a single on-board system includes the driver, other on-board systems, existing vehicle systems, the road, and other road users.

## 4. Platoon Membership and Coordination

Drivers initiate platoon formation, joining and departure. The participating on-board systems establish and maintain vehicle-to-vehicle (V2V) communication, coordinate these procedures and inform drivers of the outcome.

Each truck maintains a local membership roster. Authority to change membership depends on the type of change and the truck’s position. Trucks can join an existing platoon only at the rear. The last member (the tail) evaluates each request and decides whether to admit the candidate. When a driver requests departure, the departing truck’s on-board system notifies the other members.

Trucks propagate membership changes through their neighbours. Each recipient checks the authority of the original decision maker against its local roster before applying the change. Local rosters may differ temporarily while a change propagates.

## 5. Failure Handling and Recovery

Each on-board system monitors local sensors, communication with other trucks and the availability of the data required by each active control mode. It attempts to restore lost connections while continuing local monitoring and allowing the driver to resume control at any time.

If CACC can no longer operate, the system switches to ACC when available. This also applies when a follower using CACC becomes the leader. After a temporary loss of cooperative data, a follower that remained in ACC may automatically resume CACC once all required conditions remain satisfied for a sustained period.

If automated longitudinal control cannot continue under ACC or CACC, the system immediately initiates a Longitudinal Minimum Risk Manoeuvre (LoMRM). If LFA cannot continue, the system immediately initiates a Lateral Minimum Risk Manoeuvre (LaMRM). In each case, the system asks the driver to resume the affected function and applies a risk-reduction strategy within its available capabilities until the driver resumes control.

Membership changes follow separate rules. Loss of contact with an immediate neighbour triggers a check for unreachable members in that direction. After the applicable timeout, the truck at the break removes the unreachable member or group from its local roster and propagates the change. Advance notice of departure shortens the timeout. A truck that loses contact with all other members enters Standalone when its timeout expires.

A verified response to a membership change indicating that the recipient no longer recognises the sender as a member triggers immediate separation from that part of the platoon. The sender enters Standalone only if no other members remain in its group.

Separated groups can continue operating independently. Restoring radio contact alone does not reunite them. Trucks rejoin individually through the joining procedure.

## 6. Out of Scope

Transport planning, route optimisation and optimisation of platoon composition are outside the project scope.

The on-board system is not responsible for route selection, overtaking, or lane changes. The physical engine, braking, and steering mechanisms are not developed within the project.

## 7. Stakeholders and Actors

| Role | Stakeholder | Actor of the on-board system | Interest or interaction |
|---|---|---|---|
| Driver | Yes | Yes | Initiates formation, joining and departure, requests driving modes, receives notifications and can resume longitudinal or lateral control. |
| Other on-board systems | No | Yes | Exchange vehicle data and coordinate membership changes. |
| Existing vehicle systems | No | Yes | Supply measurements and execute control commands through vehicle interfaces. |
| Transport company owner or manager | Yes | Not currently envisaged | Interested in transport efficiency, costs, and operation. |
| Regulatory authorities | Yes | No direct interaction envisaged | Provide mandatory constraints and approval criteria. |
| Maintenance specialist | Yes | No | Interested in vehicle diagnostics and maintenance. |
| Project developers and engineers | Yes | Not envisaged | Design, implement, and verify the on-board system. |

Other on-board systems are external interaction participants when modelling a single on-board system. When modelling the platooning system, they are inside its boundary.

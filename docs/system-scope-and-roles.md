# System Scope and Roles

This document records the current working decisions about the system's purpose, scope, responsibilities, and roles. It is not yet a requirements specification.

## 1. System Purpose and Boundary

The project considers a system for the cooperative movement of two or more trucks in a platoon. Its purpose is to support safe driving at reduced inter-vehicle distances that can reduce aerodynamic drag and fuel consumption.

The platooning system consists of interacting on-board systems. Each on-board system is an instance of the same standardised solution and supports both leader and follower roles. The role is assigned when organising the platoon and is not permanently associated with a particular system instance.

The primary object of development is the on-board system, its behaviour, and its interaction with other on-board systems. Their cooperative operation is considered in the context of the platooning system.

## 2. Distribution of Vehicle Control

In the leader truck, the driver controls steering, acceleration, and braking. Emergency intervention functions remain to be clarified separately.

In follower trucks, the on-board system generates longitudinal and steering control commands. The educational project focuses on longitudinal movement and inter-vehicle distance control. Steering control is represented in a simplified form.

The engine, braking system, and steering mechanisms belong to the vehicle and are outside the on-board system boundary. The on-board system sends commands to them through the corresponding interfaces.

## 3. On-board System Components and Environment

The on-board system includes computing resources, communication equipment, the driver interface, and sensors installed specifically for its operation.

Existing vehicle sensors remain part of the vehicle. The on-board system may use their data through available interfaces if the sensors meet the necessary criteria.

The specific allocation of sensors to the on-board system or the vehicle will be determined later. The model must preserve the distinction between an internal sensor and an interface to an external measurement source.

The external environment of a single on-board system includes the driver, dispatch service, other on-board systems, existing vehicle systems, the road, and other road users.

## 4. Interaction with the Dispatch Service

The dispatch service plans platoon membership, truck order, and the locations and times for formation, joining, leaving, and leader changes.

Dispatch assignments are addressed to drivers and do not directly trigger an automatic manoeuvre. The driver performs the necessary preparation and initiates the corresponding action through the on-board system.

The on-board system performs the technical part of the interaction and provides information about the outcome. A driver's decision to decline an assignment must be distinguished from a technical connection failure or unmet conditions for enabling automatic control.

The dispatch service receives operational information from the on-board systems. Organisational and initial transport information is obtained from transport companies or other external sources. The operation of these sources is outside the project scope.

## 5. Operation During Communication Loss

If communication with the platoon is lost, the on-board system must retain the ability to perform local control using available local measurements.

A transition to a mode with a larger inter-vehicle distance is envisaged. In this mode, the economic benefits of platooning may not be achieved. Transition conditions, actions while increasing the distance, and limitations of this mode will be defined in the requirements and scenarios.

## 6. Out of Scope

The project does not develop algorithms for dispatching, optimal platoon formation, or transport organisation.

The on-board system is not responsible for route selection, overtaking, or lane changes. The physical engine, braking, and steering mechanisms are not developed within the project.

## 7. Preliminary Roles

| Role | Stakeholder | Actor of the on-board system | Interest or interaction |
|---|---|---|---|
| Driver | Yes | Yes | Receives assignments and notifications, initiates actions, and controls the vehicle in the specified modes. |
| Transport company owner or manager | Yes | Not currently envisaged | Interested in transport efficiency, costs, and operation. |
| Dispatch service | Yes, through its users and operator | Yes, as an external system | Sends assignments for the driver and receives operational information and outcomes. |
| Regulatory authorities | Yes | No direct interaction envisaged | Provide mandatory constraints and approval criteria. |
| Maintenance specialist | Yes | To be clarified | Interested in diagnostics and maintenance; a maintenance interface has not yet been defined. |
| Project developers and engineers | Yes | Not envisaged | Design, implement, and verify the on-board system. |

Other on-board systems are external interaction participants when modelling a single on-board system. When modelling the platooning system, they are inside its boundary.

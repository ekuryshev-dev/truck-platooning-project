# UC-08 Handle Communication Loss

[List of use cases](../use-cases.md)

## Overview

The on-board system attempts to restore contact while assessing control readiness and platoon membership separately.

## Basic Course

1. The system detects a loss of contact and attempts to restore communication.
2. It continues local monitoring and any control functions that remain available. It reassesses [longitudinal control](../UC_04/UC-04_description.md) without waiting for the membership timeout.
3. If contact returns before the timeout, the system retains membership and checks incoming data before using it again.

## Alternative Courses

- If contact with an immediate neighbour times out, the system removes the unreachable member or group in that direction and informs the remaining members.
- If the truck loses contact with all other members for the applicable timeout, it enters Standalone.
- If the platoon splits, renewed contact alone does not reunite the groups. Returning trucks must [rejoin individually](../UC_02/UC-02_description.md).

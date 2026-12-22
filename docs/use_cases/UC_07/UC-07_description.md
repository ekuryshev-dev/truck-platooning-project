# UC-07 Handle a Vehicle Cut-in

[List of use cases](../use-cases.md)

## Overview

A vehicle enters the gap between the truck and its platoon predecessor. The truck must respond to the vehicle now directly ahead.

## Basic Course

1. The on-board system detects the intervening vehicle and suspends cooperative following of the platoon predecessor.
2. The system adjusts the truck's motion to maintain a safe gap. The cut-in alone does not change platoon membership.
3. When the vehicle leaves the gap, the system verifies the predecessor and checks whether cooperative following can resume.

## Alternative Courses

If the front and rear groups need to control their motion independently, they retain their common roster while membership remains intact. If communication fails, [UC-08](../UC_08/UC-08_description.md) applies. Trucks from separated platoons must [rejoin individually](../UC_02/UC-02_description.md).

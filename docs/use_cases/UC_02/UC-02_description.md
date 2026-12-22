# UC-02 Join a Platoon

[List of use cases](../use-cases.md)

## Overview

The driver requests admission at the rear of an existing platoon. The last member (the tail) decides whether to admit the truck. Joining leaves both control modes unchanged.

## Basic Course

1. The driver requests to join. The on-board system enters Candidate and establishes communication with the platoon.
2. The system sends the admission request to the tail.
3. The tail checks the request, admits the candidate at the rear and confirms admission.
4. The joining truck enters Member, receives the current roster and informs the driver.
5. The tail propagates the membership change to the other members.

## Alternative Courses

If the driver cancels, the tail rejects the request or the attempt fails or times out, the system returns to Standalone and informs the driver of the outcome.

## Previous activity diagram

The original UC-01 diagram shows admission by the leader, Dispatch involvement and automatic control activation. These steps do not apply to the current UC-02.

[Original diagram (PNG)](UC-02-activity-joining-legacy.png) · [PlantUML source](UC-02-activity-joining-legacy.wsd)

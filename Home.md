# CS690 Final Project - Parking Garage Management System

---

## Assigned Scenario - A Day in the Life of Daniel

**Morning**

Daniel opens the downtown parking garage he manages. A car enters, but he’s not sure if the garage is already full. “We’ve had issues before with letting too many cars in,” he says. Without a clear count of available spots, it’s easy to overfill the garage.

**Late Morning**

A monthly subscriber calls saying their reserved spot was taken. Daniel frowns. “That shouldn’t happen,” he says, realizing there’s no clear way to distinguish reserved spaces from general ones when the garage gets busy.

**Lunch**

While reviewing payments, Daniel notices some cars have stayed longer than expected without paying extra. “We should be charging based on time,” he thinks, realizing there’s no consistent way to calculate fees when someone exceeds their allowed duration.

**Afternoon**

A car tries to exit, but the driver claims they already paid. Daniel checks manually but can’t find a clear record. “There should be a way to confirm payment before letting cars out,” he says, worried about mistakes going unnoticed.

**Evening**

Before closing, Daniel reviews the day. Some spots were empty while others were double-used. “If I could see which spots are occupied, reserved, or available in real time, this would be much easier,” he thinks. Right now, everything depends on guesswork.

---
 
## Business Requirement

Develop a parking garage management software that enables garage operators to accurately track garage utilization and ensure payments are collected; eliminating the guesswork and potential for errors that the current manual process introduces.

---

## Use Cases
### UC1 - Record Entry / Exit of a vehicle
A vehicle arrives at the garage. The system checks whether a spot is available before permitting entry, records the vehicle's entry time, and later processes the exit.

#### UC1 Functional Requirements
+ [FR-01: Check parking spot availability on vehicle entry](https://github.com/aznedy/CS690-Final_Project/issues/1)
+ [FR-02: Block vehicle entry when the garage is at full capacity](https://github.com/aznedy/CS690-Final_Project/issues/2)
+ [FR-03: Record vehicle entry timestamp](https://github.com/aznedy/CS690-Final_Project/issues/3)

### UC2 - Manage Subscriptions / Assign Reserved Spots
The system shall allow the management of subscriptions and association to a reserved space. 

#### UC2 Functional Requirements
+ [FR-04: Add / Remove / Modify Subscriber Data](https://github.com/aznedy/CS690-Final_Project/issues/4)  
+ [FR-06: Display a report of subscribers including the assigned spot, associated vehicle tag and subscription expiration](https://github.com/aznedy/CS690-Final_Project/issues/6)  
+ [FR-05: Allow occupancy of a reserved spot, if no subscriber assigned](https://github.com/aznedy/CS690-Final_Project/issues/5)


### UC3 - Calculate Parking Fee
When a vehicle is ready to exit, the system calculates the fee owed based on how long the vehicle was in the garage. Overage rates are applied if the allowed duration has been exceeded.

#### UC3 Functional Requirements
+ [FR-07: Calculate the parking fee from entry and exit timestamps](https://github.com/aznedy/CS690-Final_Project/issues/7)
+ [FR-08: Apply an overtime rate calculation when the allowed duration is exceeded](https://github.com/aznedy/CS690-Final_Project/issues/8)
+ [FR-09: Display an itemized fee breakdown](https://github.com/aznedy/CS690-Final_Project/issues/9)

### UC4 - Verify Payment Prior to Vehicle Exit
The system records payment transactions and confirms that a vehicle has paid before its exit is permitted. The payments are recorded to a log for later system audits.

#### UC4 Functional Requirements
+ [FR-10: Record payment with the amount and timestamp](https://github.com/aznedy/CS690-Final_Project/issues/10)
+ [FR-11: Require confirmed payment before allowing the vehicle to exit](https://github.com/aznedy/CS690-Final_Project/issues/11)
+ [FR-12: Maintain a payment log](https://github.com/aznedy/CS690-Final_Project/issues/12)

### UC5 - On-Demand Reporting of Garage Status
The operator can view the current state of all parking spots in the garage and generate a daily activity summary.

#### UC5 Functional Requirements
+ [FR-13: Display each parking spot's status](https://github.com/aznedy/CS690-Final_Project/issues/13)
+ [FR-14: Generate a daily activity summary](https://github.com/aznedy/CS690-Final_Project/issues/14)


## Non-Functional Requirements

+ [NFR-02: Physically mark the reserved spots, so that they are not occupied by ad hoc guests.](https://github.com/aznedy/CS690-Final_Project/issues/16)

UC2 Requires the management of subscriptions, but cannot physically stop ad hoc guests from parking in the reserved spots. Signage is a deterrent against misuse, a software record is not. 

+ [NFR-01: Data Reliability - parking spot count and status must remain accurate throughout entry & exit operations](https://github.com/aznedy/CS690-Final_Project/issues/15)

Daniel's primary problem is that the garage gets overfilled because the available parking spot count is not reliable. If the system loses track of occupancy even once, it can potentially invalidate the other system functions. The system must first and foremost provide accurate data. 

## Constraints
- The application must be console-based. 
- The application must use the latest version of dotnet (version 10)

## Prototype

[Prototype Page](https://github.com/aznedy/CS690-Final_Project/wiki/Prototype)

## Prioritization

| Use Case | Priority | Reasoning |
| --- | --- | --- |
| UC1 - Track the Entry & Exit of Vehicles | High | This is the core application requirement, all other Use Cases depend on this | 
| UC3 - Calculate Parking Fee | High | This is the main driver of revenue for the garage, unpaid service is an immediate (likely) unrecoverable loss |
| UC2 - Manage Reserved Spots | Medium | Subscribers can still park without this being implemented. The subscribing customer may miss out on premium spaces, may require partial refunds if the service is unavailable. Depends on a secondary sensor or physical checks to enforce. Software doesn't solve the problem, only creates records of 'what should be'. For that reason, less important than UC1 & UC3  | 
| UC4 - Verify Payment Before Exit | Medium | This is tertiary to UC2, for the initial release, there is no plan for an integration to a payment processor. The entries recorded for exit / fees can substitute for the payment record, since entries will remain a manual process for this version. |
| UC5 - View Garage Status | Low | As commented on a couple requirements, there is no secondary sensor to tell which spaces are occupied or by whom. This reporting is largely dependent on reliable inputs from the operator, as well as customers following the rules. Recommend that v2.0 will include an integration of parking sensors as well as operator training to ensure 100% capture of spot availability. | 

#### Functional Requirement Priorities
Functional requirement priorities are indicated with the Github label on the issues page. Any deviation from the associated use case priority are included in the issue notes. 

The Non-functional Requirements are listed in priority order. 

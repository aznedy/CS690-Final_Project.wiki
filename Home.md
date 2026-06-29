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

Develop a parking garage management software that enables garage operators to accurately track spot availability, enforce reserved spot assignments, calculate parking fees based on duration of use, verify payment has been received before a vehicle exits, and view the real-time status of all parking spots; eliminating the guesswork and potential for errors the current manual process introduces.

---

## Use Cases
### UC1 - Enter / Exit Vehicle
A vehicle arrives at the garage. The system checks whether a spot is available before permitting entry, records the vehicle's entry time, and later processes the exit.

### UC2 - Manage Reserved Spots
The system distinguishes reserved parking spots from ones available to ad hoc guests and ensures that only authorized subscribers may use reserved spaces.

### UC3 - Calculate Parking Fee
When a vehicle is ready to exit, the system calculates the fee owed based on how long the vehicle was in the garage. Overage rates are applied if the allowed duration has been exceeded.

### UC4 - Verify Payment Prior to Vehicle Exit
The system records payment transactions and confirms that a vehicle has paid before its exit is permitted. The payments are recorded to a log for later system audits.

### UC5 - Real-Time Reporting of Garage Status
The operator can view the current state of all parking spots in the garage and generate a daily activity summary.

## Non-Functional Requirements
Daniel's core problem is that the garage gets overfilled because the available parking spot count is not reliable. If the system loses track of occupancy even once, it can potentially invalidate the other system functions. The system must first and foremost provide accurate data. 



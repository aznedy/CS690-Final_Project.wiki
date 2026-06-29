# CS690 Final Project - Parking Garage Management System

---

## Assigned Scenario

**A Day in the Life of Daniel - Parking Garage Manager**

Daniel manages a downtown parking garage and faces a series of daily challenges. In the morning, he is unsure whether the garage is full before allowing a car to enter, which risks an overcount. In the late morning, a monthly subscriber calls to report their reserved spot was taken. Daniel has no clear way to distinguish reserved spaces from general ones when the garage gets busy. 

At lunch, Daniel notices that some cars have stayed longer than their allowed time without being charged extra, revealing no consistent fee calculation process. In the afternoon, a driver claims to have already paid but Daniel cannot locate the payment record, raising concerns about letting cars exit without confirmed payment. By evening, Daniel realizes that without a real-time view of which spots are occupied, reserved, or available, daily operations rely largely on guesswork.

## Business Requirement

Develop a parking garage management software that enables garage operators to accurately track spot availability, enforce reserved spot assignments, calculate parking fees based on duration of use, verify payment has been received before a vehicle exits, and view the real-time status of all parking spots; eliminating the guesswork and potential for errors the current manual process introduces.

## Use Cases
### UC1 - Enter / Exit Vehicle
A vehicle arrives at the garage. The system checks whether a spot is available before permitting entry, records the vehicle's entry time, and later processes the exit.

### UC2 - Manage Reserved Spots
The system distinguishes reserved parking spots from ones available to ad hoc guests and ensures that only authorized subscribers may use reserved spaces.

### UC3 - Calculate Parking Fee
When a vehicle is ready to exit, the system calculates the fee owed based on how long the vehicle was in the garage. Overage rates are applied if the allowed duration has been exceeded.

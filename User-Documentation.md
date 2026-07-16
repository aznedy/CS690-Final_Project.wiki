## Launch the application
* Change directory to the project directory
  * ```cd ParkingGarageManagement\ParkingGarage```

* Start the application
  * ```dotnet run```

## Usage
* The application presents the main menu when started
<img width="461" height="158" alt="v2_UI_MainMenu" src="https://github.com/user-attachments/assets/b076b96a-3adb-410e-bfd1-4144342bb1e6" />


* Use the up and down arrow keys to select the menu option you want to use
  * The option is selected when the '>' appears to the left of the option. 

## Record Entry
* The record entry option requires the entry of the vehicle tag / license plate. 
  * Press the Enter key after the alphanumeric tag details have been entered. 
  * The application displays a status message after the vehicle entry has been recorded, then returns to the main menu.

<img width="293" height="109" alt="v2_UI_RecordEntry" src="https://github.com/user-attachments/assets/cab39ccb-60ac-4759-90d4-d31a35371365" />


### Garage Full  
* If the garage is full, the program will print the red garage full message to the screen.
 
<img width="462" height="154" alt="v2_UI_RecordEntryFull" src="https://github.com/user-attachments/assets/c7b24962-5024-4455-9114-c013072d700d" />



## Record Exit
* The record exit screen presents a list of the currently parked vehicle tags. Select the entry in the list to record the exit. Subsequently the application returns to the main menu. 
<img width="586" height="385" alt="v2_UI_RecordExit" src="https://github.com/user-attachments/assets/e9223e8f-527e-4385-8bed-ebc415440b6a" />



### Exit Record & Fee  
* Upon selecting the vehicle tag in the exit menu, the system will record the exit and print the fee, along with an itemized fee list on screen.
<img width="532" height="322" alt="v2_UI_RecordExitFeeBreakDown" src="https://github.com/user-attachments/assets/51536967-7d2b-4bdb-893a-0824ecae7f66" />

### Payments  
* When exiting the operator will be prompted to record one or more payment. The payment screen will prompt for additional payments if the full balance is not satisfied on the previous.  
  * The initial selection is the payment type Cash or Card
  <img width="800" height="517" alt="v3_UI_Payment" src="https://github.com/user-attachments/assets/85338489-be23-4fd8-8f2c-cef16f12519d" />

  * Then the payment amount - the screenshot shows a cash and a card payment. 
  <img width="800" height="572" alt="v3_UI_RecordExitFeeBreakDown Payments" src="https://github.com/user-attachments/assets/751d9ed4-bf42-4dee-8df7-b977d7a66719" />


## Manage Subscribers Functions  
Upon launching the manage subscribers menu, the subscribers table is presented, along with the functions menu. 

### Add Subscribers
<img width="646" height="360" alt="v2_UI_ManageSubscribersMain" src="https://github.com/user-attachments/assets/81add4da-ed7d-413d-8401-07c626f1fd0e" />

* Selecting the add subscribers menu presents a submenu, where each field can be entered serially.

<img width="646" height="268" alt="v2_UI_ManageSubscribersAdd" src="https://github.com/user-attachments/assets/871bc75c-0c84-4702-8492-c64591547ad9" />

### Modify Subscriber
<img width="651" height="375" alt="v2_UI_ManageSubscribersMod" src="https://github.com/user-attachments/assets/a72153ed-0e5a-47a3-9841-407e1efefdb5" />

* The modify subscriber menu presents the subscriber fields and allows editing of each field.

<img width="642" height="226" alt="v2_UI_ManageSubscribersModEdit" src="https://github.com/user-attachments/assets/4474fab8-0d01-48f3-942c-bfd6d907db4b" />

### Remove Subscriber
* The remove subscriber presents a list of subscribers, and allows deletion. There is a confirmation step after selecting the subscriber, in case one is selected in error.  
<img width="648" height="379" alt="v2_UI_ManageSubscribersRemove" src="https://github.com/user-attachments/assets/d9b77292-3d3e-4299-903f-8274bddf5609" />


## Daily Report
* The Daily Report presents a list of the last 7 dates and allows selection to display a report containing Total Entries, Total Exits, Revenue Collected and the Entries per hour bar graph. 
<img width="800" height="520" alt="v3_UI_DailyReport" src="https://github.com/user-attachments/assets/e223ea08-27a5-46bb-8c4a-3c99a99727b0" />



## Spot Status
* The spot status presents the status of each spot. There are several statues:  
[A]vailable, [O]ccupied, [R]eserved, Subscribed, [U] Reserved, Unassigned.   
_(v3.0 Enhancement) will allow assigement of a spot with [U] status_

<img width="640" height="268" alt="v2_UI_SpotStatus" src="https://github.com/user-attachments/assets/6ea872ce-bb36-4107-80ce-cc73b91a49b4" />





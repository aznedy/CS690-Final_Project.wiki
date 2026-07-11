### Prerequisites

* Install the v10 .NET SDK by downloading from Microsoft [.NET SDK Windows](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-10.0.301-windows-x64-installer) 

* Linux:
  * apt-get based distributions:  
    ```sudo apt-get install -y dotnet-sdk-10.0```

  * dnf-based distributions:  
    ```sudo dnf install dotnet-sdk-10.0```

### Download Application
* Download the latest release (as .zip archive) from [https://github.com/aznedy/CS690-Final_Project/releases](https://github.com/aznedy/CS690-Final_Project/releases)

## Set up filesystem

* Windows Only
  * Unblock the downloaded zip archive. Navigate to the download location, right-click on the file, select Properties, check the Unblock checkbox at the bottom of the screen.  
_This ensures that Windows does not block the program from creating its backing store (.txt file)_  

<img width="403" height="518" alt="ParkingGarageManagementUnblock" src="https://github.com/user-attachments/assets/c9294b27-72b6-455e-8632-529da03e57b5" />

* Extract the archive using GUI or CLI

### Run the application  
* Open the CLI, cd into the downloaded folder directory
* Launch the application with the command:  
  * ```dotnet ParkingGarage.dll```



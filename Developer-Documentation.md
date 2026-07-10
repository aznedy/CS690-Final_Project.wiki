## SDK

* Install the v10 .NET SDK by downloading from Microsoft [.NET SDK Windows](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-10.0.301-windows-x64-installer) 

* Linux:
  * apt-get based distributions:  
    ```sudo apt-get install -y dotnet-sdk-10.0```

  * dnf-based distributions:  
    ```sudo dnf install dotnet-sdk-10.0```

## GIT

* Install Git from the official page [Windows](https://git-scm.com/install/windows)

* Linux
  * apt-get based distributions:  
    ```sudo apt-get install -y git```

  * dnf-based distributions:  
    ```sudo dnf install -y git```


## Clone the repository to your local environment
* Run the following command to clone
  * ```git clone https://github.com/aznedy/CS690-Final_Project```

## Testing
* change directory to the project folder, then run the test command  
  ```cd ParkingGarage```  
  ```dotnet test```

## Running the application
* change directory to the project folder, run the application  
  ```cd ParkingGarageManagement\ParkingGarage```  
  ```dotnet run```

## Development
The repository is protected, so please reach out via github if you wish to collaborate. Feel free to fork the code if it is interesting to you. 

## Making a release
* Using the VSCode CLI, ensure your working directory is the solution folder
  * run the command  
    ```dotnet publish```

  * change directory to ParkingGarageManagement\ParkingGarage\bin\Release\net10.0  
    ```zip -r ParkingGarageManagement.zip *``` to create the archive.

* Create a new release in Github with the proper versioning and check-in notes  
K THX, bye
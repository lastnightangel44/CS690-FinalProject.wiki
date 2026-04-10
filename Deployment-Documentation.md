## Overview
This document explains how to download, build, and run the The Pet Care Management System (PCMS).

The application is a console-based C# program built using .NET 10 and hosted in a GitHub repository.

PCMS can be run by building from source or by running a published executable.

Project repository: https://github.com/lastnightangel44/CS690-FinalProject.git

## Prerequisits
#### .NET SDK
This application requires .NET SDK 10. It can be downloaded from the official Microsoft website.
> https://learn.microsoft.com/en-us/dotnet/core/install/

To verify version or installation run
```
dotnet --version
```
If the installation is successful, the installed version number will be displayed.

## Run from Source Code
1.  Close the repository
```
git clone https://github.com/lastnightangel44/CS690-FinalProject.git
```
2.  Navigate to project folder
```
cd CS690-FinalProject/PetCareManagementSystem/PetCareManagement
```
3.  Restore Dependencies
```
dotnet restore
```
4.  Build the application
```
dotnet build
```
5.  Run the application
```
dotnet run
```

## Run from executable (Windows Machines Only)
1.  Download zip from: https://github.com/lastnightangel44/CS690-FinalProject/releases/tag/v1.0.0
2.  Extract CS690-FinalProject-1.0.0.zip
3.  Navigate CS690-FinalProject-1.0.0/PetCareManagementSystem
4.  Extract PCMS_executable.zip
5.  Navigate PCMS_executable/publish/windows
6.  Double click on PetCareManagement.exe to run

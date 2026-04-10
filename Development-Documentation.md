# Project Overview
Pet Care Management System is a .NET console application written in C#. 
It follows a layered architecture with a clear separation between models, services, data access, and UI. 
All data is persisted to local plain-text files using a pipe-delimited format.

# Repository Structure
```
PetCareManagementSystem/
├── PetCareManagementSystem.sln
│
├── PetCareManagementSystem/
│   ├── PetCareManagementSystem.csproj
│   ├── Program.cs
│   │
│   ├── Models/
│   │   ├── Appointment.cs
│   │   ├── Pet.cs
│   │   ├── Supply.cs
│   │   ├── User.cs
│   │   └── Vaccination.cs
│   │
│   ├── Data/
│   │   ├── FilePaths.cs
│   │   ├── FileStorageService.cs
│   │   └── Store/              ← runtime data files live here
│   │       ├── users.txt
│   │       ├── pets.txt
│   │       ├── appointments.txt
│   │       ├── supplies.txt
│   │       └── vaccinations.txt
│   │
│   ├── Services/
│   │   ├── AppointmentService.cs
│   │   ├── PetService.cs
│   │   ├── SupplyService.cs
│   │   ├── UserService.cs
│   │   └── VaccinationService.cs
│   │
│   └── UI/
│       └── ConsoleMenu.cs
│
└── PetCareManagementSystem.Tests/
    ├── PetCareManagementSystem.Tests.csproj
    └── PetCareManagementSystem.Tests.cs
```

# Architecture
## Layer Overview

| Layer | Responsibility |
| -------- | -------- |
| Models   | Plain data classes with no business logic. One class per domain entity.   |
| Data   | FileStorageService handles all file I/O. FilePaths centralizes file path constants.   |
| Services  | One service per entity. Each service owns parsing and serialization for its record type.   |
| UI  | ConsoleMenu drives all user interaction. It calls service methods.   |

## Data Flow
Every user action follows the same path:
1.  ConsoleMenu collects inputs from the user.
2.  ConsoleMenu calls the relevant Service method.
3.  The Service serializes the model to a pipe-delimited string and calls FileStorageService.Save(), or calls FileStorageService.Load() and parses lines into model objects.
4.  FileStorageService reads from or writes to the appropriate .txt file.

# Models
## Appointment
| Property | Type & Notes |
| -------- | -------- |
| PetID  | string — foreign key to Pet.Id   |
| AppointmentType  | string — e.g., "Vet" or "Grooming"   |
| Date  | DateTime — the scheduled date and time   |
| Location  | string — where the appointment takes place   |

## Pet
| Property | Type & Notes |
| -------- | -------- |
| Id | string — GUID generated at creation   |
| UserId | string — foreign key to User.Id   |
| Name | string   |
| Species | string — e.g., "Dog", "Cat"  |
|Breed  | string  |
|Age  | int — age in years  |

## Supply
| Property | Type & Notes |
| -------- | -------- |
| Name  | string   |
| PurchasDate  | DateTime - set to DateTime.Now at creation   |
| DurationDays  | int - how many days the supply lasts   |


## User
| Property | Type & Notes |
| -------- | -------- |
| Id  | string - GUID generated at creating   |
| Name  | string   |

## Vaccination
| Property | Type & Notes |
| -------- | -------- |
| PetID  | string — foreign key to Pet.Id   |
| PetName  | string — display-only, populated at read time   |
| VaccinationName  | string   |
| DateGiven  | DateTime — set to DateTime.Now at creation   |
| NextDueDate  | DateTime  |

# Services
## FileStorageService
| Method | Description |
| -------- | -------- |
| Save(path, data)  | Appends a line to the file, creating it if it doesn't exist.   |
| Load(path)  | Returns all lines as List<string>. Creates the file if missing   |
| Overwrite(path, lines)  | Replaces the file's entire content with the provided lines.   |
| DeleteLine(path, condition)  | Removes all lines matching the predicate and overwrites.   |
| UpdateLine(path, condition, newLine)  | Replaces the first matching line and overwrites.  |

## Storage Format
Each entity uses pipe (|) as a field delimiter. 
| File | Format |
| -------- | -------- |
| users.txt  | Id|Name  |
| pets.txt  | Id|UserId|Name|Species|Breed|Age   |
| appointments.txt  | PetId|AppointmentType|Date|Location   |
| supplies.txt  | Name|PurchaseDate|DurationDays   |
| vaccinations.txt  | PetId|VaccineName|DateGiven|NextDueDate  |

# Setting up a Development Enviroment
## Prerequisits
* .NET
* Git
* Any C# IDE: Visual Studio, JetBrains, etc

## Clone and Run
```
git clone https://github.com/lastnightangel44/CS690-FinalProject.git
cd PetCareManagementSystem
dotnet run
```

## Running Test
```
# From the solution root
dotnet test
```


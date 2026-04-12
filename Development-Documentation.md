# Project Overview
Pet Care Management System is a .NET console application written in C#. 
It follows a layered architecture with a clear separation between models, services, data access, and UI. 
All data is persisted to local plain-text files using a pipe-delimited format.

# Repository Structure
```
PetCareManagementSystem/
├── PetCareManagementSystem.sln
│
├── PetCareManagement/
│   ├── PetCareManagement.csproj
│   ├── Program.cs
│   │
│   ├── Models/
│   │   ├── Appointment.cs
│   │   ├── Medication.cs
│   │   ├── Pet.cs
│   │   ├── Supply.cs
│   │   ├── User.cs
│   │   └── Vaccination.cs
│   │
│   ├── Data/
│   │   ├── FilePaths.cs
│   │   └── FileStorageService.cs
│   │
│   ├── Services/
│   │   ├── AppointmentService.cs
│   │   ├── MedicationService.cs
│   │   ├── PetService.cs
│   │   ├── SupplyService.cs
│   │   ├── UserService.cs
│   │   └── VaccinationService.cs
│   │
│   └── UI/
│       └── ConsoleMenu.cs
│
└── PetCareManagement.Tests/
    ├── PetCareManagement.Tests.csproj
    ├── TestHelper.cs
    ├── FileStorageServiceTests.cs
    ├── AppointmentServiceTests.cs
    ├── MedicationServiceTests.cs
    ├── PetServiceTests.cs
    ├── SupplyServiceTests.cs
    ├── UserServiceTests.cs
    └── VaccinationServiceTests.cs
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

## Medication
| Property | Type & Notes |
| -------- | -------- |
| ID  | string — GUID generated at creation  |
| PetID  | string — foreign key to Pet.Id   |
| Name  | string — medication or treatment name   |
| Dosage  | string — e.g., 5mg, 1 tablet   |
| Frequency  | string — e.g., Once daily, Every 8 hours  |
| AdministrationTime | TimeSpan? — nullable time of day for the dose (e.g., 08:00). Null if no specific time.  |
| StartDate| DateTime — set to DateTime.Today at creation  |
| EndDate| DateTime? — nullable, null means ongoing  |
| Notes| string — optional additional instructions  |
| IsActive| bool (computed) — true if EndDate is null or has not passed  |
| NextDoseDisplay| string (computed) — human-readable string showing when the next dose is due  |

# Services
## FileStorageService
| Method | Description |
| -------- | -------- |
| Save | Appends a line to the file, creating it if it doesn't exist.   |
| Load  | Returns all lines as List<string>. Creates the file if missing   |
| Overwrite  | Replaces the file's entire content with the provided lines.   |
| DeleteLine  | Removes all lines matching the predicate and overwrites.   |
| UpdateLine  | Replaces the first matching line and overwrites.  |

## UserService
| Method | Description |
| -------- | -------- |
| CreateUser  | Generates a new GUID, saves a new user record to users.txt.  |
| GetUsers  | Loads and returns all user records from users.txt.   |
| UpdateUser  | Finds the record matching updatedUser.Id and overwrites it with the new name.   |
| DeleteUser  | Removes the user record matching the given Id. Does not cascade-delete associated pets or other records.   |

## PetService
| Method | Description |
| -------- | -------- |
| AddPet  | Saves a new pet record to pets.txt. The Id and UserId must be set on the Pet object before calling.  |
| GetPetsByUser  | Returns all pet records where UserId matches the given userId.   |
| UpdatePet  | Finds the record matching updatedPet.Id and overwrites all fields with the new values.   |
| DeletePet | Removes the pet record matching the given Id. |

## AppointmentService
| Method | Description |
| -------- | -------- |
| AddAppointment  | Saves a new appointment record to appointments.txt.  |
| GetAppointments  | Returns all appointments for the specified pet.   |
| GetAllAppointments  | Returns every appointment across all pets. Used by the UI for numbered selection lists.  |
| UpdateAppointment  | Finds the record matching the original and replaces it with the updated values.   |
| DeleteAppointment  | Removes the appointment record that exactly matches all four fields of the given appointment. |

## SupplyService
| Method | Description |
| -------- | -------- |
| AddSupply  | Saves a new supply record to supplies.txt. PurchaseDate should be set to DateTime.Now before calling.  |
| GetSupplies | Loads and returns all supply records.   |
| UpdateSupply  | Finds the record matching the original and replaces it with the updated values.  |
| DeleteSupply  | Removes the supply record that exactly matches all three fields of the given supply.   |
| GetDaysRemaining  | Returns the number of whole days until the supply is depleted. Returns a negative value if already expired. |
| GetLowSupplies  | Returns all supplies with 3 or fewer days remaining. Threshold is defined by the LowSupplyThresholdDays constant. |

## VaccinationService
| Method | Description |
| -------- | -------- |
| AddVaccination  | Saves a new vaccination record to vaccinations.txt. DateGiven should be set to DateTime.Now before calling.  |
| GetVaccinations | Returns all vaccination records for the specified pet.   |
| GetAllVaccinations  | Returns every vaccination across all pets. Used by the UI for numbered selection lists. |
| UpdateVaccination  | Finds the record matching the original and replaces it with the updated values.  |
| DeleteVaccination  | Removes the vaccination record that exactly matches all four fields of the given vaccination.   |
| GetDueVaccination  | Returns all vaccinations where NextDueDate is today or in the past. Used by the dashboard. |

## MedicationService
| Method | Description |
| -------- | -------- |
| AddMedication  | Generates a GUID if Id is not set, then calls Serialize and saves the record to medications.txt.  |
| GetMedications | Returns all medication records for the specified pet, including inactive ones.   |
| GetActiveMedications  | Returns only medications where IsActive is true — EndDate is null or has not yet passed. |
| GetAllMedications  | Returns every medication record across all pets. Used by the UI for numbered selection lists. |
| UpdateMedication | Finds the record matching the original and replaces it with the updated values.  |
| DeleteMedication  | Removes the medication record matching the given Id.   |
| Serialize  | Converts a Medication object to a pipe-delimited string in v4.0 format. Called by AddMedication and UpdateMedication. |
| ParseMedication  | Converts a pipe-delimited string array to a Medication object. Supports both 8-field (v3.0) and 9-field (v4.0) formats. |


# Storage Format
Each entity uses pipe (|) as a field delimiter. 
| File | Format |
| -------- | -------- |
| users.txt  | Id|Name  |
| pets.txt  | Id|UserId|Name|Species|Breed|Age   |
| appointments.txt  | PetId|AppointmentType|Date|Location   |
| supplies.txt  | Name|PurchaseDate|DurationDays   |
| vaccinations.txt  | PetId|VaccineName|DateGiven|NextDueDate  |
| medications.txt  | Id|PetId|Name|Dosage|Frequency|StartDate|EndDate|Notes  |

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

# Future Advancements
* Create a Menu Layer to unencumber the ConsoleMenu.cs
* Reformat other Models to more closely resemble Medication.cs
* Integrate Spectre.Console



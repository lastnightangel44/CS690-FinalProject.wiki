# Pet Care Management System 

A console-based C# .NET application designed to help pet owners manage the day to day care of their pets, such as appointments, vaccinations and supplies.

Version 2.0 adds full edit and delete support.

## Running the Application 
1. Clone the Repository:

&emsp; > git clone https://github.com/lastnightangel44/CS690-FinalProject.git

2. Navigate to Project Folder:

&emsp; > cd PetCareManagementSystem

3. Run the application

&emsp; > dotnet run

## Getting Started
### Creating Your First User Profile
Every time you run the application you will be greeted by the startup screen:
```
==== Pet Care System ====
1 Select User
2 Create User
0 Exit
```
Enter 2 to create a new profile. Enter your name when prompted. Your profile will be saved automatically and will appear in the Select User list during future application launches.

### Selecting a User
If you have already created a user profile, enter 1 at the startup screen. A numbered list of all register users will appear. Enter the number by your name and press enter.

## The Dashboard
After selecting a user, the dashboard is displayed. It gives you a summary of the 4 areas:
* Pets - all registered pets under your profile
* Upcoming appointments - any scheduled grooming or vet visits in the future
* Low supplies - supply items with 3 or fewer days remaing
* Vaccinations Due - vaccinations whos due date has passed or is today

## Main Menu
| Option  | Description  |
| -------- | -------- |
| Manage Pets  | Add, view, edit, or delete pets  |
| Manage Appointments  | Schedule, view, edit, or delete appointments  |
| Manage Supplies  | Add, view, edit, or delete supply items  |
| Manage Vaccinations  | Record, view, edit, or delete vaccinations  |
| Manage Users  | View, rename, or delete user profiles  |
| Exit  | Exit the application  |

## Managing Pets
From the main menu, enter 1.

### Adding a Pet
Enter 1 to add a pet. Fill in the following details when prompted:
| Field  | Description  |
| -------- | -------- |
| Pet Name  | Your pet's name (e.g., Marci)  |
| Species  | Type of animal (e.g., Dog, Cat, Rabbit)   |
| Breed  | Specific breed (e.g., Labrador, Persian)   |
| Age  | Age in whole years   |

### Viewing Your Pets
Enter 2 to see all pets registered to you. Each entry shows the pets name, species, and age. Press any key to return to the Main Menu.

## Scheduling Appointments
From the Main Menu, enter 2. You will first be asked to choose which of your pets the appointment is for. Then enter the following details:
| Field | Description |
| -------- | -------- |
| Appointment Type  | The kind of visit — e.g., Vet or Grooming  |
| Date  | The appointment date in yyyy-mm-dd format (e.g., 2025-09-15)   |

Once saved, the appointment will appear on your dashboard under Upcoming Appointments as long as the date has not passed.

## Tracking Supplies
From the Main Menu, enter 3.

### Adding a Supply
Enter 1, then enter the following details:
| Field | Description |
| -------- | -------- |
| Supply Name  | What the item is (e.g., Dog Food, Flea Treatment)  |
| Duration (days)  | How many days the supply is expected to last   |
The purchase date is recorded automatically as today

### Viewing Supplies
Enter 2 to view supplies. The number of days left is shown next to each item. Supplies that have expired will have a negative number

## Managing Vaccinations
From the Main Menu, enter 4.

### Recording a Vaccination
Enter 1, select the pet, then enter the following details:
| Field | Description |
| -------- | -------- |
| Vaccine Name  | The name of the vaccine (e.g., Rabies, Bordetella)  |
| Next Due Date  | When the next dose is needed, in yyyy-mm-dd format   |
The date the vaccine was given is recorded automatically as today.

### Viewing Vaccinations
Enter 2 to view all vaccinations.

## Exiting the Application
From the Main Menu, enter 0. All data is saved automatically

## Data Storage
The application stores all data in plain text files in the same folder as the executable:
| Field | Description |
| -------- | -------- |
| users.txt  | User profiles  |
| pets.txt  | Pet records   |
| appointments.txt  | Scheduled Appointments  |
| supplies.txt | Supply items and durations   |
| vaccinations.txt  | Vaccination History and due dates   |
Do not edit these files manually. This may cause the application to behave unexpectedly.



## Future Features
* Data Management
  * edit and delete records of all types
* Appointments
  * Configurable advance notice
* Supplies
  * Configurable low-supply threshold
  * View supplies by pet
* Security
  * Pin or Password per user profile
* GUI improvements
  * Spectre.Console integration
* Storage
  * JSON

# Pet Care Management System 

A console-based C# .NET application designed to help pet owners manage the day to day care of their pets, such as appointments, vaccinations and supplies.

Version 3.0 adds a medication feature.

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
* Active Medications — current medications showing dosage, frequency, and exactly when the next dose is due

## Main Menu
| Option  | Description  |
| -------- | -------- |
| Manage Pets  | Add, view, edit, or delete pets  |
| Manage Appointments  | Schedule, view, edit, or delete appointments  |
| Manage Supplies  | Add, view, edit, or delete supply items  |
| Manage Vaccinations  | Record, view, edit, or delete vaccinations  |
| Manage Medications| Record, view, edit, or delete medications and treatments  |
| Manage Users  | View, rename, or delete user profiles  |
| Exit  | Exit the application  |

## Managing Pets
From the main menu, enter 1.
| Option  | Description  |
| -------- | -------- |
| Add Pets  | Register a new pet under your profile  |
| List Pets  | View all your pets with species and age  |
| Edit Pets | Update any field on an existing pet  |
| Delete Pet  | Permanently remove a pet record  |

### Adding a Pet
Enter 1 to add a pet. Fill in the following details when prompted:
| Field  | Description  |
| -------- | -------- |
| Pet Name  | Your pet's name (e.g., Marci)  |
| Species  | Type of animal (e.g., Dog, Cat, Rabbit)   |
| Breed  | Specific breed (e.g., Labrador, Persian)   |
| Age  | Age in whole years   |

### Listing Your Pets
Enter 2 to see all pets registered to you. Each entry shows the pets name, species, and age. Press any key to return to the Main Menu.

### Editing a Pet
Enter 3 to edit a pet, then select the pet you wish to edit from the numbered list, then update each field. Press Enter on any field to keep its current value - only fields you type in will be changed.

### Deleting a Pet
Enter 4, the select the pet you wish to delete from the numbered list. Note that any appointments or vaccinations linked to the deleted pet will remain.

## Managing Appointments
From the Main Menu, enter 2. 
| Option  | Description  |
| -------- | -------- |
| Schedule Appointment  | Book a new appointment for a pet  |
| View All Appointments  | List every appointment across all pets  |
| Edit Appointment  | Change the type, date, or location of an appointment  |
| Delete Appointment  | Remove a scheduled appointment  |

### Schedule an Appointment
You will first be asked to choose which of your pets the appointment is for. Then enter the following details:
| Field | Description |
| -------- | -------- |
| Appointment Type  | The kind of visit — e.g., Vet or Grooming  |
| Date  | The appointment date in yyyy-mm-dd format (e.g., 2025-09-15)   |
Once saved, the appointment will appear on your dashboard under Upcoming Appointments as long as the date has not passed.

### Viewing Your Appointments
Enter 2 to see all appointments across all pets registered to you. Press any key to return to the Main Menu.

### Editing an Appointment
Enter 3 to edit an appointment, then select the appointment you wish to edit from the numbered list, then update each field. Press Enter on any field to keep its current value - only fields you type in will be changed.

### Deleting a Pet
Enter 4, the select the appointment you wish to delete from the numbered list.

## Managing Supplies
From the Main Menu, enter 3.
| Option  | Description  |
| -------- | -------- |
| Add Supply  | Record a new supply item and how long it lasts  |
| View All Supplies  | See every supply with days remaining |
| View Low Supplies  | Show only items with 7 or fewer days left  |
| Edit Supply  | Rename an item, change its duration, or reset its purchase date  |
| Delete Supply  | Remove a supply record  |

### Adding a Supply
Enter 1, then enter the following details:
| Field | Description |
| -------- | -------- |
| Supply Name  | What the item is (e.g., Dog Food, Flea Treatment)  |
| Duration (days)  | How many days the supply is expected to last   |
The purchase date is recorded automatically as today

### Viewing All Supplies
Enter 2 to view supplies. The number of days left is shown next to each item. Supplies that have expired will have a negative number

### Viewing Low Supplies
Enter 3 to view low supplies. Tis will show the supplies that will not last a week. Supplies that have expired will have a negative number

### Editing a Supply
Enter 4 to edit a supply, then select the supply you wish to edit from the numbered list, then update each field. Press Enter on any field to keep its current value - only fields you type in will be changed.

### Deleting a Pet
Enter 5, the select the appointment you wish to delete from the numbered list.

## Managing Vaccinations
From the Main Menu, enter 4.
| Option  | Description  |
| -------- | -------- |
| Add Vaccination  | Record a vaccine given to a pet  |
| View All Vaccinations  | List every vaccination across all pets |
| View Due Vaccinations  | Show only overdue or due-today vaccines  |
| Edit Vaccination  | Update the vaccine name or next due date  |
| Delete Vaccination  | Remove a Vaccination  record  |

### Adding a Vaccination
Enter 1, select the pet, then enter the following details:
| Field | Description |
| -------- | -------- |
| Vaccine Name  | The name of the vaccine (e.g., Rabies, Bordetella)  |
| Next Due Date  | When the next dose is needed, in yyyy-mm-dd format   |
The date the vaccine was given is recorded automatically as today.

### Viewing Vaccinations
Enter 2 to view all vaccinations.

### Viewing Vaccinations
Enter 3 to view all due or over due vaccinations.

### Editing a Vaccination
Enter 4 to edit a vaccination, then select the vaccination you wish to edit from the numbered list, then update each field. Press Enter on any field to keep its current value - only fields you type in will be changed.

### Deleting a Vaccination
Enter 5, the select the vaccination you wish to delete from the numbered list.

## Managing Medications & Treatments
From the Main Menu, enter 5.
| Option  | Description  |
| -------- | -------- |
| Add Medication | Record a new medication or treatment for a pet  |
| View All Medications | List every medication record including completed courses |
| View All Active Medications  | Show only current medications with their next dose time  |
| Edit Medication  | Update any field on an existing medication record  |
| Delete Medication  | Permanently remove a medication record  |

### Adding a Medications 
Enter 1, select the pet, then enter the following details:
| Field | Description |
| -------- | -------- |
| Name  | The medication or treatment name (e.g., Antibiotics, Flea Treatment)  |
| Dosage  | The amount prescribed (e.g., 5mg, 1 tablet, 2 pumps)   |
| Frequency  | How often it is given (e.g., Once daily, Every 8 hours, Weekly)  |
| Administration Time  | The time of day to give the dose in HH:mm format (e.g., 08:00, 18:30). Press Enter to skip if no specific time is needed.   |
| End Date  | When the course ends in yyyy-mm-dd format. Press Enter to leave as ongoing.  |
| Notes  | Any additional instructions (e.g., Give with food). Press Enter to skip.   |
The start date is recorded automatically as today.

### Viewing All Medications 
Enter 2 to view all medications. This includes completed ones.

### Viewing Current Medications 
Enter 3 to view all medications. Shows only active medications with their next dose time.

### Editing a Medications 
Enter 4 to edit a vaccination, then select the medication you wish to edit from the numbered list, then update each field. Press Enter on any field to keep its current value - only fields you type in will be changed.

### Deleting a Medications 
Enter 5, the select the medication you wish to delete from the numbered list.

## Managing Users
From the Main Menu, enter 6.
| Option  | Description  |
| -------- | -------- |
| List Users  | Show all registered user profiles  |
| Edit Current User Name | Rename the currently logged-in profile |
| Delete a User  | Remove another user profile (cannot delete yourself)  |
You cannot delete the user profile you are currently logged in as. Switch to a different user first if you need to remove your current profile.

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
| medications.txt  | Medication and treatment records including administration times   |
Do not edit these files manually. This may cause the application to behave unexpectedly.

## Future Features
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

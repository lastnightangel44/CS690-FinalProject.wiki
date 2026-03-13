Welcome to the CS690-FinalProject wiki!

## Scenario
**A Day in the Life of Clara**

<ins>Morning</ins><br>
Clara pours food into her cat’s bowl and realizes it’s running low. “Didn’t I just buy this a couple of weeks ago?” she wonders. She tries to recall the last time she went to the pet store but can’t remember.

<ins>Late Morning</ins><br>
While brushing her dog, Max, Clara notices he’s due for a grooming appointment soon. She checks her calendar but realizes she forgot to schedule it. “I need a way to track these appointments better,” she thinks

<ins>Lunch</ins><br>
During lunch, Clara chats with her friend Sarah, who mentions her dog’s recent vet visit. “How do you keep track of Max’s vaccinations?” Sarah asks. Clara admits she struggles to remember which shots he’s had and when the next ones are due.

<ins>Afternoon</ins><br>
Later, Clara gets a reminder from her phone to give her cat her monthly flea treatment. She scrambles to find the medication in her pantry. “If I had an organized system for all of this, it would save so much stress,” she mutters.

<ins>Evening</ins><br>
At the end of the day, Clara reflects on how much she loves her pets but feels overwhelmed by the details of their care. “If I could track their appointments, supplies, and medical records, I’d feel so much more in control,” she resolves.

## Business Requirement
Develop a digital pet care management solution that enables pet owners to track, remind, and record all aspects of pet care in one central platform. 

## Use Cases & Functional Requirements
* UC1. Create and manage pet profiles
    * [FR1.](https://github.com/lastnightangel44/CS690-FinalProject/issues/1) The system shall allow users to create a pet profile by entering details such as pet name, species, breed, age, gender, birthday, and weight.
    * [FR2.](https://github.com/lastnightangel44/CS690-FinalProject/issues/2) The system shall allow users to edit or update existing pet profile information at any time.

* UC2. Track pet appointments and receive reminders
    * [FR3.](https://github.com/lastnightangel44/CS690-FinalProject/issues/3) The system shall allow users to track pet appointments by entering appointment type, date, time, and location.
    * [FR4.](https://github.com/lastnightangel44/CS690-FinalProject/issues/4) The system shall generate reminders and notifications prior to the scheduled appointment time.

* UC3. Track vaccinations and receive reminders
    * [FR5.](https://github.com/lastnightangel44/CS690-FinalProject/issues/5) The system shall allow users to record vaccination details including vaccine name, date administered, and next due date.
    * [FR6.](https://github.com/lastnightangel44/CS690-FinalProject/issues/6) The system shall notify users when a vaccination due date is approaching or overdue.

* UC4. Track pet supplies and receive refill reminders
    * [FR7.](https://github.com/lastnightangel44/CS690-FinalProject/issues/7) The system shall allow users to add and track pet supplies, including item name and estimated usage duration.
    * [FR8.](https://github.com/lastnightangel44/CS690-FinalProject/issues/8) The system shall notify users when a supply item is expected to run low or needs restocking.

* UC5. Track medication/treatment and receive reminders
    * [FR9.](https://github.com/lastnightangel44/CS690-FinalProject/issues/9) The system shall allow users to set recurring medication or treatment schedules for each pet.
    * [FR10.](https://github.com/lastnightangel44/CS690-FinalProject/issues/10) The system shall send reminders to users when it is time to administer the scheduled medication or treatment.

## Non-Functional Requirements
* [NFR1.](https://github.com/lastnightangel44/CS690-FinalProject/issues/11) The system shall provide a simple and intuitive user interface.
    * Justification: 
        * Users need to be able to start use the system with out any training and limited instructions. 
        * An easy to use interface also encourages regular use, eliminates user errors, and saves the user time.

## Constraints
* The UI will be console-based.
* The digital solution will use the latest dotnet version.

## Prototype
See initial sketches here: [Prototypes](https://github.com/lastnightangel44/CS690-FinalProject/wiki/Prototypes)

## Prioritization
### Use Cases
| Use Case ID | Use Case | Priority | Justification |
| --- | --- | --- | --- |
| UC1 | Create and manage pet profiles | HIGH | This the the base of which every other Use Case relies - it is core functionality. |
| UC2 | Track pet appointments and receive reminder | HIGH | Essential for pet care management. |
| UC3 | Track vaccinations and receive reminders | HIGH | Essential for pet care management. |
| UC4 | Track pet supplies and receive refill reminders | MED| Important for pet care management, but less critical then some other features. |
| UC5 | Track medication/treatment and receive reminders | HIGH | Essential for pet care management. |

### Functional Requirements
| Requirement ID | Requirement | Priority | Justification |
| --- | --- | --- | --- |
| [FR1](https://github.com/lastnightangel44/CS690-FinalProject/issues/1) | The system shall allow users to create a pet profile by entering details such as pet name, species, breed, age, gender, birthday, and weight. | HIGH | Core feature, it is required for all of the features to function. |
| [FR2](https://github.com/lastnightangel44/CS690-FinalProject/issues/2) | The system shall allow users to edit or update existing pet profile information at any time. | MEDIUM | System can function initially without, but important for maintaining accurate records. |
| [FR3](https://github.com/lastnightangel44/CS690-FinalProject/issues/3) | The system shall allow users to track pet appointments by entering appointment type, date, time, and location. | HIGH | Core feature that directly affects business requirement. |
| [FR4](https://github.com/lastnightangel44/CS690-FinalProject/issues/4) | The system shall generate reminders and notifications prior to the scheduled appointment time. | HIGH | Core feature that directly affects business requirement. |
| [FR5](https://github.com/lastnightangel44/CS690-FinalProject/issues/5) | The system shall allow users to record vaccination details including vaccine name, date administered, and next due date. | HIGH | Core feature that directly affects business requirement. |
| [FR6](https://github.com/lastnightangel44/CS690-FinalProject/issues/6) | The system shall notify users when a vaccination due date is approaching or overdue. | HIGH | Core feature that directly affects business requirement. |
| [FR7](https://github.com/lastnightangel44/CS690-FinalProject/issues/7) | The system shall allow users to add and track pet supplies, including item name and estimated usage duration. | MEDIUM| Feature that supports convenience  and planning but is not as critical to pet health. |
| [FR8](https://github.com/lastnightangel44/CS690-FinalProject/issues/8) | The system shall notify users when a supply item is expected to run low or needs restocking. | HIGH | Feature that supports convenience  and planning but is not as critical to pet health. |
| [FR9](https://github.com/lastnightangel44/CS690-FinalProject/issues/9) | The system shall allow users to set recurring medication or treatment schedules for each pet. | HIGH | Core feature that directly affects business requirement. |
| [FR10](https://github.com/lastnightangel44/CS690-FinalProject/issues/10) | The system shall send reminders to users when it is time to administer the scheduled medication or treatment. | HIGH | Core feature that directly affects business requirement. |

### Non-Functional Requirements
| Requirement ID | Requirement | Priority | Justification |
| --- | --- | --- | --- |
| [NFR1](https://github.com/lastnightangel44/CS690-FinalProject/issues/11) | The system shall provide a simple and intuitive user interface. | HIGH | If the system is not easy to use, the users will not use it. |

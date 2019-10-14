# UC1 Add Run
## Preconditions
A user is authenticated. Ex. [UC1 Authenticate User](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Login)
## Main scenario
 1. Starts when a user wants to add a run.
 2. System asks for distance, time, and description.
 3. User provides distance, time and description in correct format.
 4. System prints success message and displays the run in a table.

## Alternate Scenarios
* 3a. User provides distance, time and description in incorrect format.
   * 1. The system presents an error message.
   * 2. Step 2 in main scenario.
* 3b. User cancels the new run.
   * 1. The system presents a table with runs.

***

# UC2 Edit Run
## Preconditions
* A user is authenticated. Ex. [UC1 Authenticate User](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Login)
* A user has added a run UC1 Add Run
## Main scenario
 1. Starts when a user wants to edit a run.
 2. System asks for distance, time, and description with values from the edited run.
 3. User changes the distance, time and description in correct format.
 4. System prints success message and displays the edited run in a table.

## Alternate Scenarios
* 3a. User provides distance, time and description in incorrect format.
   * 1. The system presents an error message.
   * 2. Step 2 in main scenario.
* 3b. User wants to create a new run.
   * 1. Step 2 in UC1.
* 3c. User wants to edit another run.
   * 1. Step 2 in main scenario.

***

# UC3 Delete Run
## Preconditions
* A user is authenticated. Ex. [UC1 Authenticate User](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Login)
* A user has added a run UC1 Add Run
## Main scenario
 1. Starts when a user wants to delete a run.
 2. System presents a choice to delete run.
 3. User tells the system which run to delete.
 4. System prints a delete message and removes the run in the table.

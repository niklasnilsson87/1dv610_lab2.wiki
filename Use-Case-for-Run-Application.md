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



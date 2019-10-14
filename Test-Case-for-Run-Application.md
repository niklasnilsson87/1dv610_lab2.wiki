## Test Case 1 Navigate Page 

## Test Case 1.1: Login page

### Input:
 * [Test Case 1.7](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Test-Case-for-Login) from Test Case for Login.
 
### Output:
 * A text "Run Tracker" is shown.
 * A button "Create new run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * A text "No runs so far.." is shown.
 * Todays date and time is shown in correct format.

## Test case 1.2: Show create a new run.

### Input:
 * Test Case 1.1.
 * Press "Create new run" button.
 
### Output:
 * A fieldset is presented with text "Keep track of your runs - Enter a completed run".
 * A form for creating a run is shown.
 * A button/link with text "Cancel new run" is shown.

## Test case 1.3: Back to runs

### Input:
 * Test case 1.2.
 * Press "Cancel new run" button.
 
### Output:
 * Output from Test Case 1.1.

***
## Test Case 2 [UC1 for Run Application](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Run-Application) Add Run

## Test Case 2.1: Fail to add run without any entered fields

### Input:
 * Test case 1.2.
 * Make sure Distance is empty Time is "00:00:00" and Date is "åååå-mm-dd".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a distance in km." is shown.
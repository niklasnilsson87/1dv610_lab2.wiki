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
 * A form for creating a run is shown with empty "Distance" value, "Time" is "00:00:00" and "Date" is "åååå-mm-dd".
 * A button/link with text "Cancel new run" is shown.
 * A button with text "Add Run" is shown. 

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
 * Distance is empty, Time is "00:00:00" and Date is "åååå-mm-dd".

## Test Case 2.2: Fail to add run without Time and Distance

### Input:
 * Test case 1.2.
 * Make sure Distance is empty Time is empty and Date is "åååå-mm-dd".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You can not submit an empty run." is shown.
 * Distance is empty, Time is "00:00:00" and Date is "åååå-mm-dd".

## Test Case 2.3: Fail to add run without date

### Input:
 * Test case 1.2.
 * Enter a Distance "10", leave Time as "00:00:00" and Date is "åååå-mm-dd".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a date." is shown.
 * "10" is filled in as Distance, Time is "00:00:00" and Date is "åååå-mm-dd".

## Test Case 2.4: Fail to add run with letter in Distance input

### Input:
 * Test case 1.2.
 * Enter a Distance "a", leave Time as "00:00:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a numeric value." is shown.
 * "a" is filled in as Distance, Time is "00:00:00" and Date is "2019-01-01".

## Test Case 2.5: Fail to add run with letter in the first value of Time input

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "AA:00:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a numeric value." is shown.
 * "10" is filled in as Distance, Time is "AA:00:00" and Date is "2019-01-01".

## Test Case 2.6: Fail to add run with letter in the second value of Time input

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "00:AA:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a numeric value." is shown.
 * "10" is filled in as Distance, Time is "00:AA:00" and Date is "2019-01-01".

## Test Case 2.7: Fail to add run with letter in the third value of Time input

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "00:00:AA" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "You must enter a numeric value." is shown.
 * "10" is filled in as Distance, Time is "00:00:AA" and Date is "2019-01-01".

## Test Case 2.8: Fail to add run with incorrect format in Time input

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "10:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "Time is not in correct format" is shown.
 * "10" is filled in as Distance, Time is "10:00" and Date is "2019-01-01".

## Test Case 2.9: Fail to add run with a word in Time input

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "hello" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "Time is not in correct format" is shown.
 * "10" is filled in as Distance, Time is "hello" and Date is "2019-01-01".

## Test Case 2.10: Fail to add run with not allowed characters

### Input:
 * Test case 1.2.
 * Enter a Distance "<script>10</script>", enter Time as "<script>00:00:00</script>" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from Test Case 1.2.
 * Feedback "Input contains invalid characters." is shown.
 * "10" is filled in as Distance, Time is "00:00:00" and Date is "2019-01-01".

## Test Case 2.11: Successfully add a new run

### Input:
 * Test case 1.2.
 * Enter a Distance "10", enter Time as "01:00:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * A button "Create new run" is shown.
 * Feedback "Successfully added a run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * A row with your run is presented with "Distance" value of "10 km", "Time" value of "01:00:00", "Pace" value of "6:00 min/km", "Date" value of "2019-01-01" and "Actions" has value of two buttons "Delete", "Edit".

## Test Case 2.12: Successfully add a new run with comma (" , ") in Distance

### Input:
 * Test case 1.2.
 * Enter a Distance "42,2", enter Time as "04:00:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * A button "Create new run" is shown.
 * Feedback "Successfully added a run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * A row with your run is presented with "Distance" value of "42.2 km", "Time" value of "04:00:00", "Pace" value of "5:41 min/km", "Date" value of "2019-01-01" and "Actions" has value of two buttons "Delete", "Edit".

## Test Case 2.13: Successfully add a new run with period (" . ") in Distance

### Input:
 * Test case 1.2.
 * Enter a Distance "42.2", enter Time as "04:00:00" and enter Date as "2019-01-01".
 * Press "Add Run".

### Output:
 * Output from test case 2.12.

## Test Case 2.13: Make sure the runs is saved

### Input:
 * Test case 2.11
 * Test case 2.12
 * Press "logout"
 * [Test Case 1.7](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Test-Case-for-Login) from Test Case for Login.

### Output:
 * A text "Run Tracker" is shown.
 * A button "Create new run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * Two rows with created runs is shown.

***
## Test Case 3 [UC2 for Run Application](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Run-Application) Edit Run

## Test Case 3.1: Show edit view

### Input:
 * Test case 2.11.
 * Press "Edit" button.

### Output:
 * A button "Create new run" is shown.
 * A fieldset is presented with text "Edit the current Run".
 * A form is generated with "Distance" value of "10", "Time" value of "01:00:00", "Date" value of "2019-01-01"
 * A button with text "Update Run" is shown.
 * A table of runs is presented.

## Test Case 3.2: Fail to edit run without any entered fields

### Input:
 * Test case 3.1.
 * Make sure Distance is empty Time is empty and Date is "2019-01-01".
 * Press "Update Run" button.

### Output:
 * Output 3.1
 * Feedback "You must enter a distance in km." is shown.

## Test Case 3.3: Fail to edit run with letter in Distance input

### Input:
 * Test case 3.1.
 * Enter a Distance "a", leave Time as "01:00:00" and Date as "2019-01-01".
 * Press "Update Run" button.

### Output:
 * Output 3.1
 * Feedback "You must enter a numeric value." is shown.

## Test Case 3.4: Fail to edit run with letter in Time input

### Input:
 * Test case 3.1.
 * Leave Distance as "10", Enter Time as "01:BB:00" and Date as "2019-01-01".
 * Press "Update Run" button.

### Output:
 * Output 3.1
 * Feedback "You must enter a numeric value." is shown.

## Test Case 3.5: Fail to edit run with incorrect format in Time input

### Input:
 * Test case 3.1.
 * Leave Distance as "10", Enter Time as "1234" and Date as "2019-01-01".
 * Press "Update Run" button.

### Output:
 * Output 3.1
 * Feedback "Time is not in correct format" is shown.

## Test Case 3.6: Create a new run from edit view

### Input:
 * Test case 3.1.
 * Press "Create new run" button.

### Output:
 * Output from Test Case 1.2.

## Test Case 3.7: Successfully edit run 

### Input:
 * Test case 3.1.
 * Enter Distance as "42", Enter Time as "04:00:00" and Date as "2019-11-15".
 * Press "Update Run" button.

### Output:
 * A button "Create new run" is shown.
 * Feedback "Successfully updated a run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * A row with your run is presented with "Distance" value of "42 km", "Time" value of "04:00:00", "Pace" value of "5:42 min/km", "Date" value of "2019-11-15" and "Actions" has value of two buttons "Delete", "Edit".
  
***  

## Test Case 4 [UC3 for Run Application](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Use-Case-for-Run-Application) Delete Run

## Test Case 4.1: Successfully delete run 

### Input:
 * Test case 2.11.
 * Test case 2.12.
 * Press "Delete" button on the first row.

## Output:
 * A button "Create new run" is shown.
 * Feedback "Successfully deleted run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * One row with your run is presented with "Distance" value of "10 km", "Time" value of "01:00:00", "Pace" value of "6:00 min/km", "Date" value of "2019-01-01" and "Actions" has value of two buttons "Delete", "Edit".

## Test Case 4.2: Make sure run is deleted 

### Input:
 * Test case 4.1.
 * Press "logout".
 * [Test Case 1.7](https://github.com/niklasnilsson87/1dv610_lab2/wiki/Test-Case-for-Login) from Test Case for Login.

## Output:
 * A button "Create new run" is shown.
 * A table header with text "Distance", "Time", "Pace", "Date", "Actions" is shown.
 * One row with your run is presented with "Distance" value of "10 km", "Time" value of "01:00:00", "Pace" value of "6:00 min/km", "Date" value of "2019-01-01" and "Actions" has value of two buttons "Delete", "Edit".

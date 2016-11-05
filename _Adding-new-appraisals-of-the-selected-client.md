**Functional requirement**: A user shall be able to add new appraisals of the selected client to the Client Appraisal history view. [[issue](https://github.com/health-reporter/health-reporter/issues/48)]

**Precondition**: User has selected a client from the Clients table. The Client Appraisal History view has opened. The user has clicked on the „New appraisal“ button.

**Primary Actor**: System user

**Main Success Scenario**:  
1) User clicks on the „New appraisal“ button. A new screen opens, where there are:
* a field for entering a name of an appraiser
* a calendar to choose a date of an appraisal from

Both inputs are required.  
2) User inserts the necessary data.  
3) User clicks the „Next“ button. A new screen opens, where there are:
* checkboxes to choose tests from, all tests grouped into their categories
* a list to choose a preset from. If a preset is selected, the „Delete preset“ button (trash bin icon) and the „Add new preset“ (plus icon) are shown

Required is at least one selected test or a preset.  
4) User chooses the necessary tests and/or presets.  
5) User clicks the „Create“ button.  
6) A new appraisal with the selected tests and/or presets has been created. The user is taken back to the Client Appraisal History view, where the column with the newly selected tests is added. All cells in the newly added column are empty and awaiting the user's input.  
7) The user enters his/her measurements in the appropriate cells.  
8) The program automatically saves every change as the user types.

**Extensions**:  
A1) User does not enter an appraiser's name and/or a date of an appraisal.  
A2) User presses the „Next“ button.  
A3) The system notifies the user that both fields must be entered. Next go on with 2).  
B1) User does not choose any tests nor presets.  
B2) User clicks „Create“.  
B3) The system notifies the user that at least one test or preset must be selected. Next go on with 4).  
C1) When on the New Appraisal view: Step 1, the user changes his/her mind and doesn’t want to create a new appraisal anymore.  
C2) User presses the „Back“ button.  
D1) When on the New Appraisal view: Step 2, the user decides to change a name of an appraiser and/or a date of the appraisal.  
D2) User presses the „Back“ button. Next go on with 2).

**Related mockups**:

[[images/appraisalHistory.png]]

_Picture 1 - Client Appraisal History view_

[[images/NewAppraisalStep1View.png]]

_Picture 2 - New Appraisal view: Step 1_

[[images/NewAppraisalStep2View.png]]

_Picture 3 - New Appraisal view: Step 2_
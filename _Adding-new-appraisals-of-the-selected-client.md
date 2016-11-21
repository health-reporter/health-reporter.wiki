**Functional requirement**: A user shall be able to add new appraisals of the selected client to the Client Appraisal history view. [[issue](https://github.com/health-reporter/health-reporter/issues/48)]

**Precondition**: User has selected a client from the Clients table. The Client Appraisal History view has opened. The user has clicked on the „New appraisal“ button.

**Primary Actor**: System user

**Main Success Scenario**:  
1) User clicks on the „New appraisal“ button. A new screen opens, where there are:
* a field for entering a name of an appraiser
* a calendar to choose a date of an appraisal from

Both inputs are required.  
2) User inserts the necessary data.  
3) User clicks the „Next“ button.  
4) User is taken back to the Client Appraisal History view, where a new column for the freshly created appraisal is. The user can now type in test results in the newly created cells.   

**Extensions**:  
A1) User does not enter an appraiser's name and/or a date of an appraisal.  
A2) User presses the „Next“ button.  
A3) The system notifies the user that both fields must be entered. Next go on with 2).  
B1) When on the New Appraisal view, the user changes his/her mind and doesn’t want to create a new appraisal anymore.  
B2) User presses the „Back“ button. The user is taken back to the Client Appraisal History view.  

**Related mockups**:

[[images/appraisalHistory.png]]

_Picture 1 - Client Appraisal History view_

[[images/NewAppraisalStep1View.png]]

_Picture 2 - New Appraisal view_
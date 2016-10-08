**Functional requirement**: A user shall be able to add new appraisals of the selected client to the Clients appraisal history view. [[issue](https://github.com/health-reporter/health-reporter/issues/48)]

**Precondition**: The user has selected a client from the Clients table. The "Clients appraisal history" view has opened. The user has clicked on the „New appraisal“ button.

**Primary Actor**: System user

**Main Success Scenario**:  
1) User clicks on the "New appraisal" button. A new screen opens, where there are:

* checkboxes for choosing tests for the appraisal  
* checkboxes for choosing presets for the appraisal

Required is at least one checked checkbox.  
2) User checks some tests and/or presets.  
3) User clicks the "Ok" button. A new screen opens, where there are:
* for each test, three empty fields for inserting trial results (some measurements must be taken 3 times to ensure accuracy)
* for each test, a "Add note" button, clicking on which creates an empty field next to the trial fields
* an empty field for inserting an appraiser's name
* an empty field for inserting a date of making the appraisal

Required fields are: 1, 3, 4  
4) User enters trial results for each test previously selected, his/her name and a date of the appraisal  
5) User clicks the "Ok" button  
6) A new appraisal has been created

**Extensions**:  
A1) User does not check any checkboxes on the “Select tests for appraisal” view.  
A2) User clicks "Ok".  
A3) The system notifies the user that at least one checkbox must be checked. Next go on with 2).  
B1) User leaves some of the required fields empty on the “New appraisal” view.  
B2) User presses the "Ok" button.  
B3) The system tells the user what required fields he/she forgot to fill in. Next go on with 4).  
C1) When on the “Select tests for appraisal” view, the user changes his/her mind and doesn’t want to create a new appraisal anymore.  
C2) User presses the „Back“ button.  
D1) When on the “New appraisal” view, the user decides to add more tests and/or presets to the current appraisal.  
D2) User presses the „Back“ button. Next go on with 2).

**Related mockups**:

[[images/appraisalHistory.png|width=620px]]

_Picture 1 - “Clients appraisal history” view_

[[images/selectTestsForAppraisal.png|width=620px]]

_Picture 2 - “Select tests for appraisal” view_

[[images/newAppraisal.png|width=620px]]

_Picture 3 - “New appraisal” view_
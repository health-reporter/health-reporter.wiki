**Functional requirement**: A user shall be able to add tests to the selected appraisals. [[issue](https://github.com/health-reporter/health-reporter/issues/24)]

**Precondition**: User has selected a client from the Clients table. The "Clients appraisal history" view has opened.

**Primary Actor**: System user

**Main Success Scenario**:  
1) User clicks on a "Add test" button. The "Select tests for appraisal" view opens, where the checkboxes for tests that are already in the appraisal are checked.  
2) The user checks some more tests and/or presets.  
3) The "Update appraisal" view opens. In it, there are new fields for the recently selected tests.  
4) The user fills in the fields with his/her data.  
5) The user presses "Ok". The appraisal has been saved.  

**Extensions**:  
A1) User does not check any checkboxes on the “Select tests for appraisal” view.  
A2) User clicks "Ok".  
A3) The system notifies the user that at least one checkbox must be checked. Next go on with 2).  
B1) User leaves some of the required fields empty on the “Update appraisal” view.  
B2) User presses the "Ok" button.  
B3) The system tells the user what required fields he/she forgot to fill in. Next go on with 4).  
C1) When on the “Select tests for appraisal” view, the user changes his/her mind and doesn’t want to add tests to the current appraisal anymore.  
C2) User presses the „Back“ button.  
D1) When on the “Update appraisal” view, the user decides to add more tests and/or presets to the current appraisal.  
D2) User presses the „Back“ button. Next go on with 2).  

**Related mockups**:

[[images/appraisalHistory.png|width=620px]]

_Picture 1 - “Clients appraisal history” view_

[[images/selectTestsForAppraisal.png|width=620px]]

_Picture 2 - “Select tests for appraisal” view_
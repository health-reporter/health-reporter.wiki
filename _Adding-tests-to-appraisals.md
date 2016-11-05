**Functional requirement**: A user shall be able to add tests to the selected appraisals. [[issue](https://github.com/health-reporter/health-reporter/issues/24)]

**Precondition**: User has selected a client from the Clients table. The Client Appraisal History view has opened.

**Primary Actor**: System user

**Main Success Scenario**:  
1) User clicks on a "Add test" button. The Select Tests for Appraisal view opens, where the checkboxes for tests that are already in the appraisal are checked and the preset already in the appraisal selected.  
2) The user checks some more tests and/or presets.  
3) The user presses "Create". The new tests/a new preset has been added to the current appraisal. 

**Extensions**:  
A1) User does not check any checkboxes on the Select Tests for Appraisal view.  
A2) User clicks "Create".  
A3) Nothing is added.  
B1) When on the Select Tests for Appraisal view, the user changes his/her mind and doesn’t want to add tests to the current appraisal anymore.  
B2) User presses the „Cancel“ button.  

**Related mockups**:

[[images/appraisalHistory.png]]

_Picture 1 - “Clients appraisal history” view_

[[images/NewAppraisalStep2View.png]]

_Picture 2 - Select Tests for Appraisal view_
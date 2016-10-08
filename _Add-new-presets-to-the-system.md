**Functional requirement**: A user shall be able to add presets to the system.   
  
**Precondition**: User is on the „Tests Main Table“ view and has already clicked on the button „New Preset“. View „New Preset“ has opened, containing:   
1) Preset name field  
2) List of all tests with empty checkboxes.  
Preset name is required and at least one checkbox has to be checked.
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User enters a preset name.  
2) User checks the desired tests.  
3) User presses the button „Create“.  
4) New preset has been made.  
  
**Extensions**:  
A1) User didn't enter preset's name.  
A2) User presses on button „Create“.  
A3) New preset has not been made, system will tell to the user that preset name is required. Next go on with 1).  
B1) User didn't check any tests.  
B2) User presses on button "Create".  
B3) New preset has not been made, system will the user that atleast one test has to be checked. Next go on with 1).  
C1) User changes his/her mind and doesn’t want to make a new preset.  
C2) User presses on the button „Back“.  

**Related mockups**:

[[images/tests.png|width=620px]]

_Picture 1 - “Tests Main Table” view_

[[images/newPreset.png]]

_Picture 2 - “New preset” view_

[[images/selectTestsForAppraisal.png|width=620px]]

_Picture 3 - “Select tests for preset” view_
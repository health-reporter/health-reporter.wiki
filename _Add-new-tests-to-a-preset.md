 **Functional requirement**: A user shall be able to add new tests to a preset.   
  
**Precondition**: User is on the „Tests Main Table“ view and has already clicked on the button „Manage Presets“. View „Manage presets“ has opened, containing a list of all presets with an "Edit preset" button. User has pressed "Edit preset" button on the desired preset. View „Edit Preset“ has opened, containing:   
1) Preset name field  
2) List of all tests with checkboxes. The tests that are in this preset have their checkbox checked.  
Preset name is required and atleast one checkbox has to be checked
  
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User checks the desired tests.  
2) User presses the button „Save“.  
3) Preset contains the checked tests.  
  
**Extensions**:  
A1) User erased the preset's name.  
A2) User presses on button „Save“.  
A3) Preset is not changed, system will tell to the user that preset name is required. Next go on with 1).  
B1) User doesn't have any tests checked.  
B2) User presses on button "Save".  
B3) Preset is not changed, system will the user that atleast one test has to be checked. Next go on with 1).  
C1) User changes his/her mind and doesn’t want to make a add tests to the preset.  
C2) User presses on the button „Back“.  
  
  

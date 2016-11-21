**Functional requirement**: A user shall be able to delete presets when adding tests to appraisals. [[issue](https://github.com/health-reporter/health-reporter/issues/69)]   
  
**Precondition**: User is on the Select Tests for Appraisal view and has already chosen a preset to delete from a list of all the presets. The "Delete" button (trash bin icon) appears under the list.  
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User presses the "Delete" button.  
2) User is prompted with an "Are you sure you want to delete this preset?" message.  
3) User presses "Yes".  
4) Preset is deleted.  
  
**Extensions**:  
A1) User presses the "Delete" button on the desired preset.  
A2) User is prompted with an "Are you sure you want to delete this preset?" message.  
A3) User presses "No".  
A4) Preset is not deleted. Next go on with 1).  

**Related mockups**:

[[images/NewAppraisalStep2View.png]]

_Picture 1 - Select Tests for Appraisal view_
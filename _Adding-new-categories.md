**Functional requirement**: A user shall be able to add new categories for tests. [[issue](https://github.com/health-reporter/health-reporter/issues/53)]
  
**Precondition**: User is on the Tests view and has already clicked the „+“ button and then „New category“. The New Category screen opens where are:  
1) Name (a field)    
2) Parent (a dropdown)    
Required fields are: 1)
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User enters a name and chooses a parent for a category.  
2) User presses the button „Create“.    
3) A new category has been made.  
  
**Extensions**:  
A1) User forgets to enter a name for a category.  
A2) User presses the „Create“ button.  
A3) A new category has not been made. The system will tell the user that he/she forgot to fill in the name. Next go on with 1).  
B1) User changes his/her mind and doesn’t want to create a test category anymore.  
B2) User presses the „Back“ button.  
B3) A category has not been created.
  
**Related mockups:**  
  
[[images/TestsView.png]]  
_Picture 1 - Tests view_  

[[images/NewCategoryView.png]]  
_Picture 2 - New Category view_
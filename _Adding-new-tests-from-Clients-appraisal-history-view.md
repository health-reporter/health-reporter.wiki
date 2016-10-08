**Functional requirement**: A user shall be able to add new tests into the system from Clients appraisal history view.  [[issue](https://github.com/health-reporter/health-reporter/issues/24)]

**Precondition**: User has selected a client from the Clients table. The "Clients appraisal history" view has opened.

**Primary Actor**: System user

**Main Success Scenario**:

1) User clicks on a "New test" button.  
2) The „New test“ view has opened, where are empty fields:

1. Name    
2. Category   
3. Description    
4. Units  
5. Ages  
6. Weight  
7. Norms Female  
8. Norms Male  
9. Formula Female  
10. Formula Male  
11. Decimal  
12. Position  
13. Raiting word  
14. Interpretation    

Required fields are: 1, 4, 7, 8, 11, 12.  
3) User enters Name, Category, Description, Units, Ages, Weight, Norms Female, Norms Male, Formula Female, Formula Male, Decimal, Position, Raiting word, Interpretation.  
4) User presses the „Create“ button.  
5) A new test has been made. 

**Extensions**:  
A1) User forgets to enter required fields or some combination of them.  
A2) User presses the „Create“ button.  
A3) A new test has not been made, system will tell the user what required fields he/she forgot to fill in. Next go on with 3).  
B1) User changes his/her mind and doesn’t want to make a new test.  
B2) User presses the „Back“ button.  

**Related mockups**:

[[images/appraisalHistory.png|width=620px]]

_Picture 1 - “Clients appraisal history” view_

[[images/newTest.png|width=600px]]

_Picture 2 - “New Test” view_  
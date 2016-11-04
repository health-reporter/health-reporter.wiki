 **Functional requirement**: A user must be able to add new tests to the system. [[issue](https://github.com/health-reporter/health-reporter/issues/23)]
  
**Precondition**: User is on the Tests view. There is at least one category already created. The user has chosen a category and clicked the „New Test“ button. The following empty fields become available:   
1) Name (filled in as „No Name“ by default)   
2) Category   
3) Description    
4) Units  
5) Ages  
6) Weight  
7) Norms Female  
8) Norms Male  
9) Formula Female  
10) Formula Male  
11) Decimal  
12) Position  
13) Raiting word  
14) Interpretation    
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User enters Name, Category, Description, Units, Ages, Weight, Norms Female, Norms Male, Formula Female, Formula Male, Decimal, Position, Raiting word and Interpretation.  
2) A new test has been automatically added and all changes automatically saved to the database.  
  
**Related mockups:**  
  
[[images/TestsView.png]]  
_Picture 1 - Tests view_
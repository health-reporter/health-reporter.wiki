**Functional requirement**: A user shall be able to update tests (all fields except ID field). [[issue](https://github.com/health-reporter/health-reporter/issues/49)]
  
**Precondition**: User is on the „Tests“ view and has clicked on a test that he/she wants to Update. On the right side of the page selected test with all the test information has opened. There are fields:  
1) Name    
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
Required fields are: 1), 4), 7), 8), 11), 12)
  
**Primary Actor**: System user  
  
**Main Success Scenario**:
1) User changes tests one of the fields (1) until 14)) or combination of them.(required fields are not left empty)  
2) User presses the button „Update“.  
3) Tests data has been updated.  
  
**Extensions**:  
A1) User changes one of the required fields so that he/she leaves it empty.    
A2) User presses on button „Update“  
A3) Update has not been made, system will tell to the user what kind of required fields he/she forgot to fill in. Next go on with 1).  
B1) User changes his/her mind and doesn’t want to make any updates.  
B2) User Can just leave the page and go on with some other activities.  
  
**Related mockups:**  
  
[[images/tests.png]]  
_Picture 1 - “Tests“ view_
**Functional requirement**: A user shall be able to enter formulas to compute additional health indicators.
  
**Precondition**: User is on the „Tests view" and has already clicked on the button „New Test“. View „New Test“ has opened, where are empty fields:   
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
1) User enters Name, Category, Description, Units, Ages, Weight, Norms Female, Norms Male, Decimal, Position, Raiting word, Interpretation.  
2) User enters Formula Female and Formula Male. (User can select formula varibles also from the dropdown menu from the side).   
3) User presses the button „Create“.    
4) New test has been made and formulas have been added to the test.  
  
**Extensions**:  
A1) User forgot to enter required fields or some combination of them (Required fields are: 1), 4), 7), 8), 11), 12)) but has entered Formula Female and Formula Male.  
A2) User presses on button „Create“  
A3) New test has not been made, system will tell to the user what required fields he/she forgot to fill in. Next go on with 1).  
B1) User changes his/her mind and doesn’t want to add a formula to the test. This is ok, because Formula Female ja Formula Male are not required fields.  
B2) Next go on with 3) .  
  
**Related mockups:**  
  
[[images/tests.png]]  
_Picture 1 - “Tests view"_  
  
[[images/newTest.png|width=620px]] 
_Picture 1 - “New Test” view_  
   
  

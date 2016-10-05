**Functional requirement**: System user shall be able to update client information. (first and last name, group name, email, gender, date of birth). [[issue](https://github.com/health-reporter/health-reporter/issues/27)]
  
**Precondition**: User is on the „Clients Main Table“ view and has clicked on a client whose data he/she wants to Update (Minus mark :  „ - “). View „Update“ has opened, where are filled fields with clients data that he/she clicked on:   
1) First name   
2) Last name  
3) Group name  
4) Email  
5) Gender  
6) Date of birth  
Required fields are: 1), 2), 5), 6)  
  
**Primary Actor**: System user  
  
**Main Success Scenario**:
1) User changes clients first name or last name or group name or email or gender or date of birth or combination of them.(required fields are not left empty)  
2) User presses the button „Update“.  
3) Client data has been updated.  
  
**Extensions**:  
A1) User changes clients’ first name.or last name or gender or birth of Date so that he/she lefts some of these required fields empty  
A2) User presses on button „Update“  
A3) Update has not been made, system will tell to the user what kind of required fields he/she forgot to fill in. Next go on with 1).  
B1) User changes his/her mind and doesn’t want to make any updates.  
B2) User presses on the button „Back“.  
  
**Related mockups:**  
  
[[images/clients.png]]  
_Picture 1 - “Clients Main Table” view_  
  
[[images/update.png|width=600px]]   
_Picture 2 - “Update Client” view_
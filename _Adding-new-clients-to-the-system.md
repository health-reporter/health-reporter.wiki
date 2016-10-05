 **Functional requirement**: System user shall be able to add new clients to the system. [[issue](https://github.com/health-reporter/health-reporter/issues/15)]
  
**Precondition**: User is on the „Clients Main Table“ view and has already clicked on the button „New Client“. View „New client“ has opened, where are empty fields:   
1) First name   
2) Last name  
3) Group name  
4) Email  
5) Gender  
6) Date of birth  
Required fields are: 1), 2), 5), 6)  
  
**Primary Actor**: System user  
  
**Main Success Scenario**:  
1) User enters first name, last name, group name, email, gender and date of birth.  
2) User presses the button „Create“.  
3) New client has been made.  
  
**Extensions**:  
A1) User forgot to enter clients’ first name or last name or gender or birth of Date or some combination of these required fields.  
A2) User presses on button „Create“  
A3) New client has not been made, system will tell to the user what required fields he/she forgot to fill in. Next go on with 1).  
B1) User changes his/her mind and doesn’t want to make a new client.  
B2) User presses on the button „Back“.  
  
**Related mockups:**  
  
[[images/clients.png]]  
_Picture 1 - “Clients Main Table” view_  
  
[[images/newClient.png|width=600px]]   
_Picture 2 - “New Client” view_  
  

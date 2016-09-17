## Definitions: 

**System user** – by the „system user“ we mean health professional  who use this desktop application. There is no autentification in this system, but the system needs to keep records of dates and user names if something is updated, because many people can use same computer and then it’s important to know who updated something.


## Functional requirements:
  
**System user:**  

     _CLIENTS part_ 
  
1. shall be able to add new clients to the system. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Adding-new-clients-to-the-system)

2. shall be able to update client information (first and last name, group name, email, gender, date of birth). [Use case](https://github.com/BA5S85/health-reporter/wiki/_Updating-Client-information)

3. shall be able to delete clients from the system. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Deleting-clients)

4. shall be able to view their clients on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
 
5. shall be able to search clients by first name, last name, group name on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view. [Use case](https://github.com/BA5S85/health-reporter/wiki/_Searching-clients)  

6. should see the total number of clients on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
    
7.  should see the clients firstName, lastName, groupName, Last Apprisal and Age on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
  
8. should see clients complete [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) if he/she clicks on clients name (or row) on "[Clients Main Table](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-1---clients-main-table-view)" view.  
  
     _APPRAISALS part_
  
9. shall be able to see client’s full name, age, gender and group name on ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.  
  
10. shall be able to add new appraisals of the selected client to the [client’s appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view).  

11. shall be able to add new tests into the system from ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view. 
  
12. shall be able to see user test scores of each test (results are sorted by dates – last date scores are in the beginning of table) on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view. 
 
13. shall be able to see for each test in which units the measurement/observation was taken on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.  
  
14. should see the overall ratings for health categories (in percents) on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.  
   
15. after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see the rating scale where different colors represent different rating levels (with explanation of color meanings and scores that separate one level from the next)   

16. after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see the test score in a scale next to the rating scale (black line)  
  
17. after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see which age group formula was used to calculate test score and/or rating scale  
  
18. after selecting an [appraisal history](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) of some client and clicking on test user should see test notes (if available)  
  
19. shall be able to go back to the clients' table by clicking the 'Clients' button on the ["Clients Appraisal History"](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-4---clients-appraisal-history-view) view.
  
     _TESTS part_
  
20. should see the total number of tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))
  
21. must be able to add new tests to the system. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))    
  
22. shall be able to update tests (all fields except ID field). ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))  
  
23. shall be able to delete tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 
  
24. shall be able to view their tests. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))
  
25. shall be able to search tests by name. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view))  
  
26. shall be able to enter formulas to compute additional health indicators. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 
  
27. shall be able to see all the tests that belog under the category that user has clicked on. ([See tests view](https://github.com/BA5S85/health-reporter/wiki/Mockups#picture-5---tests-main-view)) 


     _PRESETS PART_

A ‘preset’ lets users quickly choose a group of tests for a new client.  

28. shall be able to add presets to the system.  

29. shall be able to add new tests to the preset (update).  

30. shall be able to delete presets.  

31. shall be able to view presets.  

**System :** 

1. interface must be in English.  

2. colors should be neutraal, conservative.  

3. Must support keyboard and mouse.  

4. Automatically calcluates health indicators if user enters formula.  

5. System should ask confirmation before the delete action.  

6. Should keep records of dates and user names if they are updated.  





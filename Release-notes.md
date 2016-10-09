# 2nd iteration

## Added features

### "Clients" tab

1. Added a "Clients" tab.
2. Added a "Total" label in the "Clients" tab that denotes a total number of clients in the system.
3. Added a table in the "Clients" tab where all the user's clients information is.    
4. Added a functionality to add new clients in the "Clients" tab. In order to do that, an "Add new client" button must be clicked, which opens a "New client" screen. In it, all the required fields must be filled and "Create" button pressed. After a client has been created, he/she is shown in the table in the "Clients" tab.
5. Added a functionality to update existing clients. It is done by pressing the ![](http://i.imgur.com/jxFANWr.png) button next to the row where the client's information is, updating necessary fields and pressing the "Update" button.
6. Added a functionality to go back from the "New client" and "Update client" screen back to the "Clients" table by pressing the "Back" button.
7. Added form validation for the "New client" and "Update client" screens. If incorrect input or no input has been typed, it will not be possible to create/update a client.
8. Added a functionality to delete existing clients in the "Clients" tab. Press the ![](http://i.imgur.com/NJYd2XE.png) button to do so.
9. Added a search functionality in the "Clients" tab. It is now possible to search clients by first name, last name and group name.
 
### "Tests" tab  
  
1. Added a "Tests" tab.  
2. Added a "Total" label in the "Tests" tab that denotes a total number of tests in the system.
3. Added a functionality to add new categories for tests in the "Tests" tab. In order to do so, press the "Add new category" button, fill in the name field, choose a parent category (if needed and if you've previously created one) and press "Create".
4. Added a functionality to add basic tests in the "Tests" tab. To do so, press "Add new test" button, fill in the fields for name and description of the test, choose a category and press "Create".
5. Added a functionality to go back from the "New category" screen back to the "Tests" table by pressing the "Back" button.

## Fixed bugs
  
1. Fixed a bug that prevented the program from closing after the application window has been closed. [[issue](https://github.com/health-reporter/health-reporter/issues/32)]
2. Fixed a bug that showed an "Input string was not in a correct format" error when adding new clients. [[issue](https://github.com/health-reporter/health-reporter/issues/33)]

## Known issues

1. The search in the Clients table view is not implemented according to the requirements. [[issue](https://github.com/health-reporter/health-reporter/issues/56)]
2. Showing sub-categories in the "Tests" tab is not yet implemented.
3. Tests in the "Tests" tab are not correctly shown.
4. Adding new tests in the "Tests" tab is implemented only partially.